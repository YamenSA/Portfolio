# Lead capture workflow

[Back to Travaholica](../README.md)

The main case study diagrams the valid path. The endpoint parses the form body, checks a honeypot, checks the database-backed quota and validates field values. Invalid input can return field-specific JSON errors. The native form path uses Post/Redirect/Get with a status marker so the destination can render feedback.

A valid inquiry is stored with separate pending statuses for the acknowledgement and the operator notification. The handler attempts each configured send after the insert. The mail helper retries failed provider requests with a finite backoff. Status updates are best effort. A worker interruption can leave a notification pending, and an exhausted send still leaves the saved inquiry available. The response acknowledges the submission. It does not report inbox delivery or confirm a booking.
