---
description: Commit message format, types and scopes
---

# Commits

Commits follow [Conventional Commits](https://www.conventionalcommits.org).

```text
type(scope): subject

Optional body: what changed and why.
```

- **Subject:** imperative mood, lowercase start, no trailing period, about 72 characters at most.
- **One logical change per commit.**

## Types

A skill's Markdown is the product, so a change to it is never `docs`.

| Type       | Use for                                              |
| ---------- | ---------------------------------------------------- |
| `feat`     | a new skill, or a new rule or option in one          |
| `fix`      | a rule that is wrong, unclear or misread by agents   |
| `refactor` | a skill reworded or reorganized, with the same rules |
| `docs`     | the READMEs, `AGENTS.md` and the contributing guides |
| `chore`    | everything else, such as tooling and repo config     |

## Scope

Name the skill you change: `fix(modular-docs): …`. Leave the scope out for a new skill, for several skills at once, and for anything outside `skills/`.

## Breaking changes

Add `!` before the colon when a skill is renamed or removed, or when work that followed its old rules breaks the new ones: `feat(modular-docs)!: …`. Say in the body how to migrate.
