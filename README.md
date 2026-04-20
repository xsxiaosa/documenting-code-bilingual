# documenting-code-bilingual

A reusable skill for adding and improving code comments with bilingual defaults, repository-aware conventions, and caller-focused API documentation.

## What It Is

`documenting-code-bilingual` helps an agent document code without drifting into low-value narration. It defaults to bilingual comments with Chinese first and English second, but it explicitly prioritizes user instructions, repository rules, and existing local style over the default.

The skill is designed for:

- adding comments, docstrings, JSDoc, XML docs, or API documentation
- repositories with explicit documentation rules
- public or exported APIs, shared models, protocol types, and non-obvious helpers
- variadic parameters that need real caller examples
- larger documentation passes that should be split across workers safely

## Repository Contents

- `SKILL.md`: the main skill definition
- `comment-templates.md`: concise syntax examples for common languages and comment styles

## Key Behaviors

- Chooses comment language mode in a strict priority order
- Forces repository triage before large documentation passes
- Pushes comments toward contract, usage, constraints, and side effects
- Requires realistic caller-side examples for variadic parameters
- Separates main-agent policy ownership from worker file-local edits

## Install

### Claude Code

Copy this directory to:

```text
~/.claude/skills/documenting-code-bilingual
```

Required files:

- `SKILL.md`
- `comment-templates.md`

### Codex / Agents

Copy this directory to one of these locations:

```text
~/.agents/skills/documenting-code-bilingual
$CODEX_HOME/skills/documenting-code-bilingual
```

Keep the file names unchanged.

## Usage

Use this skill when you want an agent to:

- add or improve code comments
- follow repository documentation conventions
- write bilingual comments consistently
- document exported APIs for callers instead of narrating implementation
- split a large documentation pass into safe file-scoped chunks

## Notes

- The repository intentionally keeps the skill small and portable.
- `comment-templates.md` is a supporting reference and is meant to be loaded only when syntax examples are needed.
- No license file is included yet. Add one before broad open-source reuse if needed.
