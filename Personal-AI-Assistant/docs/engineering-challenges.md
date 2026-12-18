# Engineering Challenges

[← Back to the project overview](../README.md)

Five problems from the project, with the approach taken, the trade-offs and what is still open. Statements about behaviour are backed by automated tests (mocked services) unless marked otherwise.

---

## 1. Preventing duplicate replies

**Problem.** Mail services deliver webhooks at least once and retry on slow responses. Job queues also deliver at least once. Several copies of the same event can reach several workers at the same moment.

**Technical approach.**
- The receiver stores a `queued` record and the event ID in one transaction, creates a job whose ID is derived from the message ID, and acknowledges only afterwards.
- The worker *claims* a message atomically (a database transaction in both backends). Exactly one concurrent claim wins.
- A fencing counter (`attempts`) is part of every state update. A worker that lost its claim cannot send or change anything.
- The send call carries an idempotency key derived from inbox and message ID.

**Trade-offs.** The claim makes every message pass through a database round trip, and the system needs a state store with transactions. Event-ID deduplication is recorded but deliberately not used to block processing, because a retry of a *failed* message must be allowed.

**Current outcome.** Tests start 12 threads, 5 processes and 6 parallel workers on the same message and assert one winner, one LLM call and one send. A live test of the cloud deployment produced one reply per email.

**Remaining limitations.** This is not exactly-once. The idempotency behaviour of the mail service was taken from its documentation and not tested live, and its keys expire after 24 hours.

---

## 2. Handling uncertain delivery

**Problem.** If the send request times out, the email may or may not have gone out. Retrying risks a duplicate, giving up risks a lost reply.

**Technical approach.** The worker writes the state `delivery_unknown` **before** it calls the send API. Any crash or ambiguous error (timeout, 5xx) leaves that state, and it is never retried automatically. Only errors that prove nothing was sent (for example a 4xx response or a failed connection) move the message back to `failed` and allow a retry. A crash *before* the send leaves `processing`, which is safe to take over after a timeout.

**Trade-offs.** The design prefers a missing reply over a double reply. Some messages need a human to check the mailbox.

**Current outcome.** Tests cover timeouts, 5xx, crashes during and after the send, and stale takeover.

**Remaining limitations.** There is no tool that helps with resolving `delivery_unknown` beyond a manual command. Storing the generated text for a safe retry was considered and not built, for privacy reasons.

---

## 3. Controlling cost and automated-mail loops

**Problem.** Every LLM call costs money, and an assistant that answers every email can be drained by spam or locked in a loop with another auto-responder.

**Technical approach.**
- Checks run in a fixed order, and the quota is reserved only after all other checks passed. Strangers and rejected mail therefore never consume quota.
- Quotas (per sender per hour, per day) are reserved in the same transaction that checks them, so parallel requests cannot exceed the limit.
- Caps on input length and output tokens.
- Loop heuristics: labels set by the mail service, `Auto-Submitted`, `Precedence` and list headers where present, typical automated sender names and subjects. Matching mail is ignored and **not answered**.
- Rate-limited and rejected senders receive no reply, since a rejection mail could start a loop.

**Trade-offs.** Silent rejection is safe but gives the sender no feedback. Heuristics produce false positives and false negatives.

**Current outcome.** Behaviour is covered by tests, including a test that 10 parallel requests against a limit of 3 produce exactly 3 model calls.

**Remaining limitations.** Header-based detection depends on which headers the mail service exposes, which is only partly documented. Limits cap LLM calls, not mailbox API calls. A cost estimate in the project log puts typical replies far below one cent, which is a calculation from logged token counts rather than a billing record.

---

## 4. Separating deterministic logic from the LLM

**Problem.** Language models are probabilistic. Anything involving security, permissions or state must not depend on what a model says.

**Technical approach.** The model is called last, after authentication, filtering, limits and claiming, and it only produces text. It has no tools. Email content, thread history and memories are marked as untrusted input in the prompt. Memory commands ("Merk dir …", "Vergiss …") are parsed by ordinary code, not interpreted by the model; destructive commands are never extended across line breaks. Automatic memory proposals must be validated by backend rules (evidence quote from the actual message, confidence thresholds, secret and sensitivity filters) before anything is stored.

**Trade-offs.** Strict parsing means commands must be phrased in a fixed way. Validation rules can reject legitimate memories.

**Current outcome.** The boundaries are enforced in code and exercised by tests with a mocked model.

**Remaining limitations.** Prompt rules ("do not invent personal facts") are followed probabilistically. A manual retest showed correct behaviour, which is one observation, not a guarantee. Prompt-injection resistance has not been tested adversarially.

---

## 5. Memory extraction and retrieval under uncertainty

**Problem.** The assistant should remember facts across conversations, but the manual test showed a stored-looking fact that could not be recalled.

**Technical approach.** Two paths. Explicit commands write deterministically. Automatic extraction asks the model, in the same call as the reply, whether anything is worth remembering, runs a second call after the reply is sent, and validates the proposal in code. Retrieval is keyword-based because embeddings are disabled. The embedding path (hybrid ranking, relevance gate, privacy checks) is implemented and tested with fake embeddings only.

**Trade-offs.** Extracting after the reply keeps latency low and avoids storing facts from messages that were rejected, but means the reply cannot reflect whether storage succeeded. Keeping embeddings off avoids cost and data exposure but weakens retrieval.

**Current outcome.** Explicit commands worked in manual tests after fixing an email line-wrapping bug found that way. Automatic extraction is unverified, and the recall failure is open. An offline experiment reproduces the known weakness of keyword retrieval (paraphrases are missed, generic words cause false matches).

**Remaining limitations.** Root cause of the failed recall is unknown. Next steps: a repeatable end-to-end memory test, structured logging of extraction outcomes, and an evaluation of embeddings on synthetic data before enabling them.

---

### What I learned

The model call is the small part. The engineering effort went into states, failure paths and limits around it, and into being clear about what has actually been verified. The memory feature is also a reminder that mocked tests prove the logic, not the behaviour users see.
