# Slash Commands

**Module: `commands`** | Category: Automation | 19 files

18 slash commands that automate daily workflows. Installed to `.claude/commands/` and available as `/command-name` during Claude Code sessions.

## Command Reference

### Daily Workflow

| Command | What it does |
|---------|-------------|
| `/start` | Morning briefing: creates daily note, checks calendar, loads pending tasks, scans recent changes. The "turn on your vault" command. |
| `/end` | End-of-day: summarizes work done, captures decisions, logs state, sets up tomorrow's priorities. |
| `/recap` | Quick read-only summary of today so far. Activities, meetings, tasks completed. Safe to run any time. |
| `/weekly` | 7-day review: aggregates daily notes, pending tasks, completed work. Calculates anti-sycophancy metrics. |

### Knowledge Capture

| Command | What it does |
|---------|-------------|
| `/dump` | Brain dump with auto-routing. Accepts free-form text, classifies it (decision, bug, concept, meeting, person, content, action item, project), and creates the appropriate note type. |
| `/capture` | Guided session capture. Asks what type of knowledge to save and which project it relates to. Creates a structured note. |
| `/process` | Processes raw material into atomic notes. Checks 99-Inbox/ first, then processes whatever you give it. Routes to correct folders. |

### Vault Maintenance

| Command | What it does |
|---------|-------------|
| `/health` | Vault health audit. Checks frontmatter, orphans, broken links, index sync, and more. |
| `/scan` | Scans for files modified outside the vault (in project directories, etc.). |
| `/sync-all` | Full sync orchestrator: runs scan + health + connections. |
| `/connections` | Discovers cross-domain links using semantic search. Suggests wikilinks between related notes in different domains. |
| `/link-check` | Inserts missing wikilinks in recent notes. Scans for mentions of known concepts/people without `[[links]]`. |
| `/contrarian` | Anti-sycophancy weekly analysis. Checks for excessive agreement, unverified facts, stale memories, absence of divergences. |
| `/audit-gaps` | Detects missing entries: people mentioned but not cataloged, projects without notes, tasks without follow-up. |

### Meeting & People

| Command | What it does |
|---------|-------------|
| `/post-meeting` | Processes meeting transcripts (from Read.AI or similar). Extracts decisions, action items. Creates vault notes and optionally Notion tasks. |
| `/pessoa` | Full briefing on a person. Pulls context from vault, meetings, messages, calendar. Use before meetings with someone. |

### Dev Pipeline

| Command | What it does |
|---------|-------------|
| `/doc-release` | Updates project documentation after code changes. Syncs vault with latest project state. |
| `/ship` | Full release pipeline: tests, review, commit, PR, deploy. Includes PII checks and vault sync. |

## Using Commands

In any Claude Code session within your vault:

```
> /start
> /dump I just realized we should restructure the API layer...
> /pessoa Jane Smith
> /health
```

Commands that need arguments accept them after the command name.

## Files

```
modules/commands/
├── README.md
└── commands/
    ├── start.md
    ├── end.md
    ├── weekly.md
    ├── recap.md
    ├── health.md
    ├── dump.md
    ├── capture.md
    ├── process.md
    ├── scan.md
    ├── sync-all.md
    ├── connections.md
    ├── link-check.md
    ├── contrarian.md
    ├── audit-gaps.md
    ├── post-meeting.md
    ├── pessoa.md
    ├── doc-release.md
    └── ship.md
```
