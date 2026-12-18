# Personal AI Assistant

> An email-based AI assistant exploring intelligent automation, LLM integration and persistent conversational memory.

**Status: Work in Progress.** The service follows a fixed email workflow. Long-term memory is experimental and not yet reliable. See [Current Limitations](#current-limitations).

## Overview

You write an email to the assistant, and it writes back. There is no app and no chat window. The assistant lives behind a mailbox, checks the sender against access rules, asks a large language model (Google Gemini) to draft a reply, and sends it.

The project is a hands-on study in building an LLM-backed service that has to behave well in the real world: emails arrive twice, networks fail, strangers write to public addresses, and models answer confidently even when they should not.

The source code is private. This repository contains the case study, architecture documentation and demonstrations.

## At a Glance

| | |
|---|---|
| **Interface** | Email (no GUI) |
| **Language / framework** | Python 3.12, FastAPI |
| **LLM** | Google Gemini API |
| **Mailbox** | AgentMail (inbox API and webhooks) |
| **Persistence** | SQLite (local), Firestore (cloud) |
| **Deployment** | Docker image, Google Cloud Run, Cloud Tasks, Secret Manager |
| **Size** | about 16,700 lines of Python, of which roughly 5,500 are tests |
| **Tests** | 279 tests in an isolated run, 253 passed, 26 skipped, 0 failed (see [Testing](#testing-and-validation)) |
| **Developed** | December 2026, iteratively with AI coding agents |

## The Problem

Connecting an LLM to a mailbox looks like a weekend project: receive mail, call the model, send the answer. In practice the hard parts are everything around the model:

- webhooks are delivered more than once, so the same email could be answered twice
- a reply that may or may not have been sent must never be sent blindly a second time
- two automated systems can answer each other forever
- anyone can write to a public address, and the sender field is easy to fake
- every model call costs money, so usage must be capped
- the model invents facts when it lacks context

## The Solution

A small service split into a fast **receiver** and a private **worker**. The receiver only authenticates and queues. The worker runs a fixed sequence of deterministic checks and calls the LLM only at the end, only for mail that passed all of them. Every message has a persisted state, so crashes and retries lead to defined outcomes instead of guesses.

## Example Interaction

A synthetic example (no real mailboxes were used):

![Email interaction](assets/demonstrations/demo-1-email-interaction.svg)

## Key Features

- **Authenticated webhooks** with Svix signature verification and a request size limit
- **Asynchronous processing:** the receiver acknowledges only after the job is safely queued
- **Exactly-one-winner claiming** of each message, with a persisted state machine
- **Send-intent tracking** to avoid double replies when delivery is uncertain
- **Sender controls:** allowlist plus SPF/DKIM/DMARC results provided by the mail service
- **Loop protection** for bounces, auto-replies and list mail
- **Rate limits and cost caps** (per sender and per day, input length, output tokens)
- **Thread-aware context** with a token budget and quote stripping
- **Experimental long-term memory** (see below)
- **Privacy-conscious logging:** counts and error classes only, no mail content

## Technology Stack

Python 3.12 · FastAPI · Pydantic · Svix · AgentMail SDK · Google Gen AI SDK (Gemini) · SQLite · Firestore · Cloud Tasks · Cloud Run · Docker · `unittest`

## System Architecture

```mermaid
flowchart LR
    S["Sender"] -->|email| AM["Mail service"]
    AM -->|signed webhook| R["Receiver (FastAPI)"]
    R -->|queued state| DB[("State store")]
    R -->|enqueue job| Q["Task queue"]
    Q -->|authenticated request| W["Worker (FastAPI)"]
    W <--> DB
    W -->|thread history, send reply| AM
    W -->|generate reply| LLM["Gemini API"]
```

More detail: [docs/architecture.md](docs/architecture.md).

## Email Processing Workflow

![Processing workflow](assets/demonstrations/demo-2-processing-workflow.svg)

Rejected mail never reaches the model. Full sequence diagram and state machine: [docs/email-processing-workflow.md](docs/email-processing-workflow.md).

## Memory System

Two layers exist:

1. **Thread context** (implemented, tested): the worker reads the earlier messages of the same email thread from the mail service and passes a budgeted selection to the model.
2. **Long-term memory** (experimental): an identity-based store with explicit commands such as "Merk dir: …" and an automatic extraction step that proposes memories after a reply. Retrieval uses keyword matching. An embedding-based hybrid retrieval is implemented but **disabled** and was never evaluated on real data.

In a manual test, the assistant confirmed that it had stored information about a fictional project but could not retrieve it in a later request. The cause has not been established. This is why memory is documented as work in progress. A small offline experiment shows the limits of keyword retrieval:

![Memory experiment](assets/demonstrations/demo-3-memory-experiment.svg)

Details: [docs/memory-system.md](docs/memory-system.md).

## Security and Reliability

- Signature verification before any parsing; size limit before verification
- Deny-by-default sender handling; failed or missing SPF/DKIM/DMARC results mean the mail is ignored
- Mail content is wrapped as untrusted input for the model; the model has no tools and cannot take actions
- Secrets are kept in a secret manager, never in the image or in logs
- Worker endpoint accepts only authenticated task requests
- Guards that block real cloud and network access during tests

This is a personal project and has not had an independent security review.

## Engineering Challenges

Five problems are analysed in depth in [docs/engineering-challenges.md](docs/engineering-challenges.md):

1. Preventing duplicate replies
2. Handling uncertain delivery
3. Controlling cost and automated-mail loops
4. Separating deterministic logic from the LLM
5. Memory extraction and retrieval under uncertainty

## Testing and Validation

Claude Code ran the tests in an isolated copy of the code, with dummy secrets, temporary databases, mocked external services and a network guard.

| Result | Count |
|---|---|
| Total tests | 279 |
| Passed | 253 |
| Failures / errors | 0 |
| Skipped | 26 (25 need a local Firestore emulator, 1 needs a local database file) |

Covered: webhook verification, claiming and state transitions (including parallel threads and processes), retry rules, rate limits, mail filters, context building, memory commands and lifecycle, retrieval, and prompt grounding. Not covered: live behaviour of the mail service and the LLM, load, and the quality of model answers. No coverage percentage was measured. The mocked tests cannot show whether memory works well in real conversations.

## My Contribution

I defined the product idea, the requirements and the level of autonomy, and I directed AI coding agents (Claude Code) through an iterative process: specify a work package, review the result, test it manually, report what actually happened, and refine. I performed the manual end-to-end tests with real emails, evaluated the observed behaviour (including the failed memory recall), and decided which features to enable or keep disabled.

The code was written predominantly by AI coding agents. I am studying for a B.Sc. in Artificial Intelligence. I have foundational knowledge of Python, SQL, FastAPI and Docker, and practical experience with Git and LLM tools.

## AI-Assisted Development

Agents implemented the modules, tests and deployment scripts from my work packages. I used a written status document as the project's source of truth, required each package to state what was tested and what was not, kept risky features behind disabled flags, and rejected claims that were not backed by tests or observations. I am working on understanding each component well enough to explain and review it independently.

## Current Limitations

- Long-term memory is unreliable and should be considered a prototype
- Embeddings are disabled; keyword retrieval misses paraphrases and can return loosely related items
- Single user, text emails only, no attachments
- No tools, calendar, documents or web access
- Not exactly-once: uncertain delivery needs manual clarification
- No end-to-end automated test against the real mail service or model
- No independent security review

## Future Development

- Diagnose and fix the memory recall failure, with a repeatable evaluation
- Evaluate embeddings on a synthetic dataset before enabling them
- Check whether the assistant's memory confirmations match what was actually stored
- Optional tool use with explicit confirmation steps

## Source Code Availability

The source code is currently private.

## Author

**Yamen Sandakli**, B.Sc. Artificial Intelligence student, BTU Cottbus-Senftenberg, Germany
GitHub: [YamenSA](https://github.com/YamenSA) · Portfolio: [YamenSA/Portfolio](https://github.com/YamenSA/Portfolio)
