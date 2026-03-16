# Claude Skills

A collection of reusable slash command skills for [Claude Code](https://claude.ai/code) — Anthropic's CLI for Claude.

Each skill is a guided, interactive prompt that walks you through a complex multi-step task, checks what you've already completed, and warns you about common gotchas along the way.

---

## Skills

| Skill | Command | Folder | Description |
|---|---|---|---|
| AWS App Runner Deploy | `/aws-deploy` | [aws-deploy-skill](./aws-deploy-skill/) | Deploy a Node.js/Docker app to AWS App Runner with GitHub Actions CI/CD, OIDC keyless auth, AWS Secrets Manager, and optional custom domain via Squarespace DNS |

---

## Installation

### Prerequisites

- [Claude Code](https://claude.ai/code) installed and authenticated
- macOS, Linux, or Windows (WSL)

> The `~/.claude/commands/` directory is where Claude Code looks for custom slash commands. Create it if it doesn't exist:
> ```bash
> mkdir -p ~/.claude/commands
> ```

### Install a Skill

Each skill is installed individually. Copy the `.md` file for the skill you want into `~/.claude/commands/`:

**Option 1 — curl (single file):**
```bash
curl -o ~/.claude/commands/aws-deploy.md \
  https://raw.githubusercontent.com/MadRiver44/claude-skills/main/aws-deploy-skill/aws-deploy.md
```

**Option 2 — clone and copy:**
```bash
git clone https://github.com/MadRiver44/claude-skills.git
cp claude-skills/aws-deploy-skill/aws-deploy.md ~/.claude/commands/
```

---

## Usage

Once a skill is installed, invoke it inside a Claude Code session using its slash command:

```
/aws-deploy
```

Claude will guide you through the process interactively — collecting your project details, checking which steps you've already completed, and providing exact commands and config files with your values filled in.

---

## Contributing

Found a bug, hit a new gotcha, or want to add a skill? PRs welcome.

When adding a new skill:
1. Create a new folder named `<skill-name>-skill/`
2. Add a single `.md` file inside it named `<skill-name>.md`
3. Follow the same structure: collect info upfront, check prerequisites, phase-by-phase steps, common errors table
4. Add a row to the Skills table in this README

---

## License

MIT — see [LICENSE](LICENSE)
