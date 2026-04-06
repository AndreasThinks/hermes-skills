# Hermes Skills — AndreasThinks

Curated skills for [Hermes Agent](https://hermes-agent.nousresearch.com/).

## Available Skills

### cline

Delegate coding tasks to [Cline CLI](https://cline.bot/cli) — open-source autonomous coding agent.

**What it covers:**
- One-shot tasks, CI/CD automation, parallel workstreams
- Multi-pass implementation patterns (plan → implement → review → fix)
- Opus review cycles for large features
- Cline Kanban with dependency chains and autonomous workflows
- Known pitfalls and failure modes

**Install:**
```bash
hermes skills install AndreasThinks/cline
```

Or clone this repo and load locally:
```bash
git clone https://github.com/AndreasThinks/hermes-skills.git
hermes skills load ./hermes-skills/cline
```

---

## Publishing

Skills are published to [ClawHub](https://clawhub.ai/) and available via:
```bash
hermes skills install <skill-name>
```

## License

MIT
