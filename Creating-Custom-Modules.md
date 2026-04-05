# Creating Custom Modules

Build your own modules and optionally contribute them back to Open Arcana.

## Module Structure

A module is a directory under `modules/` with a specific layout:

```
modules/your-module/
├── README.md           # Required: what it does, how to use it
├── rules/              # Optional: .md files -> .claude/rules/
├── hooks/              # Optional: .sh files -> .claude/hooks/
├── commands/           # Optional: .md files -> .claude/commands/
├── templates/          # Optional: .md files -> 80-Templates/
├── dashboard/          # Optional: .md files -> 00-Dashboard/
├── examples/           # Optional: example configs
└── scaffold.sh         # Optional: script run during install
```

The setup wizard automatically handles each directory type. Just put files in the right place.

## Writing Rules

Rule files are Markdown loaded into Claude Code's context every session. They shape behavior without any wiring.

**Good rules are:**
- **Specific**: concrete examples, not abstract principles
- **Testable**: you can tell whether the AI followed the rule
- **Scoped**: target a specific domain or behavior

**Example:**
```markdown
# Code Review Rules

1. Check for SQL injection in any user input handling
2. Flag functions longer than 50 lines
3. Require error handling on all async operations
```

## Writing Hooks

Hooks are bash scripts triggered by Claude Code events.

**Available events:**

| Event | Trigger | Input |
|-------|---------|-------|
| SessionStart | `startup\|resume` | None |
| PreToolUse | `Edit\|Write` (or any tool) | JSON via stdin with tool_input |
| PostToolUse | `Edit\|Write` (or any tool) | JSON via stdin with tool_input + tool_result |
| PreCompact | (always) | None |

**Hook return format:**
```json
{"decision": "allow"}
{"decision": "block", "reason": "Frontmatter missing"}
{"hookSpecificOutput": {"additionalContext": "Remember to update the index"}}
```

**Tips:**
- Use `{{VAULT_PATH}}` for paths (replaced at install time)
- Make hooks fast (they run on every tool use)
- Use `exit 0` for quick pass-through when the hook doesn't apply
- Parse stdin JSON with `python3 -c "import sys,json; ..."` for compatibility

## Writing Commands

Commands are Markdown prompt templates. The filename becomes the slash command.

**Example:** `commands/review.md` becomes `/review`

```markdown
---
name: review
description: "Quick code review of recent changes"
allowed-tools: "Read,Grep,Bash"
---

# /review

Review the most recent git changes:

1. Run `git diff HEAD~1 --stat` to see changed files
2. For each changed file, read the diff and check for:
   - Security issues
   - Missing error handling
   - Broken patterns
3. Report findings as a bulleted list
```

Use `{{VAULT_PATH}}` and other template variables in commands.

## Registering a Module

To make your module available in the setup wizard, add it to `setup.sh`:

1. Add to `MODULE_KEYS` array
2. Add display name to `MODULE_NAMES`
3. Add descriptions to `MODULE_DESCS` and `MODULE_DESCS2`
4. Add to the appropriate category in `CAT_INDICES_*`
5. Add default state to `MODULE_ACTIVE`

## Contributing

1. Create your module under `modules/`
2. Add a clear README.md
3. Register it in setup.sh
4. Test with `./setup.sh --dry-run`
5. Open a PR

Module ideas welcome: git workflow hooks, citation management, spaced repetition, Cursor/Windsurf adapters, Windows native support, non-English rule sets.
