---
name: clockify
description: >
  Track development time via Clockify. Collects calendar events and git commits, assigns projects,
  distributes hours, rounds durations, and batch-uploads to Clockify.
  Use when the user asks to "track time", "log hours", "fill clockify",
  "show today's time", "clockify today", "clockify week", or anything about time entries.
---

# Clockify Time Tracking

Track development time directly from Claude Code using Clockify MCP tools, Google Calendar events, and git commit history.

## Quick Actions

Determine which action the user wants from their message. If unclear, show this help:

```
/clockify             — Full workflow: collect events + commits, assign, distribute, upload
/clockify today       — Show today's entries
/clockify week        — Show this week's entries
/clockify edit        — Edit an entry
/clockify delete      — Delete an entry
/clockify projects    — List available projects
```

---

## Full Workflow (default action)

When the user says "fill clockify", "track time", "log hours" or just `/clockify`, run this complete workflow.

### Step 1 — Determine Date Range

Ask: **"Which date(s) should I fill?"**
Accept: a single date (`today`, `yesterday`, `Monday`, `Feb 20`), or a range (`Mon-Fri`, `this week`, `Feb 17-21`).
Convert to start/end dates. Default to **today** if ambiguous.

### Step 2 — Fetch Clockify Context

On first use in a session, fetch and cache:
1. Workspaces — `clockify-time-entries:get-workspaces` (auto-select if only one)
2. Current user — `clockify-time-entries:get-current-user`
3. Projects — `clockify-time-entries:get-projects`
4. Tags — `clockify-time-entries:get-tags`

Also check for existing entries in the target date range using `clockify-time-entries:list-time-entries`.
If entries already exist, warn the user and ask whether to skip those dates or overwrite.

### Step 3 — Collect Calendar Events

Use the Google Calendar MCP tool to fetch events for the target date range:
```
list_gcal_events(calendar_id="primary", time_min=<start>, time_max=<end>)
```

For each event, extract: **title, start time, end time, duration**.
Discard all-day events and events with no duration.

### Step 4 — Collect Git Commits

Discover git repositories dynamically. Check the configured repository paths (see **Git Repositories** section below).

For each repo found, run:
```bash
git -C <repo_path> log --after="<start_date>" --before="<end_date>" --author="<user_name_or_email>" --oneline --format="%h %s"
```

Group commits by repository name and date.

### Step 5 — Assign Projects

For each calendar event and commit group, assign a Clockify project using these rules:

**Calendar event matching (by title prefix):**
- `[PROJECT]`, `PROJECT:`, `PROJECT -` prefix in event title maps to that project
- Fuzzy-match against the fetched Clockify project list (case-insensitive)
- Examples: `[CINC] Sprint Planning` → CINC, `CEPHAI: API Review` → CINC - CEPHAI

**Git commit matching (by repository name):**
- Map each repository name to a Clockify project using the mapping in the **Git Repositories** section below
- If no mapping exists, ask the user

**Fallback:** If a project cannot be inferred, ask the user to assign it.


### Step 6 — Distribute Hours

For each day in the range:
1. Start with calendar events (they have fixed start/end times)
2. Fill remaining hours with git commit work, distributed proportionally across repos that had commits that day
3. If no commits exist for remaining time, assign it to the primary project or ask the user

**Entry descriptions:**
- Calendar events: use the event title (stripped of project prefix)
- Git commits: summarize as `"Development: <commit summaries>"` (combine multiple commits into one entry per project per day)

### Step 7 — Round Durations

All Clockify entries must follow these rules:
- **Minimum duration:** 30 minutes (0.5h)
- **Duration granularity:** multiples of 30 minutes (0.5h, 1h, 1.5h, 2h, ...)
- **Start/end times:** always on `:00` or `:30` boundaries

Rounding rules:
- Events < 15 minutes → merge into adjacent entries or discard
- Events 15-44 minutes → round to 30 minutes
- Events 45-74 minutes → round to 1 hour
- Continue pattern: always round to nearest 0.5h

After rounding, adjust entries so the day total matches the target hours. Redistribute rounding differences across the largest entries.

### Step 8 — Stack Times

Arrange all entries for each day sequentially with no gaps or overlaps:
- Start from the earliest calendar event time, or **09:00** if no events have times
- Stack entries back-to-back
- Preserve the original order: calendar events first (in chronological order), then git/development work

Example for an 8h day starting at 09:00:
```
09:00 - 10:30  (1.5h)  CINC         Sprint Planning
10:30 - 12:00  (1.5h)  CINC - CEPHAI  Code Review
12:00 - 13:00  (1.0h)  Bonsai Admin   Team Standup
13:00 - 17:00  (4.0h)  CINC - CEPHAI  Development: auth refactor, API fixes
```

### Step 9 — Confirm with User

Present the full plan as a table, grouped by day:

```
Monday Feb 24 (8h target):
| #  | Time          | Duration | Project        | Description              | Billable |
|----|---------------|----------|----------------|--------------------------|----------|
| 1  | 09:00 - 10:30 | 1.5h     | CINC           | Sprint Planning          | Yes      |
| 2  | 10:30 - 12:00 | 1.5h     | CINC - CEPHAI  | Code Review              | Yes      |
| 3  | 12:00 - 13:00 | 1.0h     | Bonsai Admin   | Team Standup             | Yes      |
| 4  | 13:00 - 17:00 | 4.0h     | CINC - CEPHAI  | Development: auth, fixes | Yes      |
Day total: 8.0h

Tuesday Feb 25 (8h target):
...

Week total: 40.0h
```

Ask the user to confirm, or let them adjust individual entries (change project, description, duration, etc.) before uploading.

### Step 10 — Upload to Clockify

After confirmation, create all entries using `clockify-time-entries:create-time-entry`:

```
For each entry:
  clockify-time-entries:create-time-entry(
    workspaceId=<workspace_id>,
    projectId=<project_id>,
    description=<description>,
    start=<ISO 8601 start>,
    end=<ISO 8601 end>,
    billable=true
  )
```

Report progress and final summary:
```
Uploaded 12 entries for Mon-Fri.
Total: 40.0h across 3 projects.
```

---

## Git Repositories

<!-- CONFIGURE: Map your repository paths and their Clockify project names below. -->
<!-- Each entry: path to the git repo, and which Clockify project it maps to. -->
<!-- The skill uses these paths to discover commits and assign projects automatically. -->

| Repository Path | Clockify Project |
|---|---|
| `~/Playground/cephai-python` | CINC - CEPHAI |
| `~/Playground/cephai-dotnet` | CINC - CEPHAI |
<!-- Add more repositories here as needed -->
<!-- Example: | `~/Playground/my-project` | My Project Name | -->

To add a new repository, append a row to the table above with the local path and corresponding Clockify project name.

---

## Other Actions

### today — Show today's entries

1. List entries with `clockify-time-entries:list-time-entries` using today's date range
2. Resolve project names from the cached project list
3. Display:

```
Today's entries:
| Time            | Duration | Project      | Description         |
|-----------------|----------|--------------|---------------------|
| 09:00 - 11:30   | 2h 30m   | CINC         | API refactoring     |
| 13:00 - 14:00   | 1h       | Bonsai Admin | Team standup        |
Total: 3h 30m
```

### week — Show this week's entries

Same as "today" but from Monday 00:00 to now. Group by day with subtotals:

```
This week:

Mon Feb 24:
| 09:00 - 17:00 | 8h | CINC | Sprint work |
Subtotal: 8h

Tue Feb 25:
| 09:00 - 12:00 | 3h | CINC - CEPHAI | Bug fixes |
Subtotal: 3h

Week total: 11h
```

### edit — Edit an entry

1. Show today's entries (numbered)
2. Ask which entry to edit and what to change
3. Confirm changes
4. Use `clockify-time-entries:edit-time-entry`

### delete — Delete an entry

1. Show today's entries (numbered)
2. Ask which entry to delete
3. **Confirm before deleting**
4. Use `clockify-time-entries:delete-time-entry`

### projects — List available projects

Fetch and display projects grouped by client:

```
Available projects:
  CINC:
    - CINC
    - CINC - CEPHAI
  Bonsai Labs:
    - Bonsai Admin
  ...
```

---

## General Rules

- All timestamps in **ISO 8601** format for the API (e.g., `2026-02-24T09:00:00+02:00`)
- Timezone: **Europe/Bucharest** (EET, UTC+2 winter / EEST, UTC+3 summer)
- Default `billable` to **true** unless told otherwise
- Always **confirm before creating, editing, or deleting**
- Be concise — use tables and compact output
- When interpreting relative dates ("yesterday", "last Monday"), use the user's local timezone

## Edge Cases

- **No calendar events for a day:** Fill entirely from git commits; if no commits either, ask user what to log
- **Overlapping calendar events:** Prefer the longer event; merge short ones
- **Events spanning midnight:** Split into two entries, one per day
- **Empty commit messages:** Use repository name as fallback description
- **User declines an entry:** Remove it and redistribute its hours if needed to meet the daily target
