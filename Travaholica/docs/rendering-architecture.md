# Rendering and content validation

[Back to Travaholica](../README.md)

```mermaid
flowchart TD
  A["Astro build"] --> B["Prerender travel pages"]
  A --> C["Package on-demand routes"]
  B --> D["Static HTML and assets"]
  C --> E["Render form pages per request"]
  C --> F["Process form submissions per request"]
  F --> G["Validate, persist and notify"]
```

Travel content changes during editorial updates. Static generation keeps that work out of ordinary visits. The form pages read submission feedback on demand, while their endpoints need the request body and server-side integrations.

```mermaid
flowchart LR
  A["Structured travel content"] --> B["Collection schema validation"]
  B --> C["Page rendering and shared content checks"]
  C --> D["Itinerary day count and eclipse date"]
  C --> E["Installment total and date order"]
  D --> F["Prerendered pages"]
  E --> F
```

The collection schemas check content shape. The shared content layer checks the itinerary against the trip window and designated eclipse date, and checks that installment amounts sum to the advertised total. Dates and amounts feed the relevant public page components.
