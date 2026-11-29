# my-agent-skills

Practical, harness-agnostic Agent Skills for organizing media, files, and everyday workflows, built on the open [Agent Skills](https://agentskills.io) standard.

## Skills

| Skill | Description |
| :--- | :--- |
| [spotify-playlist-organizer](./skills/spotify-playlist-organizer/SKILL.md) | Audits, deduplicates, categorizes, sorts, and structures Exportify Spotify `.csv` exports into clean playlist hierarchies with ready-to-paste Spotify URI files. |

## Installation

### Using the Skills CLI

```bash
npx skills add t-litwinek/my-agent-skills
```

### Manual installation

Copy any folder from `skills/` into your agent's skills directory:

- **Antigravity / universal:** `.agents/skills/<skill-name>/`
- **Claude Code:** `.claude/skills/<skill-name>/` (or `~/.claude/skills/<skill-name>/`)
- **Cursor:** `.cursor/skills/<skill-name>/` (or `.agents/skills/<skill-name>/`)

## License

This repository is licensed under the [MIT License](./LICENSE).
