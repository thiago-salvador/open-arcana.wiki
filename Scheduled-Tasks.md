# Scheduled Tasks

**Module: `scheduled-tasks`** | Category: Automation | 4 files

Templates for setting up autonomous recurring agents. These run on a schedule (via Claude Code's scheduled tasks feature) without user interaction.

## Example Templates

### Morning Briefing
Runs daily at your preferred morning time. Collects overnight changes, calendar events, pending tasks, and unread alerts into a structured briefing in the Daily Note.

### End of Day
Runs at end of work day. Summarizes work completed, captures unlogged decisions, identifies open threads, and sets up tomorrow's context.

### Weekly Review
Runs weekly (typically Monday). Aggregates 7 days of daily notes, calculates anti-sycophancy metrics, identifies patterns, and generates a structured review.

## How Scheduled Tasks Work

Claude Code supports scheduled tasks that run automatically. Each task is a prompt that executes on a cron schedule. The templates provide the prompt patterns you can adapt.

To set up a scheduled task:

1. Use `/schedule` in Claude Code to create a new task
2. Set the cron expression (e.g., `0 8 * * *` for 8 AM daily)
3. Paste the prompt from the template
4. The task runs autonomously and writes results to your vault

## Customization

The templates are starting points. Adapt them for your specific needs:
- Add or remove data sources based on which MCPs you have configured
- Adjust the output format and location
- Add domain-specific checks or reports
- Chain tasks (e.g., morning briefing triggers follow-up tasks)

## Files

```
modules/scheduled-tasks/
├── README.md
└── examples/
    ├── morning-briefing.md
    ├── end-of-day.md
    └── weekly-review.md
```
