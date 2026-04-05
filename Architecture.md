# Architecture

## Three control mechanisms

Open Arcana configures Claude Code through three mechanisms:

### 1. Rules (`.claude/rules/*.md`)
Loaded into context on every session automatically. They shape how the AI thinks, reasons, and validates its work. No wiring needed.

### 2. Hooks (`.claude/hooks/*.sh`)
Shell scripts triggered by Claude Code events:

| Event | When | Example hooks |
|-------|------|--------------|
| SessionStart | New session begins | session-scan.sh, read-alerts.sh |
| PreToolUse | Before Edit/Write runs | validate-frontmatter.sh, enforce-daily-note.sh |
| PostToolUse | After Edit/Write completes | validate-write.sh, cascade-check.sh |
| PreCompact | Before context compaction | memory-nudge.sh |

Hooks receive context via environment variables and stdin (JSON with tool details). They return JSON to approve, block, or inject context.

### 3. Commands (`.claude/commands/*.md`)
Markdown prompt templates. The filename becomes the slash command: `commands/health.md` becomes `/health`. Users invoke them during sessions.

## Data flow

```
Session Start
    │
    ├── session-scan.sh fires: scans recent files, loads retrieval context
    ├── read-alerts.sh fires: surfaces pending alerts
    └── Rules auto-loaded into context (core-rules, anti-sycophancy, etc.)
    │
    ▼
User works (reads, writes, edits notes)
    │
    ├── PreToolUse hooks: validate inputs, inject domain context, check frontmatter
    ├── The tool runs (Edit, Write, etc.)
    └── PostToolUse hooks: validate outputs, remind about cascade updates
    │
    ▼
Before compaction
    │
    └── memory-nudge.sh: reminds agent to save learnings before context is compressed
```

## Module dependencies

No module has hard dependencies on another. But some work better together:

```
Core (always installed)
  │
  ├── anti-sycophancy     (standalone)
  ├── token-efficiency     (standalone)
  ├── enforcement-hooks    (uses core hook infrastructure)
  ├── security-hooks       (uses core hook infrastructure)
  │
  ├── vault-structure      (standalone, creates folders + templates)
  │     └── retrieval-system  (works best with vault-structure's dashboard folder)
  │           └── commands    (some commands use retrieval system lookups)
  │
  ├── connected-sources    (standalone config templates)
  ├── scheduled-tasks      (standalone patterns)
  └── vault-health         (works best with vault-structure)
```

## File ownership

Open Arcana only writes to:
- `.claude/` (rules, hooks, commands, settings, config)
- `CLAUDE.md` (vault root)
- `00-Dashboard/` (retrieval system, if module active)
- `80-Templates/` (note templates, if module active)
- Vault structure folders (if module active)

Your existing notes, daily notes, and MOCs are never touched.
