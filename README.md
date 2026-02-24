# Claude Code Skills

A collection of reusable Claude Code skills, commands, and agents.

## Installation

Copy any skill file into your project's `.claude/skills/` directory:

```bash
# Example: install the model deprecation scanner
mkdir -p <your-project>/.claude/skills
cp skills/check-alerts.md <your-project>/.claude/skills/
```

Then invoke it in Claude Code with `/check-alerts`.

## Available Skills

| Skill | Command | Description |
|---|---|---|
| [check-alerts](skills/check-alerts.md) | `/check-alerts` | Scans your codebase for LLM model references and checks live provider sources for deprecations/retirements |

## Structure

```
skills/    — Claude Code skills (invoked via /command-name)
commands/  — Custom commands (future)
agents/    — Custom agents (future)
```

## Contributing

To add a new skill:
1. Create a markdown file in `skills/` named after the command (e.g., `my-skill.md`)
2. Follow the existing skills as a template
3. Update this README with the new entry
