# Engineering challenges

[Back to Travaholica](../README.md)

## Reliable lead capture

**Problem.** A lost email should leave a lead available for follow-up.

**Technical approach.** Store the validated submission before sending two independent notifications. Retry failed provider calls and record each send result separately.

**Trade-offs.** The handler waits for send attempts. An interruption between the insert, provider calls and status updates can leave pending results.

**Outcome.** The database record is independent of the provider’s acceptance of the send request.

## Progressive enhancement

**Problem.** Travelers need a usable form when scripts fail to load or JavaScript is disabled.

**Technical approach.** Submit native HTML forms to the same endpoints used by the enhanced interaction. The enhanced request asks for JSON and maps server errors to fields. The native path redirects to the page and renders server feedback.

**Trade-offs.** Native redirects preserve less field context and show coarser errors.

**Outcome.** Both paths reach the same server validation and storage logic.

## Build-time business validation

**Problem.** Trip timing and prices recur across the marketing and registration journey.

**Technical approach.** Define structured collections, derive itinerary dates from the trip start, and check day numbering, eclipse-day agreement and the installment total.

**Trade-offs.** Inconsistent content can stop page generation and requires an editor to reconcile the underlying facts.

**Outcome.** Related page views share validated inputs and the build can reject inconsistent travel data.
