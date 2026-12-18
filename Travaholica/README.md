# Travaholica

**An eclipse expedition website that turns travel research into structured, actionable inquiries.**

`Astro 7` · `TypeScript` · `PostgreSQL` · `Vercel`

**Live client project · September–November 2026** · [Visit Travaholica](https://travaholica.com/)

## Overview

Travaholica presents an eight-day group expedition to Cairo and Luxor for the August 2027 total solar eclipse. It is a client project for a tour operator serving international travelers, including eclipse observers and photographers planning around a fixed event date.

## At a Glance

| Area | What the product provides |
| --- | --- |
| Travel planning | Expedition overview, daily itinerary, logistics, pricing and FAQs |
| Visitor actions | Guest priority-list registration and categorized inquiries |
| Delivery | Prerendered marketing pages and on-demand form processing |
| Project role | Client communication, product and UI direction, AI-assisted implementation coordination, and delivery |

## The Problem

Travelers need enough detail to evaluate an international trip before sharing contact information. The operator needs useful submissions with a clear distinction between registering interest and securing a place. At the same time, departure dates, the daily program, and the payment schedule must stay consistent wherever they appear.

## The Solution

The home page introduces the expedition and links to the detailed itinerary. A priority-list form captures interest and room preferences. A separate inquiry form captures questions by category. Both send acknowledgments and operator notifications after storing submissions.

## Product Experience

- **[Expedition overview](https://travaholica.com/)** — Travel dates, eclipse context, logistics, inclusions, and pricing in one editorial page.
- **[Day-by-day itinerary](https://travaholica.com/itinerary)** — A chronological program with expandable day details.
- **[Priority list](https://travaholica.com/reserve)** — A guest registration form that explains what happens after an expression of interest.
- **[Contact and inquiries](https://travaholica.com/kontakt)** — A direct route for questions from travelers and organizations.

## Responsive Design

The wide-screen layout places related copy and visuals side by side. On phones, sections stack in reading order and detailed schedules remain available through disclosures. The forms use labeled fields and grouped choices at both widths. The linked live pages show the product at the reader’s viewport size.

## Key Features

| Feature | Implementation |
| --- | --- |
| Travel presentation | Editorial overview and a dedicated itinerary |
| Structured content | Schema-validated expedition facts, pricing, schedules and photo metadata |
| Lead generation | A priority list with party size and room preferences |
| Enquiry management | Categorized submissions stored for operator follow-up |
| Email notifications | Transactional acknowledgments and operator notifications |
| Form validation | Server validation with field feedback in the enhanced flow |
| Responsive experience | Breakpoint-based layouts, optimized images and native disclosures |

## Technology Stack

| Category | Technology | Purpose |
| --- | --- | --- |
| Frontend | Astro 7, TypeScript, CSS | Page templates, shared design tokens and progressive enhancement |
| Backend | Astro endpoints, Zod | Request handling and schema validation |
| Persistence | PostgreSQL, Supabase, Drizzle ORM | Store leads and notification outcomes |
| Delivery | Vercel, Brevo | Static hosting, on-demand functions and transactional email |
| Quality | Playwright, axe, Node test runner, ESLint | Browser checks, accessibility scans, build rules and linting |

## System Architecture

```mermaid
flowchart LR
  Browser -->|Read pages| Astro["Astro site"]
  Astro --> Static["Prerendered content"]
  Astro --> Forms["On-demand form pages"]
  Browser -->|Submit form| API["Serverless form endpoint"]
  API --> Validate["Server validation"]
  Validate --> Data["Drizzle data layer"]
  Data --> DB["PostgreSQL"]
  API -->|After insert| Mail["Transactional email provider"]
  Mail -->|Send result| API
  API -->|Record send result| Data
```

Astro builds the travel content into static HTML. On-demand routes handle form pages and requests that depend on submitted data. [Architecture details](docs/architecture.md) · [Rendering and content validation](docs/rendering-architecture.md)

## Lead Capture Workflow

```mermaid
sequenceDiagram
  actor Visitor
  participant API as Form endpoint
  participant DB as PostgreSQL
  participant Mail as Email provider
  Visitor->>API: Submit form
  API->>API: Check honeypot
  API->>DB: Check and record request quota
  API->>API: Validate form fields
  API->>DB: Save lead with pending send statuses
  loop Each configured notification
    API->>Mail: Attempt send
    alt Provider accepts message
      API->>DB: Record sent status
    else Attempts exhausted
      API->>DB: Record failed status
    end
  end
  API-->>Visitor: Acknowledge saved submission
```

The sequence follows a valid inquiry. Send status records the application’s interaction with the provider. [Rejections, redirects and failure handling](docs/lead-capture-workflow.md)

## Engineering Challenges

| Problem | Technical approach | Trade-offs | Outcome |
| --- | --- | --- | --- |
| An email outage could hide a new inquiry | Insert the lead before sending and track each notification separately | Inline retries add request latency and status writes are best effort | A saved inquiry survives a provider send failure |
| Forms need to work with JavaScript disabled | Use native HTML forms and shared endpoints with JSON or redirect responses | The redirect path has coarser error feedback | Both interaction paths use the same server validation |
| Trip facts appear on multiple pages | Validate structured content and check itinerary dates and installment totals during rendering | Invalid edits can block a build | Affected pages derive facts from shared content and validations |

[Engineering challenge notes](docs/engineering-challenges.md)

## Data Management

The database keeps inquiries and priority-list requests as separate records. Lead inserts include consent metadata, and the two notification statuses are maintained independently. Structured fields are validated on the server before a lead is saved.

## Performance & Accessibility

The site uses prerendered pages, Astro image variants and self-hosted webfonts. Accessibility measures include keyboard focus styles, semantic form controls, reduced-motion handling and a native submission path. In three Lighthouse runs per profile against the locally served production build, median homepage LCP was 0.45 seconds on desktop and 1.66 seconds on the simulated mobile profile. A separate mobile axe scan reported zero automated violations across four page states and flagged contrast cases for manual review. These are local lab results.

## Testing & Quality Assurance

Browser tests cover navigation, form submission, validation, the JavaScript-disabled path and selected accessibility behaviors. Local submission tests use an in-memory PostgreSQL-compatible database and a log-only email transport. Build checks cover content, publication rules, and server-only configuration. The local Chromium suite covered 313 distinct cases across 901 profile-specific instances. It recorded 883 passes, 11 skips, and seven failures across three layout assertions.

## Deployment

The Astro Vercel adapter packages static files and on-demand functions in one build. The case study describes the repository architecture and the publicly observable travel experience.

## My Contribution

I handled client communication and requirements gathering, shaped the product and directed the UI and UX. I coordinated implementation and website delivery. I used AI coding agents for a substantial part of the technical implementation and guided their work with project requirements.

## AI-Assisted Development

Spec Kit artifacts capture requirements, plans and tasks. Coding agents helped translate those specifications into implementation. This was an AI-assisted engineering workflow for a travel website.

## Project Status

The travel site is publicly live. The priority list captures interest ahead of booking. Online payment is disabled.

## Live Application

[travaholica.com](https://travaholica.com/)

## Source Code Availability

Travaholica was developed for a client. The application source remains private. This case study summarizes the product and architecture for portfolio review.

## Author

**Yamen Sandakli** · B.Sc. Artificial Intelligence student, BTU Cottbus-Senftenberg, Germany

[GitHub](https://github.com/YamenSA) · [LinkedIn](https://www.linkedin.com/in/yamen-sandakli-2b3401320/) · [Portfolio index](../README.md)
