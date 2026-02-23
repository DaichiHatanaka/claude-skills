# claude-skills

A collection of Claude Code skills and plugins by [@DaichiHatanaka](https://github.com/DaichiHatanaka).

## Available Skills

| Skill | Description |
|-------|-------------|
| [frontend-design](./plugins/frontend-design/) | Create distinctive, production-grade frontend interfaces |

## Installation

### Option 1: Claude Code Plugin Marketplace

Add this repo as a marketplace, then install individual plugins:

```
/plugin marketplace add DaichiHatanaka/claude-skills
/plugin install frontend-design
```

### Option 2: npx skills (skills.sh)

Install individual skills directly:

```bash
npx skills add DaichiHatanaka/claude-skills@frontend-design
```

## Repository Structure

```
claude-skills/
├── plugins/                        # Claude Code Plugin Marketplace format
│   └── frontend-design/
│       ├── .claude-plugin/
│       │   └── plugin.json
│       ├── skills/
│       │   └── frontend-design/
│       │       └── SKILL.md
│       └── README.md
└── frontend-design/                # npx skills format
    └── SKILL.md
```

## License

Apache License 2.0 — see [LICENSE](./LICENSE).
