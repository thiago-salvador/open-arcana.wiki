# Installation

## Requirements

- [Claude Code](https://docs.anthropic.com/en/docs/claude-code) (CLI or IDE extension)
- [Obsidian](https://obsidian.md/) vault (existing or new)
- bash 3.2+ (macOS default, Linux, or WSL on Windows)
- Optional: [Smart Connections](https://github.com/brianpetro/obsidian-smart-connections) plugin (for semantic search in the retrieval system)

## Install

```bash
git clone https://github.com/thiago-salvador/open-arcana.git
cd open-arcana
./setup.sh
```

The wizard walks you through 4 steps:

### Step 1: Your Profile
- **Name**: used in CLAUDE.md and rule attribution
- **Role**: helps the AI calibrate responses (e.g. "Senior Engineer", "CTO", "Writer")
- **Language**: primary language for commands and content (en, pt-BR, es, etc.)
- **Vault path**: must be an existing directory

Smart defaults: pulls name and email from `git config --global`.

### Step 2: Integrations (all optional)
- **Notion database ID**: for task management commands
- **Email**: for macOS notification hooks
- **Company name**: injected into CLAUDE.md context

### Step 3: Module Selection
Pick which modules to activate. All default to Yes. Organized by category:
- Guardrails (anti-sycophancy, token efficiency)
- Enforcement (frontmatter validation, daily note enforcement)
- Vault Management (folder structure, retrieval system)
- Automation (commands, connected sources, scheduled tasks, health checks)

### Step 4: Installation
Files are copied, templates processed, hooks wired into settings.local.json. Takes a few seconds.

## Presets

Skip the interactive wizard:

```bash
./setup.sh --preset minimal   # Core rules + memory only
./setup.sh --preset writer    # Core + vault + commands + retrieval
./setup.sh --preset full      # Everything activated
```

## Other Flags

| Flag | What it does |
|------|-------------|
| `--dry-run` | Preview what would be installed, no files created |
| `--yes` / `-y` | Accept all defaults (scripting/CI mode) |
| `--list` | Show available modules |
| `--help` / `-h` | Show help |

## What Gets Installed

```
your-vault/
├── .claude/
│   ├── rules/              # AI behavior rules (auto-loaded)
│   ├── hooks/              # Shell hooks for tool events
│   ├── commands/           # Slash commands
│   ├── settings.local.json # Hook wiring
│   └── arcana.config.yaml  # Module state
├── CLAUDE.md               # Master config (generated)
├── 00-Dashboard/           # Retrieval system dashboards
├── 80-Templates/           # Note templates
└── (vault structure folders if module active)
```

## Updating

Re-run `./setup.sh` to update. Existing `settings.local.json` is backed up automatically before overwriting.

## Uninstalling

```bash
./uninstall.sh /path/to/your/vault
```

Removes all Open Arcana files. Restores original `settings.local.json` from backup. Your notes, daily notes, and templates are left untouched.
