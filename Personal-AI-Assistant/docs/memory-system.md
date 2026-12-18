# Memory System

[← Back to the project overview](../README.md)

> **Status: experimental.** In a manual test the assistant confirmed that it had stored information about a fictional project and could not retrieve it in a later request. The root cause has not been established. This page describes what is implemented and what is not known.

## Two layers

| Layer | What it does | Status |
|---|---|---|
| **Thread context** | Reads earlier messages of the same email thread from the mail service and passes a token-budgeted selection to the model. Nothing is stored by the assistant. | Implemented, covered by automated tests |
| **Long-term memory** | Stores facts about a user across threads and supplies relevant ones as context. | Experimental |

## Long-term memory components

| Component | Status |
|---|---|
| Identity model: a sender is linked to a user only by an administrator, otherwise access is denied | Implemented, tested |
| Explicit commands (store, search, update, archive, delete, status) | Implemented, tested; observed working in manual tests after one bug (multi-line emails) was fixed |
| Automatic extraction after a reply | Implemented, enabled in the last known deployment; **not verified** end to end |
| Keyword (lexical) retrieval | Implemented; the retrieval path used when embeddings are off |
| Embeddings and hybrid ranking | Implemented, **disabled**, never run against real embeddings |
| Lifecycle (conflicts, merge, archive, forget, maintenance) | Implemented, covered by local tests; not verified in real use |
| Memory instructions in the prompt ("do not invent personal facts") | Implemented; a manual retest showed the assistant admitting missing knowledge instead of inventing it |

## Memory lifecycle

```mermaid
flowchart TD
    A["Incoming email"] --> B{"Sender linked to an identity?"}
    B -->|no| Z["No memory access"]
    B -->|yes| C{"Explicit memory command?"}
    C -->|yes| D["Execute command: create, search, update, archive, delete"]
    D --> STORE[("Memory store")]
    C -->|no| E["Retrieve memories (keyword matching)"]
    E --> F["Build context: memories + thread history + email"]
    F --> G["One LLM call: reply + decision whether to extract"]
    G --> H["Send reply"]
    H --> I{"Extraction flagged?"}
    I -->|yes| J["Second LLM call: propose memories"]
    J --> K["Backend validation: evidence quote, confidence, secrets, sensitive data, duplicates"]
    K -->|accepted| STORE
    K -->|rejected| X["Not stored"]
    STORE --> M["Maintenance: archive expired, merge duplicates"]
    STORE -.-> EMB["Embeddings and hybrid retrieval (disabled)"]
    EMB -.-> E

    classDef exp fill:#fff8c5,stroke:#d4a72c,color:#1f2328
    classDef off fill:#eaeef2,stroke:#8c959f,color:#57606a,stroke-dasharray: 5 4
    class J,K,M exp
    class EMB off
```

Yellow: implemented but experimental. Grey dashed: implemented but disabled.

## What the code allows us to say about the failed recall

The review excluded private production data. The following **hypotheses** remain unconfirmed.

1. The reply and the decision to extract come from the **same LLM call**, and the actual storage happens **afterwards** and can be rejected by validation. A friendly "I saved that" in the reply is therefore model text, not proof of storage.
2. Retrieval without embeddings is keyword-based. A question that paraphrases the stored fact can miss it (see the experiment below).
3. Extraction is rate-limited and best-effort. It can be skipped silently when quotas are reserved for normal replies.

A repeatable test that distinguishes these causes (was it stored? was it retrievable? did the prompt include it?) is the first item on the development list.

## Offline experiment

Claude Code tested the memory implementation in an isolated copy with a temporary database and no model or network access (embeddings off):

| Step | Input | Result |
|---|---|---|
| Store | "Merk dir: Das Projekt Quarzfeld verwendet die Datenbank Tellur-DB." | created |
| Retrieve | Same facts, German keywords | 1 hit |
| Retrieve | English paraphrase without shared keywords | 0 hits |
| Retrieve | Question about a project that was never stored | 1 hit (unrelated memory matched on generic words) |

![Memory experiment](../assets/demonstrations/demo-3-memory-experiment.svg)

Takeaways: keyword retrieval can find a memory when words overlap, misses paraphrases, and can return loosely related items. Whether the final answer is correct then depends on the model handling an irrelevant memory sensibly. A minimum-relevance threshold exists, but this case passed it; the threshold or the keyword weighting would need tuning against a labelled dataset. This is documented rather than fixed because the case study does not change the product.

## Synthetic retrieval evaluation

The project contains a deterministic script with 22 synthetic queries (German, English, Arabic) and a fake embedding provider. In the isolated run, lexical ranking reached recall@5 of 0.72, hybrid 0.78, with zero privacy leaks between users. Because the embeddings are fake, this checks the pipeline, **not** retrieval quality with real embeddings, and the numbers should not be read as accuracy of the product.
