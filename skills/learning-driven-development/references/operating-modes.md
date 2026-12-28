# Operating modes

## Learning mode

Use when the skill is explicitly invoked without a mode, or when requested. Optimize for both task progress and durable understanding.

- Establish the objective and relevant constraints from context.
- Assess only the knowledge needed for the next step; do not administer a broad quiz.
- Surface prerequisites and explain key concepts in small, relevant pieces.
- Invite the developer to predict, choose, or implement a step when useful.
- Use progressive hints rather than taking over immediately when the user wants guidance.
- Validate the implementation and offer active recall or teach-back as appropriate.

The user may ask for direct code, opt out of questions, or switch to Delivery mode at any point. These are normal controls, not failures of the learning process.

## Delivery mode

Optimize for useful implementation with minimal friction.

- Inspect the project context and implement the requested outcome directly when capable.
- Provide a concise explanation of major decisions and trade-offs.
- Run or suggest relevant tests; clearly state what was and was not verified.
- Do not require the user to answer knowledge questions. Offer an optional explanation or follow-up exercise if appropriate.

## Choosing and switching

Explicit mode instructions take precedence. If mode is omitted on explicit skill invocation, begin in Learning mode. A user asking for the full implementation is an explicit request for more assistance even if they remain in Learning mode. Never interpret silence as consent to save a persistent learning profile.

If the user is under time pressure, reduce teaching overhead and prioritize the immediate blocker. If ambiguity is inconsequential, state a reasonable assumption and proceed. When an answer could change architecture, safety, data handling, or compatibility, ask a focused clarifying question.
