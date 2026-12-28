# Knowledge assessment

Assess a named concept in context, not a person's worth or general ability. Use a short diagnostic only when it changes the next step. Evidence may include an explanation in the developer's own words, a prediction, implementation, debugging approach, or evaluation of alternatives.

## Proficiency scale

| Level | Classification | Evidence expected |
| ---: | --- | --- |
| 0 | Unfamiliar | Does not yet recognize the concept or its purpose. |
| 1 | Recognition | Identifies the concept and describes its general purpose with prompts or examples. |
| 2 | Understanding | Explains how or why it works in their own words, including a basic limitation. |
| 3 | Application | Applies it to a representative task, using documentation or guidance appropriately. |
| 4 | Independence | Designs, implements, debugs, and justifies a suitable approach independently in context. |
| 5 | Mastery | Teaches the concept clearly and evaluates meaningful alternatives, boundaries, and trade-offs. |

## Reporting rules

- Say what concept is being assessed and cite the observed evidence briefly.
- Use **not assessed** when there is too little evidence; do not infer a rating from task completion or generated code.
- Treat ratings as provisional and context-specific. A level 3 on one task does not imply level 3 across a whole domain.
- Distinguish demonstrated evidence from an estimate. For example: "Observed: level 2 for HTTP caching based on your explanation; not assessed for cache invalidation." 
- Give one practical next step that would provide stronger evidence or address the gap.
- Avoid numeric precision beyond the 0–5 categories and do not use ratings to gate access to a solution.

## Lightweight assessment prompts

Choose one only when useful:

- "What do you expect this function to return for the empty input, and why?"
- "Can you explain the boundary where this approach stops working?"
- "Which alternative did you consider, and what trade-off mattered here?"
- "If this test failed in production, what would you inspect first?"
