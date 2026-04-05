# Token Efficiency

**Module: `token-efficiency`** | Category: Guardrails | 2 files

14 rules for managing context window usage and API costs. These become increasingly important in long sessions and with expensive models.

## The 14 Rules

### Context Management
| Rule | What it does |
|------|-------------|
| TE-1: MicroCompact scope | MicroCompact only compresses Bash/FileRead/Grep results. MCP results accumulate. Summarize after 5+ MCP calls. |
| TE-2: Post-compact restore | System restores 5 most recent files after compaction. Read important files LAST to ensure survival. |
| TE-8: Context window math | 200K default, 1M with suffix. AutoCompact at ~80%. Plan heaviest reads early. |

### Cost Awareness
| Rule | What it does |
|------|-------------|
| TE-3: Prompt cache | System prompt is cached between turns. Editing CLAUDE.md or rules mid-session breaks cache and forces full re-tokenization. |
| TE-6: WebSearch cost | Each WebSearch costs $0.01 flat. Batch queries in tasks doing 10+ searches. |
| TE-7: Fast Mode cost | Fast mode costs 6x normal ($30/$150 vs $5/$25 per MTok). Same model, just priority. |

### Output Discipline
| Rule | What it does |
|------|-------------|
| TE-9: Output discipline | Lead with action or answer. No preamble, no narration, no post-summary. |
| TE-12: Graduated response | Match length to complexity. Trivial: 1 line. Simple: 2-3 lines. Medium: bullet list. Complex: sections. |

### Read Efficiency
| Rule | What it does |
|------|-------------|
| TE-4: Boot payload | Session hooks inject pointers, not content. Duplicating already-loaded data wastes tokens. |
| TE-5: Scratchpad | Parallel agents write to files instead of passing large results through context messages. |
| TE-10: Targeted reads | Define what you need before reading. Use offset+limit. Never read a full file "to understand context." |
| TE-14: No speculative exploration | Every tool call has a token cost. Before calling: "Do I need this to proceed?" |

### Batching
| Rule | What it does |
|------|-------------|
| TE-11: Tool call consolidation | Batch independent calls in one turn. 3 sequential greps = 3x context re-read. 3 parallel = 1x. |
| TE-13: Agent prompt efficiency | Give agents complete tasks in initial prompt. Each follow-up costs a full context re-read. |

## Files

```
modules/token-efficiency/
├── README.md
└── rules/token-efficiency.md   # The 14 rules (installed to .claude/rules/)
```
