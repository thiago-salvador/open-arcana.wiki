# Modules Overview

Open Arcana is modular. Core is always installed; everything else is optional.

## At a glance

| Module | Category | Files | What it adds |
|--------|----------|-------|-------------|
| Core | (always) | 6 | CLAUDE.md, core rules, session hook, memory system |
| [[Anti-Sycophancy Protocol]] | Guardrails | 3 | 6 reasoning rules + ConflictReport template |
| [[Token Efficiency]] | Guardrails | 2 | 14 context/cost management rules |
| [[Enforcement Hooks]] | Enforcement | 5 | 4 hooks for frontmatter, daily notes, write validation |
| [[Security Hooks]] | Enforcement | 5 | 4 hooks for injection defense, data integrity |
| [[Vault Structure]] | Vault Mgmt | 22 | Folder scaffold + 18 templates + domain rules |
| [[Retrieval System]] | Vault Mgmt | 6 | 4-layer Engram lookup + dashboard templates |
| [[Slash Commands]] | Automation | 19 | 18 daily workflow commands |
| [[Connected Sources]] | Automation | 2 | MCP orchestration templates |
| [[Scheduled Tasks]] | Automation | 4 | 3 recurring agent task templates |
| [[Vault Health]] | Automation | 2 | 500+ automated consistency checks |

## Recommended combinations

### Minimal (core only)
For adding AI guardrails to any Claude Code project. No vault-specific features.
```bash
./setup.sh --preset minimal
```

### Writer
For knowledge workers using Obsidian as their thinking tool.
```bash
./setup.sh --preset writer
```
Includes: anti-sycophancy, token-efficiency, vault-structure, retrieval-system, commands, vault-health.

### Full
Everything. For power users who want the complete AI-operated vault.
```bash
./setup.sh --preset full
```
