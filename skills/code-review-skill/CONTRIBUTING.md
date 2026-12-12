# Contributing

Guidelines for contributing to this agent skill in [meiti-x/skills](https://github.com/meiti-x/skills).

## Layout

```
code-review-skill/
├── SKILL.md                 # Required: always loaded
├── README.md
├── CONTRIBUTING.md
├── LICENSE
├── reference/               # On-demand language / framework guides (English)
│   ├── react.md
│   ├── vue.md
│   ├── angular.md
│   ├── typescript.md
│   ├── nestjs.md
│   ├── python.md
│   ├── django.md
│   ├── fastapi.md
│   ├── php.md
│   ├── go.md
│   ├── rust.md
│   ├── kotlin.md
│   ├── c.md
│   ├── cpp.md
│   ├── architecture-review-guide.md
│   ├── performance-review-guide.md
│   ├── security-review-guide.md
│   ├── common-bugs-checklist.md
│   ├── code-quality-universal.md
│   ├── code-review-best-practices.md
│   └── cross-cutting/
├── assets/
└── scripts/
```

## Frontmatter

`SKILL.md` must include:

```yaml
---
name: skill-name
description: |
  What the skill does.
  Use when [activation scenarios].
---
```

- `name`: lowercase, digits, hyphens; max 64 chars
- `description`: max 1024 chars; include "Use when"

## Language policy

All `reference/**` content must be **English** (headings, prose, checklist items, and comments inside examples). Code, APIs, and identifiers stay as in the language under review.

## Severity labels

Use the same markers as `SKILL.md` Technique 4:

- 🔴 `[blocking]` — must fix before merge
- 🟡 `[important]` — should fix; discuss if disagree
- 🟢 `[nit]` — optional

## Add a language guide

1. Add `reference/<lang>.md` with short intro, TOC, sections, and a Review Checklist.
2. Link it from the language table in `SKILL.md`.
3. Mention it in `README.md`.

## Commits

Conventional Commits, e.g. `feat: add Go review guide`.

## License

MIT. Preserve upstream awesome-skills attribution where applicable.
