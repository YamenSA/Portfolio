# Azzam Salon

**Full-stack appointment scheduling for a modern barbershop.**

**Live:** [azzam-salon.de](https://azzam-salon.de) · **Status:** in production · **Type:** client project · **Year:** 2026

## Overview

Azzam Salon is the website and booking system for a hair and barber salon in Cottbus, Germany. Customers browse the price list and book online; staff manage the calendar, team schedules and customers in an admin area. The interface is in German, because that is the audience. 

## At a Glance

| | |
|---|---|
| **Product** | Public website, online booking, customer accounts, admin back office |
| **Frontend** | Next.js 16 (App Router), React 19, TypeScript, Tailwind CSS 4 |
| **Backend** | Python, FastAPI, SQLModel/SQLAlchemy, Alembic |
| **Database** | PostgreSQL 15 |
| **API surface** | About 50 documented REST paths (OpenAPI schema in the repository) |
| **Schema history** | 18 Alembic migrations |
| **Tests** | 257 collected backend tests plus a frontend time-zone test suite (see [Testing](#testing--quality-assurance)) |
| **Deployment** | Docker containers, Docker Compose, Coolify, Traefik, HTTPS |

## The Problem

A small salon needs to take bookings without phone calls interrupting the work, but off-the-shelf booking tools do not fit every need. The requirements I worked from:

- Customers pick one **or several** services in a single visit, and the time block must match the combined duration.
- Each stylist has their own working hours, breaks and absences; the salon has opening hours and closed days.
- Two people must never end up in the same chair at the same time.
- Booking must work without creating an account, while regular customers can manage their appointments.
- Staff need a practical calendar and daily plans, not just a list.

## The Solution

A custom web application with a clear split between presentation and rules. The Next.js frontend guides customers through a five-step booking flow; the FastAPI backend owns every business decision (availability, validation, conflict handling) and PostgreSQL enforces the one rule that must never be broken: no overlapping confirmed appointments for the same team member.

## Key Features

**Customer experience**
- Price list with categories, "from" prices and durations
- Five-step booking flow; booking without an account
- Cash-on-site payment messaging, FAQ, contact and legal pages

**Appointment scheduling**
- Multiple services per visit, summed into one time block
- Team-member selection or "first available"
- Availability from salon hours, closures, staff schedules, absences and existing bookings

**Customer accounts**
- Registration with email verification, login, password reset
- Own appointment list, rescheduling and cancellation; tokenised cancellation link for guests

**Administration**
- Calendar (week/day) with walk-in creation and moves
- Team, services, salon hours, closures, day overrides and absences
- Customer list, daily plan as PDF

**Notifications**
- Confirmation, cancellation and reminder emails through a transactional email provider
- Calendar export (`.ics`) from the confirmation page

## Technology Stack

| Category | Technology | Purpose |
|---|---|---|
| Frontend | Next.js, React, TypeScript | Pages, server rendering, interactive booking flow |
| Styling | Tailwind CSS | Design system with a dark public theme and a light admin theme |
| Calendar UI | FullCalendar | Admin calendar |
| Backend | FastAPI, Pydantic | REST API and request validation |
| Data access | SQLModel, SQLAlchemy (async), asyncpg | ORM and database driver |
| Database | PostgreSQL | Storage and overlap protection |
| Migrations | Alembic | Versioned schema changes |
| Auth | JWT in HTTP-only cookies, bcrypt, rate limiting | Admin and customer sessions |
| Email | Brevo (transactional API) | Booking-related emails |
| PDF | fpdf2 | Daily plans |
| Infrastructure | Docker, Docker Compose, Coolify, Traefik | Container build, deployment, TLS |

## System Architecture

```mermaid
flowchart LR
    Browser["Browser"] -->|HTTPS| FE["Next.js frontend"]
    FE -->|"/api/* (same origin)"| API["FastAPI backend<br/>routers + domain services"]
    API --> ORM["SQLModel / SQLAlchemy"]
    ORM --> DB[("PostgreSQL")]
    API -->|HTTPS API| Mail["Email provider"]
```

The browser only talks to its own origin; Next.js forwards API calls to the backend. Business rules sit in domain services rather than in route handlers. More detail: [architecture.md](docs/architecture.md).

## Booking Workflow

1. The customer selects services and a team member.
2. The backend computes free start times for the whole combined duration.
3. On submit, the backend re-validates the exact slot and the totals the customer saw.
4. The database accepts the appointment only if it does not overlap another confirmed one.
5. A confirmation email is sent in the background and the customer sees the confirmation page.

Full sequence diagram: [booking-workflow.md](docs/booking-workflow.md).

## Engineering Challenges

Details, trade-offs and evidence are in [engineering-challenges.md](docs/engineering-challenges.md).

1. **Preventing double bookings.** Layered protection: server-side slot validation, an application-level overlap check and a PostgreSQL `EXCLUDE` constraint as the final guarantee, with uniform `409` conflict handling.
2. **Dynamic scheduling.** Availability is computed on demand from hours, schedules, exceptions and existing bookings; combined services are treated as one block and stored as a snapshot.
3. **Time zones.** The database stores UTC; salon time is Europe/Berlin and is converted per date. A reviewed migration converted historic data, including daylight-saving edge cases.

## Data Management

The data model separates master data (services, team, hours), scheduling data (working intervals, exceptions) and transactional data (customers, appointments); see [data-model.md](docs/data-model.md). Integrity rules live in the database where possible: the overlap constraint, a check that an appointment belongs to either a customer or a named guest, and unique cancellation tokens. The project includes a script to anonymise inactive customer records.

## Testing & Quality Assurance

Claude Code ran the suites locally on a throwaway copy with synthetic data (December 2026), with dependencies installed exactly as pinned in the lockfile:

| Suite | Result |
|---|---|
| Backend (pytest, in-memory SQLite) | 257 collected: 240 passed, 17 skipped, 0 failed |
| PostgreSQL-only tests (throwaway Docker database) | 15 passed (these are 15 of the 17 skipped above) |
| Uvicorn trust-boundary tests (opt-in) | 2 passed (the other 2 skipped) |
| Frontend time-zone tests (Node test runner) | 7 passed |
| TypeScript type check | no errors |
| Production build (`next build`) | succeeded |
| ESLint | 29 errors and 6 warnings reported (not fixed) |

Limits worth stating: the repository has no continuous-integration pipeline, so tests are run manually; the suite checks behaviour, not performance or load; and there are no automated browser (end-to-end UI) tests.

## Deployment

The frontend, backend and database run as containers defined in Docker Compose. A self-hosted Coolify instance builds and deploys them, and Traefik terminates HTTPS. Configuration is supplied through environment variables, and the backend refuses to start when required settings are missing.

## My Contribution

I worked with the salon to define booking requirements and directed AI coding agents during implementation. The salon needed customers to book several services together while respecting each team member’s schedule.

## AI-Assisted Development

The code was produced with coding agents, mainly **Claude Code** and **Gemini CLI**, following a **spec-driven workflow**: each feature phase has a specification, plan and task list in the repository (`specs/`), and agent instruction files define conventions such as the domain vocabulary and design rules. Decisions, regressions and open findings are documented in Markdown alongside the code.

This is AI in the *development process*. **The product itself has no AI features.**

## Project Status

In production and in use. Recent work covered a public redesign, a combined-service booking flow and a time-zone correction. 

## Live Application

[https://azzam-salon.de](https://azzam-salon.de)

## Author

**Yamen Sandakli**
B.Sc. Artificial Intelligence student, BTU Cottbus-Senftenberg, Germany

[GitHub](https://github.com/YamenSA) · [LinkedIn](https://www.linkedin.com/in/yamen-sandakli-2b3401320/)

[← Back to the main portfolio](../README.md)
