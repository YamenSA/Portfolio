# System Architecture

[← Back to the case study](../README.md)

Azzam Salon is a three-tier web application: a Next.js frontend, a FastAPI backend and a PostgreSQL database. All three run as containers behind a managed reverse proxy.

```mermaid
flowchart LR
    Browser["Browser<br/>(visitor, customer, admin)"]

    subgraph FE["Next.js frontend (container)"]
        Pages["App Router pages<br/>Server + Client Components"]
        Proxy["Same-origin rewrite<br/>/api/* to backend"]
    end

    subgraph BE["FastAPI backend (container)"]
        Routers["API routers<br/>public / account / admin"]
        Services["Domain services<br/>booking, availability,<br/>accounts, notifications"]
        ORM["SQLModel / SQLAlchemy<br/>async session"]
    end

    DB[("PostgreSQL")]
    Mail["Transactional email<br/>provider (Brevo)"]

    Browser -->|HTTPS| Pages
    Browser -->|"/api/..."| Proxy
    Pages -->|server-side fetch| Routers
    Proxy --> Routers
    Routers --> Services
    Services --> ORM
    ORM --> DB
    Services -->|HTTPS API| Mail
```

## Components

| Layer | Responsibility |
|---|---|
| **Next.js (React, TypeScript)** | Public marketing pages, the five-step booking flow, the customer account area and the admin area. Server Components fetch data on the server; interactive parts (booking flow, admin calendar) are Client Components. |
| **Same-origin proxy** | The browser only talks to its own origin. Next.js rewrites `/api/*` to the backend, so no cross-origin setup is needed for the browser. Maintenance endpoints are blocked at this layer. |
| **FastAPI routers** | Thin HTTP layer grouped by audience: public (services, team, booking, cancellation), customer account, and admin. Request and response models are Pydantic schemas. |
| **Domain services** | Business rules live in per-domain modules (`booking`, `stammdaten` for master data, `customer_account`, `auth`, `notifications`, `maintenance`, `marketing`) rather than in the routers. |
| **SQLModel / SQLAlchemy** | Async ORM sessions; schema changes are versioned with Alembic migrations. |
| **PostgreSQL** | System of record. Also enforces the no-overlap rule for confirmed appointments (see [Engineering Challenges](engineering-challenges.md)). |
| **Email provider** | Booking confirmations, cancellation and reminder emails are sent through an external transactional email API. |

## Scheduled jobs

Two jobs are implemented as command-line scripts that run inside the backend container and are meant to be triggered by an external scheduler (there is no in-process scheduler): an appointment reminder job (reminder emails about 24 hours ahead) and a data-retention job that anonymises inactive customer records.

## Deployment overview

```mermaid
flowchart TB
    User["Visitors"] -->|HTTPS| Proxy["Reverse proxy (Traefik)<br/>TLS termination"]
    subgraph Host["Application host, managed by Coolify"]
        Proxy --> FEc["Frontend container<br/>Next.js"]
        FEc -->|internal network| BEc["Backend container<br/>FastAPI"]
        BEc --> DBc[("PostgreSQL container")]
    end
    BEc -->|HTTPS API| Mail["Email provider"]
    Compose["Docker Compose definition"] -.describes.-> Host
```

Only the proxy is reachable from the internet; the backend and database are addressed over the internal container network. This diagram is based on the repository's Compose file and its deployment documentation; infrastructure details are intentionally omitted.

## Notes on scope

- Authentication uses signed JWTs stored in HTTP-only cookies; rate limits apply to login, registration, password reset and public booking.
- The diagram is deliberately abstract. Hostnames, ports, network layout and secrets are intentionally not documented here.
