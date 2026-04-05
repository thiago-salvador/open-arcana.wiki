# Security Hooks

**Module: `security-hooks`** | Category: Enforcement | 5 files

Four hooks focused on memory safety and data integrity. They protect against prompt injection in memory files, guard against fabricated data about people, and ensure cross-reference consistency.

## Hooks

### memory-injection-scan.sh
**Event:** PreToolUse (Edit, Write)

Scans memory files for prompt injection patterns before they're written. Checks for 16+ threat patterns including:
- System prompt overrides ("ignore previous instructions")
- Role manipulation ("you are now...")
- Hidden instructions in Unicode or base64
- Boundary markers that could confuse context

Only triggers for files in the memory directory. All other writes pass through instantly.

### cascade-check.sh
**Event:** PostToolUse (Edit, Write)

After editing high-risk files (people notes, project docs, rules), reminds the agent to check for cascading updates needed:
1. Grep the vault for the old value
2. Check concept-index, aliases, domain rules, memory files
3. Update ALL locations

Fact changes in one file without updating references cause inconsistencies that compound over time.

### guard-pessoas.sh
**Event:** PreToolUse (Edit, Write)

Guards against fabricating data about people when writing to the People directory (70-People/). Injects a warning reminding the agent:
- Never infer roles, locations, or relationships
- If data is unknown, leave blank or mark "not confirmed"
- Past sessions have fabricated people data; this hook prevents recurrence

### memory-nudge.sh
**Event:** PreCompact

Fires before context compaction. Reminds the agent to persist important learnings to memory files before context is compressed and older information may be lost.

## Files

```
modules/security-hooks/
├── README.md
└── hooks/
    ├── memory-injection-scan.sh
    ├── cascade-check.sh
    ├── guard-pessoas.sh
    └── memory-nudge.sh
```
