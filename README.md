# meiti-x/skills

Personal agent skills monorepo. Install with [`npx skills`](https://skills.sh/).

## Install

```bash
# all skills in this repo
npx skills add meiti-x/skills

# one skill
npx skills add meiti-x/skills@code-review-skill
```

## Skills

| Skill | Description |
|-------|-------------|
| [`code-review-skill`](./skills/code-review-skill/) | Structured multi-language code review (Persian HTML deliverable, AGENTS.md / AuthZ / portfolio checks). Fork of [awesome-skills/code-review-skill](https://github.com/awesome-skills/code-review-skill) with local customizations. |

## Add another skill

1. Create `skills/<name>/SKILL.md` (YAML frontmatter: `name`, `description`).
2. Push to `main`.
3. Installers use `npx skills add meiti-x/skills@<name>`.

## License

MIT. `code-review-skill` retains upstream MIT copyright from awesome-skills; modifications © meiti-x.
