# FAQ

## General

### Does Open Arcana modify my existing vault notes?
No. It only creates files in `.claude/`, `CLAUDE.md` at vault root, and optionally `00-Dashboard/`, `80-Templates/`, and folder structure. Your existing notes are never touched.

### Can I use it with an existing vault that already has notes?
Yes. The setup wizard installs alongside whatever you already have. If you activate the vault-structure module and folders already exist, the scaffold script skips them.

### Does it work without Obsidian?
The core module (rules, hooks, memory) works with any Claude Code project. But the vault-specific modules (structure, retrieval, templates, commands) assume an Obsidian-style markdown vault with wikilinks.

### What Claude Code version do I need?
Any current version. Open Arcana uses standard Claude Code features: rules, hooks, commands, and memory. No experimental features required.

## Installation

### I got an error about `declare -A`
You're running bash 3.x (likely macOS default). Open Arcana v1.0.0 is compatible with bash 3.2+. If you see this error, you may be running an older version. Pull the latest.

### Can I run setup.sh again after installation?
Yes. It backs up your existing `settings.local.json` before overwriting. Your notes and vault content are unaffected.

### How do I add a module after initial setup?
Re-run `./setup.sh` and select the additional module. Or manually copy files from the module directory to the appropriate `.claude/` subfolder.

### How do I remove a module?
Run `./uninstall.sh /path/to/vault` for a full removal, or manually delete the specific rule/hook/command files.

## Modules

### Do I need all modules?
No. Each module is independent. Start with core + anti-sycophancy (the highest-impact, lowest-setup combination) and add more as needed.

### Can I modify the rules after installation?
Yes. Edit files directly in `.claude/rules/`. Changes take effect on the next Claude Code session. To persist across re-installs, modify the source files in the Open Arcana repo.

### The anti-sycophancy rules seem strict. Can I soften them?
Edit `.claude/rules/anti-sycophancy.md` after installation. You can remove individual rules (e.g., drop AS-3 if unanimity checks don't apply to your workflow) or change thresholds (e.g., memory decay from 7 days to 14).

### What if I don't use Notion?
Leave `{{NOTION_DB_ID}}` empty during setup. Commands that reference Notion will skip those sections gracefully.

### What MCPs does the retrieval system need?
Layer 3 (semantic search) uses the Smart Connections MCP. If you don't have it, layers 1-2 and 4 still work. The system degrades gracefully.

## Troubleshooting

### Hooks aren't firing
Check `.claude/settings.local.json`. The hooks section must reference the correct paths to your `.claude/hooks/*.sh` files. Run `cat .claude/settings.local.json` to verify.

### Commands aren't showing up
Commands must be in `.claude/commands/`. Check that the files are there and have the correct frontmatter (name, description fields).

### The daily note enforcement blocks everything
The `enforce-daily-note.sh` hook blocks tool use until today's Daily Note exists. Create it with `/start` or manually create `Daily-Notes/YYYY-MM-DD.md`.

### Template variables weren't replaced
Check if the file was a `.template` file that got processed. If `{{VAULT_PATH}}` still appears in installed files, the sed replacement may have failed. Check `arcana.config.yaml` for the values used during setup and re-run.

## Contributing

### How do I contribute a new module?
See [[Creating Custom Modules]]. Create the module, register it in setup.sh, test with `--dry-run`, and open a PR.

### Can I adapt this for Cursor/Windsurf/other AI tools?
The rules (markdown files) work with any tool that loads project-level instructions. The hooks are Claude Code-specific. Adapters for other tools would be a great contribution.
