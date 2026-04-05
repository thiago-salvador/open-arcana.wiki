# Retrieval System

**Module: `retrieval-system`** | Category: Vault Management | 6 files

A 4-layer hierarchical lookup system inspired by DeepSeek's "Conditional Memory via Scalable Lookup" paper (Engram). Designed to find information in the vault without reading everything into context.

## The Problem

LLMs have finite context windows. Dumping the entire vault into context wastes tokens and degrades performance. The retrieval system solves this with escalating search layers, stopping as soon as the answer is found.

## 4 Layers

### Layer 1: Deterministic Lookup (O(1))
**When:** Task mentions a specific concept.

Uses two dashboard files:
- **concept-index.md**: Hash table mapping concepts to note paths. Direct lookup, no scanning.
- **aliases.md**: Term normalization. Maps synonyms to canonical forms before searching (e.g., "ML" -> "machine learning").

### Layer 2: Filtered Search
**When:** Layer 1 didn't resolve.

1. Define the context vector (domain, project, phase) before searching
2. Use `<folder>/index.md` for structural navigation
3. Run `grep` filtered by domain/type, max 5 results

### Layer 3: Semantic Search
**When:** Layer 2 returned empty AND the concept isn't in the index.

Uses Smart Connections MCP for embedding-based search, max 3 results. Only fires as a last resort because semantic search is more expensive and less precise.

### Layer 4: Fallback
**When:** All layers returned empty.

List recent files in the active domain (`ls -t <folder>/`) or ask the user for clarification.

## Budget

**Max 20% of context window for retrieval, 80% for reasoning.**

This means: max 3 full file reads per query. If you need more, read summaries from frontmatter first and ask for confirmation.

## Context-Aware Gating

Before any Layer 3-4 search, the agent must define the active domain (work, research, content, personal, etc.) to filter irrelevant results.

## Dashboard Templates

The module installs three templates in `00-Dashboard/`:

### concept-index.md
```markdown
## Concept Index

| Concept | Notes |
|---------|-------|
| machine learning | [[60-Research/ML Overview]], [[85-Rules/ML Pipeline]] |
| quarterly review | [[00-Dashboard/Weekly Review]], [[10-Work/Q1 Review]] |
```

Populate by running `/health` or manually as you build your vault.

### aliases.md
```markdown
## Aliases

- canonical: machine learning | aliases: ML, deep learning, neural networks
- canonical: quarterly review | aliases: QBR, quarter review, q-review
```

### hot-cache.md
```markdown
## Hot Cache (Tier 1+2)

Notes currently active or referenced in the last 7 days:
- [[note-1]]
- [[note-2]]
```

Updated by the session-scan hook on each session start.

## Prefetch Context Hook

`prefetch-context.sh` fires on PreToolUse for Edit/Write. When the agent touches a file in a specific domain folder, it injects relevant context (related notes, key people, project status) without the agent needing to search.

## Files

```
modules/retrieval-system/
├── README.md
├── rules/boot-protocol.md
├── hooks/prefetch-context.sh
└── dashboard/
    ├── concept-index.md.template
    ├── aliases.md.template
    └── hot-cache.md.template
```
