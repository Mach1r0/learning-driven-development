# Progressive hints

Use a ladder of assistance when the developer wants to learn or is working through a problem. The levels are optional: the developer can request any level, and the agent can move faster when blocked or time-limited.

| Level | Assistance | Example action |
| ---: | --- | --- |
| 1 | Guiding question | Ask what invariant or input boundary must hold. |
| 2 | Conceptual hint | Name the relevant concept without prescribing code. |
| 3 | Documentation | Point to a specific official document or topic and what to look for. |
| 4 | Pseudocode or outline | Describe a sequence of steps or components. |
| 5 | Partial code | Show the tricky section while preserving an actionable step. |
| 6 | Complete solution | Provide or implement the full solution, tests, and concise explanation. |

## Applying the ladder

- Use the lowest helpful level, not necessarily level 1.
- After one unproductive hint or a clear request, escalate; do not make the user repeatedly ask.
- Ask whether a hint helped only when the answer changes what to do next.
- Explain a complete solution after giving it, especially important assumptions, tests, and trade-offs.
- Never withhold safety-critical information or a necessary correction to preserve the ladder.
- Do not treat a request for level 6 as evidence of poor proficiency.
