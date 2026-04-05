# Anti-Sycophancy Protocol

**Module: `anti-sycophancy`** | Category: Guardrails | 3 files

The headline feature. Six rules that change how Claude Code reasons about information, preventing automatic agreement and enforcing evidence-based conclusions.

## Principle

Agreement without evidence is a failure, not a success. Disagreement grounded in facts is more valuable than automatic consensus.

## The 6 Rules

### AS-1: Confidence Tags

Every logged action must include a confidence qualifier:

```
- HH:MM [action] Description [confidence: high|medium|low, source: api|log|inferred|memory|prior-agent]
```

- `high` + `api/doc`: verified against primary source
- `medium` + `log/memory`: from prior session, not re-verified
- `low` + `inferred/prior-agent`: own conclusion or inherited without validation

If confidence is low, add `[!needs-verification]` for future sessions.

### AS-2: Challenge-Previous

When consuming output from a prior session or agent:
1. Read the output
2. Ask: "What evidence supports this? Has anything changed since it was written?"
3. Identify at least 1 questionable point (the exercise is mandatory)
4. If nothing questionable found, log: `[challenge-previous: reviewed, no divergences found]`

### AS-3: Unanimity Check

When multiple sources agree perfectly, flag it:
- `[unanimity-check: N sources agree]`
- Ask: "Could these sources share the same bias or upstream source?"
- If all derive from one upstream, the "agreement" isn't independent evidence

### AS-4: Conflict Reports

When current session disagrees with a prior one:
1. Do NOT silently overwrite
2. Create a ConflictReport (template included)
3. Link from the Daily Note
4. Resolve with evidence, not "most recent session wins"

### AS-5: Independent Analysis

For tasks involving prior agent output:
1. **Phase 1 (independent)**: form your own assessment from primary sources
2. **Phase 2 (comparison)**: then read the prior output
3. **Phase 3 (synthesis)**: document divergences or confirm agreement was independently verified

Prevents cascading conformity where each agent just reinforces the previous one.

### AS-6: Memory Decay

- Memories >7 days about transient states: verify before acting
- Memories >30 days: treat as `[confidence: low]` regardless of content
- On re-verification: update the memory or archive it

## Metrics

| Metric | What it measures | Red flag |
|--------|-----------------|----------|
| Challenge rate | % of times challenge-previous found something | 0% for 7 days |
| Conflict reports | Divergences documented per week | 0 in an active week |
| Confidence distribution | High/medium/low ratio | >90% high = probably inflated |
| Source diversity | Independent sources per conclusion | 1 source = not validated |

## Files

```
modules/anti-sycophancy/
├── README.md
├── rules/anti-sycophancy.md    # The 6 rules (installed to .claude/rules/)
└── templates/ConflictReport.md # Template for documenting disagreements
```
