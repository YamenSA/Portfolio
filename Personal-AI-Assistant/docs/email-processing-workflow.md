# Email Processing Workflow

[← Back to the project overview](../README.md)

## Sequence of one incoming message

```mermaid
sequenceDiagram
    autonumber
    participant AM as Mail service
    participant R as Receiver
    participant DB as State store
    participant Q as Task queue
    participant W as Worker
    participant L as Gemini API

    AM->>R: POST webhook (signed)
    R->>R: size limit, signature, payload, inbox
    alt invalid
        R-->>AM: 401 / 403 / 413 / 422
    else valid
        R->>DB: store "queued" + event ID (one transaction)
        R->>Q: create job
        R-->>AM: 200 (only after the job exists)
    end
    Q->>W: deliver job (authenticated)
    W->>DB: claim message atomically
    alt already claimed or finished
        W-->>Q: 200, nothing else happens
    else claimed
        W->>AM: fetch message
        W->>W: allowlist, authentication, loop filters, length
        alt rejected
            W->>DB: state "ignored" (no reply, no LLM call)
        else accepted
            W->>DB: reserve usage quota
            W->>AM: fetch thread history
            W->>L: generate reply
            L-->>W: reply text
            W->>DB: state "delivery_unknown" (send intent)
            W->>AM: send reply (idempotency key)
            W->>DB: state "replied"
        end
    end
```

Rejected mail is not answered. This is deliberate: a rejection email could itself start a loop.

## Message states

```mermaid
stateDiagram-v2
    [*] --> queued: webhook accepted
    queued --> processing: worker claims
    [*] --> processing: CLI claims directly
    processing --> ignored: not allowed, automated, too long, rate limited
    processing --> failed: error before sending
    processing --> delivery_unknown: send intent recorded
    processing --> processing: stale claim taken over after 10 min
    delivery_unknown --> replied: send confirmed
    delivery_unknown --> failed: provably not sent
    delivery_unknown --> delivery_unknown: outcome unclear (timeout, 5xx)
    failed --> processing: retry (max 3 attempts)
    ignored --> failed: manual reopen
    replied --> [*]
```

| State | Automatic retry? |
|---|---|
| `queued` | Claimed immediately by the worker |
| `processing` | Only after a timeout, to recover from a crashed worker |
| `replied`, `ignored` | Never |
| `failed` | Up to three attempts, then it stays failed |
| `delivery_unknown` | **Never.** A human decides, because a blind retry could send a second email |

Transitions use a fencing counter: an old worker that was superseded cannot change the state or send anything.

## Webhook response codes

| Situation | Response | Reason |
|---|---|---|
| Bad signature, wrong inbox, oversized or invalid payload | 401 / 403 / 413 / 422 | Reject early |
| Job could not be stored or queued | 503 | The mail service retries later |
| Everything else, including `ignored` and `delivery_unknown` | 200 | A retry cannot change the outcome |
