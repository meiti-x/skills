# Code Review Skill

Structured, modular code review skill for Cursor, Claude Code, Codex, OpenCode, and other agents.

Fork of [awesome-skills/code-review-skill](https://github.com/awesome-skills/code-review-skill) with custom process rules (Persian HTML deliverable, `AGENTS.md`, AuthZ, portfolio map). Guides under `reference/` are English.

## Install

```bash
npx skills add meiti-x/skills@code-review-skill
# or all skills in the monorepo
npx skills add meiti-x/skills
```

Skill path in this monorepo: `skills/code-review-skill/`.

## Features

- Progressive disclosure — core `SKILL.md` stays small; language guides load on demand
- Severity labels: `blocking` · `important` · `nit` · `suggestion` · `learning` · `praise`
- Security, performance, architecture, and universal quality guides
- Collaborative tone — questions over commands

## Language / framework guides

| Area | Guide |
|------|--------|
| Frontend | `reference/react.md`, `vue.md`, `angular.md`, `typescript.md` |
| Backend | `reference/nestjs.md`, `python.md`, `django.md`, `fastapi.md`, `php.md`, `go.md`, `rust.md` |
| Mobile / systems | `reference/kotlin.md`, `c.md`, `cpp.md` |
| Cross-cutting | `reference/architecture-review-guide.md`, `performance-review-guide.md`, `security-review-guide.md`, `code-quality-universal.md`, `common-bugs-checklist.md`, `code-review-best-practices.md`, `reference/cross-cutting/*` |

## Usage

```
Use code-review-skill to review this PR
```

## Layout

```
code-review-skill/
├── SKILL.md
├── README.md
├── LICENSE
├── CONTRIBUTING.md
├── reference/
├── assets/
└── scripts/
```

## License

MIT. Upstream © awesome-skills; modifications © [meiti-x](https://github.com/meiti-x).
