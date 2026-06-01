# The Forge -- Architecture

## Purpose

Compound engineering knowledge over time while maintaining clean IP separation between personal and employer-owned information. The knowledge loop is the core value -- not just task automation.

---

## Two-Domain Architecture

### Personal Domain (VPS)
- Hermes instance running on a personal VPS -- top-level orchestrator, memory, and skills
- Discord bots: personal (Claude Code#1957) and work (hermes-gateway-work)
- Skills repo: `github.com/kellmat74/hermes-skills` -- reusable patterns, portable engineering capital
- Backlog: `github.com/kellmat74/the-forge` (this repo) -- issues, ADRs, project status
- Owned and controlled by Matt Kelley permanently

### Work Domain (Work Laptop / Work Profile)
- Separate Hermes profile (`~/.hermes/profiles/work`) -- isolated memory, sessions, config
- Work gateway: `hermes-gateway-work.service` (user systemd), home channel `#work-general`
- Policy-constrained: no write access to personal GitHub from work context
- Clean separation: when a job ends, wipe the profile -- nothing leaks back

---

## Knowledge Loop

```
Work Experience --> Abstract the lesson --> Matt commits to kellmat74/hermes-skills --> Personal Hermes picks it up
                                                       ^
                           Personal patterns flow down into Work Hermes via skills sync
```

The git commit is the human review gate. Matt controls what crosses domains.

---

## What Can Cross Domains (via hermes-skills)
- Architecture patterns
- Development workflows
- Testing approaches
- Design heuristics
- Agent orchestration strategies
- Productivity improvements

## What Cannot Cross Domains
- Source code
- Customer or patient information
- Internal documentation
- Credentials
- Proprietary business logic
- Anything employer-confidential

---

## Infrastructure (as of 2026-06-01)

| Component | Details |
|---|---|
| VPS | Personal Linux server, Hermes default profile |
| Personal bot | Claude Code#1957, connected to The Forge Discord server |
| Work bot | hermes-gateway-work, The Forge server, #work-general home channel |
| GitHub | gh CLI as kellmat74, Codex + Anthropic OAuth in auth.json |
| Skills repo | github.com/kellmat74/hermes-skills -- nightly sync cron at 3am |
| Backlog repo | github.com/kellmat74/the-forge (this repo) |
| Work repos | visiquate/* on github.com; git.visiquate.com (internal GitLab, creds on work laptop) |

---

## Discord Channel Map (The Forge Server)

| Channel | ID | Purpose |
|---|---|---|
| #general | 1511035250250088581 | Primary chat, personal bot home |
| #cron-results | 1511048781955731627 | Automated cron/agent output |
| #forge-log | 1511048783084126269 | Architecture decisions, project status |
| #work-general | 1511049713200398356 | Work bot home channel |

---

## Key Decisions

| Date | Decision |
|---|---|
| 2026-06-01 | Work Hermes = separate profile, NOT separate install -- simpler to maintain |
| 2026-06-01 | Formal human review step dropped -- repo isolation + Matt controls the commit is sufficient |
| 2026-06-01 | the-forge repo created as canonical backlog (issues) and architecture home (docs/) |

---

## Session Discipline (Both Domains)

Every session should ask: "What generalized lesson can be extracted from this work?"

- Write extractable lessons to skills immediately
- Save architectural decisions as issues or ADRs in the-forge
- Personal memory must never contain employer-specific context -- keep it generic
- Skills in hermes-skills must pass the "no confidential info" test before commit

---

## Related Resources

- [hermes-skills repo](https://github.com/kellmat74/hermes-skills) -- reusable skill library
- [Backlog](https://github.com/kellmat74/the-forge/issues) -- active task queue
