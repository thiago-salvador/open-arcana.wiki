# Vault Health

**Module: `vault-health`** | Category: Automation | 2 files

500+ automated checks for vault consistency. Run as a shell script, outputs a weighted health score.

## What It Checks

### Test 1: Frontmatter Completeness
- Every `.md` file in content folders has YAML frontmatter
- Required fields present: title, summary, type, domain, status, created
- Field values are valid (type matches allowed list, dates are well-formed)

### Test 2: Index Sync
- Every content folder has an `index.md`
- Index files reference the notes in their folder
- No orphan notes missing from indexes

### Test 3: Broken Links
- Wikilinks `[[target]]` point to existing files
- No dangling references to deleted or renamed notes

### Test 4: Template Compliance
- Notes follow the expected structure for their type
- Frontmatter type matches the folder they're in

### Test 5: Domain Validation
- Domain tags in frontmatter match configured domains
- No typos or inconsistent domain names across the vault

## Running

```bash
bash .vault-test.sh
```

Or run individual test groups:
```bash
bash .vault-test.sh test1    # Frontmatter only
bash .vault-test.sh test2    # Index sync only
bash .vault-test.sh all      # Everything
```

## Output

```
Test 1: Frontmatter Completeness ... 98/100
Test 2: Index Sync ................. 95/100
Test 3: Broken Links ............... 100/100
Test 4: Template Compliance ........ 92/100
Test 5: Domain Validation .......... 100/100

Vault Score: 97.00
```

## Customization

The test script has arrays at the top for configuring:
- Which folders to check
- Which fields are required
- Which domain values are valid
- Which note types exist

Look for `# CUSTOMIZE` comments in the script.

## Files

```
modules/vault-health/
├── README.md
└── vault-test.sh    # Installed to .vault-test.sh in vault root
```
