# Enforcement Hooks

**Module: `enforcement-hooks`** | Category: Enforcement | 5 files

Four hooks that run automatically on Edit/Write operations. They enforce vault standards without requiring the user or AI to remember rules manually.

## Hooks

### enforce-daily-note.sh
**Event:** PreToolUse (all tools)

Blocks any tool use if today's Daily Note doesn't exist. Forces the AI to create the daily note as its first action, ensuring all work gets logged.

**Exception:** allows Write and Bash targeting the Daily Note itself (prevents deadlock).

### validate-frontmatter.sh
**Event:** PreToolUse (Edit, Write)

Checks that markdown files in the vault have valid YAML frontmatter before they're modified. Prevents creating notes without the required metadata structure.

### validate-write.sh
**Event:** PostToolUse (Edit, Write)

Validates note content after writes:
- Checks for required frontmatter fields (title, summary, type, domain, status, created)
- Validates domain values against configured domains
- Skips root-level files (CLAUDE.md, README), templates, and .claude/ files

Non-blocking: injects warnings via `additionalContext` rather than blocking the write.

### stop-check-dn.sh
**Event:** Stop

Checks if today's Daily Note has timestamped log entries (HH:MM pattern). If not, warns the agent but never blocks. A gentle reminder that actions should be logged.

## Configuration

The hooks are wired into `settings.local.json` by the setup wizard:

```json
{
  "hooks": {
    "PreToolUse": [
      {
        "matcher": "Edit|Write",
        "hooks": [
          { "type": "command", "command": "bash {{VAULT_PATH}}/.claude/hooks/enforce-daily-note.sh" },
          { "type": "command", "command": "bash {{VAULT_PATH}}/.claude/hooks/validate-frontmatter.sh" }
        ]
      }
    ],
    "PostToolUse": [
      {
        "matcher": "Edit|Write",
        "hooks": [
          { "type": "command", "command": "bash {{VAULT_PATH}}/.claude/hooks/validate-write.sh" }
        ]
      }
    ]
  }
}
```

## Files

```
modules/enforcement-hooks/
├── README.md
└── hooks/
    ├── enforce-daily-note.sh
    ├── validate-frontmatter.sh
    ├── validate-write.sh
    └── stop-check-dn.sh
```
