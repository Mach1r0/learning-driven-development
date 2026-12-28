# Contributing

Thank you for helping make Learning-Driven Development more useful and accessible.

## Principles

- Keep the skill generic across programming languages, frameworks, and experience levels.
- Preserve user autonomy: learning is an invitation, not a gate to getting work done.
- Ask only questions that change the next useful step; make reasonable assumptions explicit.
- Treat proficiency as evidence-based and provisional, never as a judgment of the person.
- Prefer authoritative documentation and small experiments over unsupported claims.
- Keep the installable skill self-contained, dependency-free, and privacy-conscious.

## Proposing a change

1. Describe the user problem and the behavior you want to improve.
2. Update the smallest relevant skill or reference document.
3. Add or revise evaluation scenarios for behavior changes.
4. Check that examples work across domains and do not imply that one workflow suits every task.
5. Note any trade-offs or platform-specific assumptions in the pull request.

## Local checks

There is no build step. Review Markdown links and headings, verify that referenced files exist, and walk through relevant scenarios in `tests/evaluation-scenarios.md`. Do not add a dependency or persistence mechanism unless the change has a clear user benefit and an explicit privacy design.

## Scope

This repository provides agent instructions and optional learning worksheets, not an assessment credential, formal educational diagnosis, or automated guarantee of skill. Avoid collecting real user data in examples and tests.
