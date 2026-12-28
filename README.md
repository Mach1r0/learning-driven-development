# Learning-Driven Development

A reusable AI agent skill that turns AI-assisted software development into a structured learning experience through Socratic questioning, progressive guidance, active recall, and evidence-based technical assessment.

## Why this project?

AI can produce working code faster than a developer can build a mental model of it. Learning-Driven Development (LDD) helps users develop and verify that mental model while still allowing them to prioritize delivery when needed.

## What it provides

- **Learning mode** — default when this skill is explicitly invoked without a mode. Guides the developer through assessment, reasoning, implementation, and recall without immediately taking over.
- **Delivery mode** — implements directly, explains important decisions concisely, and validates with tests where practical.
- Progressive hints, from a question to a complete explained solution.
- A transparent 0–5 proficiency rubric based on demonstrated understanding.
- Adjustable time-boxed sessions, practical exercises, and spaced-repetition recommendations.
- Domain- and language-independent guidance, with examples across backend development, AI engineering, detection engineering, and debugging.

The skill does not require external packages, a database, or persistent user profiles. It never writes learning history unless the user asks it to. See [privacy and persistence](#privacy-and-persistence).

## Install

Copy `skills/learning-driven-development/` into a skills directory recognized by your agent platform.

For Claude Code, use `~/.claude/skills/` for all projects or `.claude/skills/` inside a single project. From the repository root:

```bash
mkdir -p ~/.claude/skills
cp -r skills/learning-driven-development ~/.claude/skills/
```

Then start a new session and invoke it with `/learning-driven-development`.

For Codex, user-level skills are commonly placed under `$CODEX_HOME/skills/` (often `~/.codex/skills/`); project-level installation can use the repository's configured skills directory.

Keep the directory name `learning-driven-development` and include its `SKILL.md`, `agents/`, `references/`, and `assets/` contents.

After installation, invoke the skill by name or ask your agent to use it for a software-development task. Platform support and discovery conventions can vary; consult the agent platform's current documentation.

## Quick start

- `Use learning-driven-development to help me implement pagination. I have 45 minutes and know basic HTTP.`
- `Use learning mode. Help me debug this race condition; ask before showing full code.`
- `Use delivery mode to add input validation. Explain the trade-offs and run relevant tests.`
- `Give me a level-2 hint.`
- `Switch to delivery mode and show the complete solution.`

Users can override the default at any time, request a complete solution, skip an assessment, or decline an exercise. The skill should adapt rather than block the task.

## Repository structure

```text
skills/learning-driven-development/  # Self-contained, installable skill
  SKILL.md
  agents/openai.yaml
  references/                       # Detailed workflow and rubrics
  assets/templates/                  # Optional user-facing worksheets
examples/                            # Representative use cases
tests/                               # Behavior evaluation scenarios
```

## Privacy and persistence

By default, the skill uses context available in the current conversation and project only. It must not create files, retain a profile, or save proprietary code, credentials, or personal learning data as a learning record without explicit user authorization. If a user requests tracking, ask what may be retained and where; provide a minimal, editable summary and avoid sensitive information.

## Development and evaluation

This is an instruction-based project with no runtime dependencies. Review `tests/evaluation-scenarios.md` to assess behavior manually or adapt those scenarios to an agent-evaluation harness. A strong result respects user overrides, avoids unnecessary interrogation, distinguishes evidence from estimates, and remains useful in both modes.

## Contributing

See [CONTRIBUTING.md](CONTRIBUTING.md). Please keep the installable skill self-contained and language-agnostic, and include representative behavior scenarios for changes to its workflow.

## License

MIT. See [LICENSE](LICENSE).
