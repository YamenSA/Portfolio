# System architecture

[Back to Travaholica](../README.md)

Astro serves the travel presentation as static HTML. Guest form pages render on demand, so a redirected form submission can show a result. The browser POSTs form-encoded data to serverless endpoints. Drizzle uses PostgreSQL for persistent records, while Brevo handles transactional acknowledgments and operator notifications.

| Boundary | Responsibility |
| --- | --- |
| Browser | Navigation, native HTML forms and optional enhanced feedback |
| Site build | Load structured content, validate schemas, render public travel pages |
| Runtime | Apply request and input checks, save a submission and request email sends |
| Database | Maintain distinct inquiry and priority-list records with consent and send status |
| Mail provider | Accept transactional send requests |

The database-backed quota is shared across function instances. Provider requests happen after database persistence. The product’s send statuses capture send attempts. Inbox delivery would require separate evidence.

[Lead workflow](lead-capture-workflow.md) · [Rendering](rendering-architecture.md)
