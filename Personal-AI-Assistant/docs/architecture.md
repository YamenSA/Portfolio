# Architecture

[← Back to the project overview](../README.md)

Personal AI Assistant is an event-driven service. Nothing runs on a schedule: work starts when the mail service delivers a webhook.

## High-level system

```mermaid
flowchart LR
    S["Sender"] -->|email| AM["Mail service (AgentMail)"]
    AM -->|"signed webhook (Svix)"| R["Receiver (FastAPI)"]
    R -->|"save state: queued"| DB[("State store: Firestore / SQLite")]
    R -->|"create job"| Q["Task queue (Cloud Tasks / local queue)"]
    Q -->|"authenticated POST"| W["Worker (FastAPI)"]
    W <-->|"claim, limits, state"| DB
    W -->|"read thread, send reply"| AM
    W -->|"generate reply"| LLM["Gemini API"]
    W -.->|"experimental"| MEM[("Memory store")]
    CLI["Local CLI"] -.->|"manual review / recovery"| W
    AM -->|reply| S
```

Solid lines are part of the normal flow. Dashed lines are optional or manual.

## Components

| Component | Responsibility |
|---|---|
| **Receiver** | Enforces a body size limit, verifies the webhook signature, validates the payload and inbox, stores a `queued` record and creates a job. Acknowledges the webhook only when the job exists. It never calls the LLM or reads the mailbox. |
| **Task queue** | Delivers jobs at least once with retries. Job IDs are derived from a hash of the message ID, so a re-enqueued message does not create a second job. |
| **Worker** | Claims the message, runs all checks, builds the context, calls the LLM, sends the reply and records the outcome. Runs as a private service that accepts only authenticated task requests. |
| **State store** | Per-message state, processed-event IDs, usage counters. Implemented twice behind one interface (SQLite for local work and tests, Firestore for the cloud). |
| **Memory store** | Identities, memories, tombstones. Same dual-backend pattern. Experimental. |
| **Local CLI** | Shows a draft and sends only after manual confirmation. It also reopens messages and can recover queued items. |

## Design decisions

**Receiver and worker are separate.** Mail services expect a quick webhook response. Calling an LLM can take seconds. Splitting the roles lets the receiver answer fast and lets the worker retry independently. Both roles run from the same container image and are selected by a configuration value.

**Business logic does not depend on the database.** The state store has one interface and two implementations. The same test suite runs against both (the Firestore variant needs a local emulator and was skipped in my run).

**The LLM sits at the end of the pipeline.** All checks that can be written as ordinary code (signature, sender, loops, limits, duplicates) run before the model is called. The model never decides whether a message is allowed.

**Runtime modes protect against accidents.** A `local` mode blocks every cloud client, an `emulator` mode accepts only a local Firestore emulator, and a `cloud` mode must be enabled explicitly. Cloud clients are created in a single module.

## Not part of the architecture (yet)

No tool use, no calendar or document access, no web search, no autonomous multi-step planning. The assistant answers one email at a time. It is an LLM-backed service, not an autonomous agent.
