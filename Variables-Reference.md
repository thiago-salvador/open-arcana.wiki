# Variables Reference

Complete reference for all template variables used in Open Arcana.

## Variable Table

| Variable | Type | Default | Where Used |
|----------|------|---------|-----------|
| `{{USER_NAME}}` | String | git config user.name | CLAUDE.md, memory template |
| `{{USER_ROLE}}` | String | (required) | CLAUDE.md |
| `{{USER_LANG}}` | String | `en` | CLAUDE.md, some commands |
| `{{VAULT_PATH}}` | Absolute path | `~/Documents/Obsidian/Personal` | Hooks, settings, commands |
| `{{MEMORY_DIR}}` | Absolute path | (derived) | Security hooks, some commands |
| `{{NOTION_DB_ID}}` | String (UUID) | (empty) | Commands that create Notion tasks |
| `{{USER_EMAIL}}` | Email | git config user.email | Alert hook (macOS notifications) |
| `{{PRIMARY_DOMAIN}}` | String | `work` | CLAUDE.md vault structure, rules |
| `{{COMPANY}}` | String | (empty) | CLAUDE.md |
| `{{DOMAINS}}` | Comma-sep | `work,personal` | Rules, commands, frontmatter validation |

## How Variables Work

Files with `.template` extension are processed by `setup.sh` during installation. The script reads your answers and replaces every `{{VARIABLE}}` occurrence with the real value using sed.

After installation, the `.template` files live in the Open Arcana repo (unchanged). The processed copies live in your vault's `.claude/` directory.

## Variable Details

### VAULT_PATH
The most used variable. Appears in every hook (to locate vault files) and in settings.local.json (to wire hook paths). Must be an absolute path.

### MEMORY_DIR
Auto-derived from VAULT_PATH. Claude Code stores per-project memory at:
```
~/.claude/projects/-<vault-path-with-dashes>/memory/
```
Example: vault at `/Users/jane/Vault` becomes memory at `~/.claude/projects/-Users-jane-Vault/memory/`.

### DOMAINS
Comma-separated list of domain names. Used in:
- CLAUDE.md frontmatter schema (valid domain values)
- validate-write.sh (checks domain field against this list)
- Commands that route notes to domain folders

### NOTION_DB_ID
Optional. Only used by commands that create or query Notion tasks (/start, /end, /weekly, /dump, /post-meeting, /audit-gaps). If empty, those commands skip Notion integration.

### USER_EMAIL
Optional. Only used by the alert hook to send macOS notifications via iMessage. If empty, alerts are still written to the dashboard but no push notification is sent.
