# Vault Structure

**Module: `vault-structure`** | Category: Vault Management | 22 files

An opinionated folder structure with 18 note templates and domain-specific rules. Creates a complete vault skeleton with one command.

## Folder Structure

The scaffold creates 13 directories:

```
00-Dashboard/     Entry point, dashboards, weekly reviews
10-Work/          Primary work domain (customize the name)
30-Content/       Content production
40-Partnerships/  Partnership CRM (1 note per partner)
50-Events/        Speaking, events, conferences
60-Research/      Trends, references, industry analysis
70-People/        Contact network (1 note per person)
80-Templates/     Templates for each note type
85-Rules/         Code rules, workflows, dev patterns
90-Archive/       Completed/archived items
99-Inbox/         Staging area for raw material
Daily-Notes/      Daily journal (YYYY-MM-DD.md)
MOCs/             Maps of Content (thematic navigation)
```

Each folder gets an `index.md` file for navigation.

## Templates (18)

| Template | Use case |
|----------|----------|
| Daily | Daily journal entries |
| Meeting | Meeting notes with attendees, decisions, action items |
| Project | Project documentation |
| Person | Contact profile (role, context, relationship) |
| Partnership | Partnership tracking |
| Event | Events and conferences |
| Article-Draft | Long-form content drafts |
| Social-Post | Social media post drafts |
| Decision-Record | Decision documentation with outcome tracking |
| Dev-Log | Development session logs |
| Error-Solution | Bug/error documentation with resolution |
| Hub-Note | Hub pages that connect related notes |
| Knowledge-Note | Atomic knowledge notes (concepts, ideas) |
| MOC | Map of Content (thematic index) |
| Project-Index | Project folder index |
| Toolbox-Note | Tool/technique reference cards |
| ConflictReport | Disagreement documentation (used by anti-sycophancy) |
| Inbox-Item | Quick capture items for processing later |

All templates include Obsidian Templater syntax for automatic date/time insertion.

## Domain Rules

Three rule files for scoping AI behavior by vault area:

- **domain-example.md**: Template for creating your own domain-specific rules. Fill in team roster, project status, key contacts, and domain conventions.
- **pessoas.md**: Rules for the People directory. Relationship decay tracking, required fields, format guidelines.
- **content.md**: Editorial identity framework. Voice, platforms, content types, workflow patterns.

## Files

```
modules/vault-structure/
├── README.md
├── scaffold.sh           # Creates folder structure
├── rules/
│   ├── domain-example.md
│   ├── pessoas.md
│   └── content.md
└── templates/            # 18 templates
    ├── Daily.md
    ├── Meeting.md
    └── ... (16 more)
```
