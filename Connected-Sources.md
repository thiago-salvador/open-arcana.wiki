# Connected Sources

**Module: `connected-sources`** | Category: Automation | 2 files

Templates for orchestrating multiple MCP (Model Context Protocol) data sources. Defines which sources to use for which contexts and how to cross-reference between them.

## Supported Sources

The template includes configuration patterns for:

| Source | MCP/Tool | Use case |
|--------|----------|----------|
| Obsidian Vault | Read/Write/Grep + Smart Connections | Source of truth, always |
| Notion | Notion MCP | Tasks, databases, execution |
| MS Calendar | Microsoft Graph MCP | Meetings, agenda |
| Teams | Microsoft Graph MCP | Chat context, decisions |
| Outlook | Microsoft Graph MCP | Communications (with spam filtering) |
| Read.AI | Read.AI MCP | Meeting transcripts |
| Google Calendar | Google Calendar MCP | Personal/secondary agenda |
| Gmail | Gmail MCP | Personal email |
| iMessages | iMessages MCP | Personal communications |
| GitHub | gh CLI | Code, projects, PRs |
| Apple Notes | Apple Notes MCP | Quick mobile captures |
| YouTube | yt-dlp CLI | Subtitles, transcripts |
| RSS/Atom | feedparser | News feeds, blogs |
| Twitter/X | bird CLI | Social monitoring |
| LinkedIn | LinkedIn MCP | Professional network |
| Figma | Figma MCP | Design context |

## Cross-Referencing Rules

The template defines which sources to combine for specific contexts:

- **Work context**: Teams + Outlook + Calendar + Read.AI + Notion + vault work folder
- **People context**: vault People/ + iMessages + Gmail + Teams + LinkedIn
- **Meeting context**: Read.AI + Google Cal + MS Calendar + vault meetings
- **Content context**: vault Content/ + Notion ideas + Gmail + Twitter + YouTube

## Setup

After installation, edit `.claude/rules/connected-sources.md` to:
1. Remove sources you don't use
2. Add your MCP server paths and configuration
3. Fill in database IDs for Notion integration
4. Configure email filtering rules

## Files

```
modules/connected-sources/
├── README.md
└── rules/connected-sources.md.template
```
