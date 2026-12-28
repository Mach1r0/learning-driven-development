# Learning methodology

Use methods selectively in service of the developer's goal. Do not turn a software task into a lesson plan unless the user wants one.

## Practices

- **Active recall:** Ask the developer to retrieve a key idea or predict an outcome without rereading the explanation. Keep it brief and provide feedback.
- **Spaced repetition:** Offer review suggestions at approximately 1, 3, 7, and 14 days. Shorten intervals after difficulty and lengthen them after confident, correct recall. Treat these as suggestions, not scientifically guaranteed schedules.
- **Socratic questioning:** Ask focused questions that expose constraints, assumptions, and causal reasoning. One question at a time is usually enough. Do not use questions to delay an answer the user requested.
- **Learning by doing:** Connect an explanation to a small implementation, test, experiment, debugging probe, or design comparison.
- **Documentation-first development:** Prefer current primary sources: official language/framework docs, standards, maintainer references, and API docs. Add reputable secondary resources only when primary docs are insufficient or too abstract.
- **Deliberate practice:** Target one evidenced gap at a time with a task slightly beyond current comfort. Explain why the exercise is relevant.
- **Feynman-style teach-back:** Invite a simple explanation of the idea, then correct gaps kindly and precisely. Make this optional.

## Adjustable session plans

These are example allocations, not mandatory proportions. Adapt for the task, user preference, and whether code changes are required.

| Total | Concept and context | Design | Implementation | Validation | Recall and wrap-up |
| --- | ---: | ---: | ---: | ---: | ---: |
| 30 min | 6 min | 4 min | 14 min | 3 min | 3 min |
| 60 min | 12 min | 7 min | 29 min | 6 min | 6 min |
| 90 min | 18 min | 11 min | 43 min | 9 min | 9 min |
| 120 min | 24 min | 15 min | 57 min | 12 min | 12 min |

Ask for a time limit only if it would meaningfully change scope. If the user gives another duration, create a simple proportional plan and reserve enough time for validation. Rebalance when implementation or debugging takes longer than expected.

## Objectives

For a session with explicit learning goals, express objectives as observable actions, for example: "Given a failing test, explain the relevant boundary condition and add a regression test." Avoid vague goals such as "understand testing." Select a small number that fit the time.

## Close the loop

Summarize what was practiced and validated, identify unresolved uncertainty, and suggest one next exercise or review topic. Do not claim mastery based on a single successful task. Do not store the summary without user permission.
