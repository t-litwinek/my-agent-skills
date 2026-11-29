# my-agent-skills

Practical, harness-agnostic Agent Skills for organizing media, files, and everyday workflows, built on the open [Agent Skills](https://agentskills.io) standard.

## Skills

| Skill | Description |
| :--- | :--- |
| [spotify-playlist-organizer](./skills/spotify-playlist-organizer/SKILL.md) | Audits, deduplicates, categorizes, sorts, and structures Exportify Spotify `.csv` exports into clean playlist hierarchies with ready-to-paste Spotify URI files. |

## Installation

### Using the Skills CLI (`npx skills`)

```bash
# Interactive
npx skills add t-litwinek/my-agent-skills

# Non-interactive (recommended for agents/scripts) — global install
npx skills add t-litwinek/my-agent-skills --skill spotify-playlist-organizer -g -y

# Non-interactive — current project only
npx skills add t-litwinek/my-agent-skills --skill spotify-playlist-organizer -y
```

### Using the GitHub CLI (`gh skill`)

```bash
gh skill install t-litwinek/my-agent-skills spotify-playlist-organizer
```

### Manual installation

Copy the **entire** skill folder from `skills/<skill-name>/` (including its `references/` subfolder — do not copy only `SKILL.md`) into your agent's skills directory:

| Agent | Project scope | Global (user) scope |
| :--- | :--- | :--- |
| **Universal** (Antigravity, Codex, Cursor, etc.) | `.agents/skills/<skill-name>/` | `~/.agents/skills/<skill-name>/` |
| **Antigravity** | `.agents/skills/<skill-name>/` | `~/.gemini/config/skills/<skill-name>/` |
| **Claude Code** | `.claude/skills/<skill-name>/` | `~/.claude/skills/<skill-name>/` |
| **Cursor** | `.cursor/skills/<skill-name>/` | `~/.cursor/skills/<skill-name>/` |

### Claude.ai / Claude Desktop (`.zip` upload)

Download the pre-packaged `<skill-name>.zip` from [GitHub Releases](https://github.com/t-litwinek/my-agent-skills/releases) and upload it under **Settings → Customize → Skills**.

## License

This repository is licensed under the [MIT License](./LICENSE).
