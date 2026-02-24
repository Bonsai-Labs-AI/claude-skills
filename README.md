# Bonsai Labs — Claude Code Skills

A collection of reusable Claude Code skills, commands, and agents.

## Installation

Copy a skill directory into your project's `.claude/skills/`:

```bash
# Example: install the LLM model checker
cp -r skills/check-llm-models <your-project>/.claude/skills/

# Example: install the clockify time tracker
cp -r skills/clockify <your-project>/.claude/skills/
```

Then invoke it in Claude Code with `/check-llm-models` or `/clockify`.

## Available Skills

| Skill | Command | Description |
|---|---|---|
| [check-llm-models](skills/check-llm-models/SKILL.md) | `/check-llm-models` | **Auto-trigger.** Scans your codebase for LLM model references and checks live provider sources for deprecations/retirements |
| [clockify](skills/clockify/SKILL.md) | `/clockify` | Full time-tracking workflow — collects calendar events + git commits, assigns projects, distributes hours, and batch-uploads to Clockify |

---

## Auto-trigger Setup (check-llm-models)

The `check-llm-models` skill should run **at the start of every new development task** to catch deprecated models early. Two enforcement options:

### Option A — CLAUDE.md instruction (recommended)

Add the following to your project's `CLAUDE.md` (or `~/.claude/CLAUDE.md` for global):

```markdown
## Mandatory Checks
Always run /check-llm-models at the start of every new task before writing any code.
```

Claude Code treats CLAUDE.md instructions as strong guidance and will follow this consistently.

### Option B — SessionStart hook (strict enforcement)

Add to your project's `.claude/settings.json` (or `~/.claude/settings.json` for global):

```json
{
  "hooks": {
    "SessionStart": [
      {
        "matcher": "startup",
        "hooks": [
          {
            "type": "command",
            "command": "echo '⚠️  Run /check-llm-models before starting any task'",
            "timeout": 5,
            "statusMessage": "Reminding to check LLM model deprecations..."
          }
        ]
      }
    ]
  }
}
```

This displays a reminder at every new session start. It fires once per session (not on resume/compact).

---

## MCP Server Setup

The **clockify** skill requires external MCP servers to be configured in your Claude Code settings.

### Clockify MCP Server

The Clockify MCP server provides time entry management tools.

1. Install the Clockify MCP server (add to your `.claude/settings.json` or global Claude Code MCP config):

```json
{
  "mcpServers": {
    "clockify-time-entries": {
      "command": "npx",
      "args": ["-y", "@anthropic/clockify-mcp-server"],
      "env": {
        "CLOCKIFY_API_KEY": "<your-clockify-api-key>"
      }
    }
  }
}
```

2. Get your Clockify API key from: **Clockify > Profile Settings > API** (https://app.clockify.me/user/preferences#advanced)

3. Verify by running `/clockify projects` in Claude Code — it should list your workspace projects.

### Google Calendar MCP Server

The clockify skill uses Google Calendar events to build time entries. You need a Google Calendar MCP server configured.

1. Add the Google Calendar MCP server to your config:

```json
{
  "mcpServers": {
    "google-calendar": {
      "command": "npx",
      "args": ["-y", "@anthropic/google-calendar-mcp-server"],
      "env": {
        "GOOGLE_CLIENT_ID": "<your-client-id>",
        "GOOGLE_CLIENT_SECRET": "<your-client-secret>",
        "GOOGLE_REFRESH_TOKEN": "<your-refresh-token>"
      }
    }
  }
}
```

2. Follow the Google Calendar MCP server docs to set up OAuth2 credentials and obtain a refresh token.

3. The skill uses `calendar_id="primary"` by default to fetch events.

> **Note:** The exact MCP server package names and configuration may vary. Check the latest Claude Code MCP documentation or the server author's instructions for the correct setup.

---

## Git Repositories Configuration

The clockify skill collects git commits to fill time entries. It needs to know which local repositories to scan and which Clockify project each maps to.

### How to configure

Edit the **Git Repositories** table inside `skills/clockify/SKILL.md`:

```markdown
| Repository Path | Clockify Project |
|---|---|
| `~/Playground/cephai-python` | CINC - CEPHAI |
| `~/Playground/cephai-dotnet` | CINC - CEPHAI |
| `~/Playground/my-other-repo` | My Project |
```

Each row maps a local git repository path to a Clockify project name. The skill uses these to:
- Run `git log` on each repo to find your commits for the target date range
- Automatically assign the correct Clockify project to commit-based entries

### Tips

- Use absolute paths or `~` for home directory
- The Clockify project name must match exactly (case-insensitive) with a project in your workspace
- Add all repos you actively work on to get accurate time tracking
- Repos not in the table will prompt you to assign a project manually

---

## Structure

Each skill is a directory containing a `SKILL.md` entry point with optional YAML frontmatter:

```
bonsai-labs-claude-skills/
├── README.md
├── skills/
│   ├── check-llm-models/
│   │   └── SKILL.md          # LLM model deprecation scanner
│   └── clockify/
│       └── SKILL.md          # Clockify time tracking
├── commands/                  # (future)
└── agents/                    # (future)
```

## Contributing

To add a new skill:
1. Create a directory in `skills/` named after the command (e.g., `skills/my-skill/`)
2. Add a `SKILL.md` file with YAML frontmatter (`name`, `description`, `allowed-tools`)
3. Update this README with the new entry in the Available Skills table
