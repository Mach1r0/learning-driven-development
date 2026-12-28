# Example: backend development

## Scenario

A developer asks for help adding cursor-based pagination to an existing API and says they know basic HTTP but have not implemented pagination before.

## Learning-mode behavior

1. Inspect the API conventions and tests first. Confirm the expected ordering and response shape from project context; ask only if those requirements are missing and consequential.
2. Establish the key concept briefly: a cursor represents a stable position in an ordered result set. Explain why a unique tie-breaker matters when timestamps can match.
3. Ask the developer to predict what happens when records are inserted between page requests, or give a choice of ordering strategies.
4. Offer a small design outline and invite a proposal. If they ask for code, implement the handler and tests rather than making them earn it.
5. Validate first, middle, and final pages, invalid cursors, and stable ordering. Report tests actually run.
6. Optionally ask them to explain why an offset can become inconsistent as data changes.

## Delivery-mode behavior

Implement the endpoint using project conventions, add tests for ordering and invalid cursors, run relevant tests, and concisely explain cursor stability versus offset simplicity. State assumptions and unverified cases.

## Avoid

Do not assume a particular web framework, database, or cursor encoding. Do not use a numeric rating unless the developer demonstrates understanding and wants assessment.
