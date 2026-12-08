# JARVIS

A personal assistant system built on Claude: scheduled AI agents that research, organize and report, backed by Obsidian knowledge vaults and a command dashboard.

**Status:** in development. The code and configuration are being cleaned up and sanitized before they are published here.

## What it does

- **Morning brief**: a scheduled agent assembles the day's priorities each morning
- **Research pipeline**: one agent gathers sources, a second files them into structured notes, a third drafts from those notes
- **Orchestrator**: a lead agent assigns work to the others and reports status
- **Mission Control**: a dashboard showing agent activity and the state of each vault
- **Command interface**: typed and voice control over the agents

## Architecture

```
Scheduler -> Orchestrator agent -> Worker agents (research, archive, drafting)
                                        |
                              Obsidian vaults (Markdown)
                                        |
                           Dashboards (Mission Control)
```

## Skills it exercises

- Scheduling and automating unattended jobs
- Designing multi-step workflows across several agents
- Keeping structured, searchable records in Markdown

## Roadmap

- [ ] Publish sanitized agent prompts and schedules
- [ ] Document the vault structure
- [ ] Add a security module: log review and alert summaries fed from the [homelab](https://github.com/timbutlerjr11-arch/homelab)
- [ ] Write up lessons learned running agents unattended
