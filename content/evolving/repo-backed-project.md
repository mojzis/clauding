---
title: "Repo-backed Claude project: the repo holds the rules, memory and work"
tags: [evolving, claude-project]
status: trial
---

A claude.ai project, backed by a git repo. Everything that shapes how Claude works there
(rules, plans, decisions, todos, what's worth remembering) lives in the repo. The project's
own settings carry one line: "Follow CLAUDE.md in the repo."

Works for any project you run through claude.ai chat rather than a local terminal. One
example: the [ideas repo](ideas-repo.md).

## Why

| setup lives in | failure |
|---|---|
| project instructions | no history, no diff, no reason; nobody remembers why a rule is there |
| project memory | grows into a second rulebook; contradicts `CLAUDE.md`; invisible to Claude Code and other tools |
| artifacts, shared docs, chat replies | the plan drifts from what was built; two copies, neither authoritative |
| one long chat | context fills up; one PR mixes five topics |

In the repo, a rule is a line in a file: reviewed in a PR, readable by every tool that opens
the repo, portable to the next project by copying the file.

## Where things go

| thing | where | not |
|---|---|---|
| project instructions | one line: "Follow CLAUDE.md in the repo." | rules, preferences, layout |
| working rules | `CLAUDE.md`, changed only by PR | instructions, memory |
| plans, research, reviews | files in the repo, committed when written | only an artifact or a chat reply |
| decisions | one [ADR](../principles/adr.md) per decision, in the PR it affects | memory, chat |
| todos | `TODO.md`, one checkbox line each, deleted when done | memory, chat |
| ideas mid-task | [ideas inbox](ideas-inbox.md) | the current PR |
| project memory | short cache: a preference, a tool limit, a pointer to a file | anything the repo already says |
| artifacts, docs | a view or a draft of a repo file | the only copy |

**Memory is a cache, the repo is the store.** Memory saves a fresh thread from asking again;
it's not authoritative. When memory and the repo disagree, the repo wins and memory gets fixed.

## Working rules

The copyable core. Put them in `CLAUDE.md` as a project-independent section.

| rule | what it means |
|---|---|
| rules live in one file | `CLAUDE.md` holds every rule. To change one, edit it in a PR. Never add rules to instructions, memory or notes |
| content lives in the repo | anything worth keeping is committed in the same go. An artifact or doc can show or draft it, never be the only copy. When the draft changes, update the repo. Disagree → the repo wins |
| one thread per piece of work | new problem → new thread, even if a thread on the project is open. Follow-ups and fixes stay in the thread that owns the PR. Test: would it get its own PR or title? |
| before a task | pull the default branch, read project memory, read the decisions that touch the task, newest first. Newer wins over older, over docs, over memory; fix the stale text |
| a PR for every change | branch, PR, one topic. The thread that opens it merges it once CI is green and comments are handled |
| write it short | lead with the outcome, link instead of repeating |

## How a request flows

```mermaid
sequenceDiagram
  participant You
  participant C as Coordinator
  participant T as Thread
  participant R as Repo
  You->>C: a request, in the project chat
  C->>T: new thread, your message attached
  T->>R: pull, read CLAUDE.md, memory, decisions
  T->>R: branch, commit, PR, merge
  T->>C: result or question
  C->>You: one line, link to the thread
```

The coordinator routes; it doesn't do the work. Each thread starts fresh, so everything it
needs must be in the repo or in memory. That pressure is the point: anything you'd have to
tell Claude twice belongs in a file.

## Set it up

1. Repo with `CLAUDE.md`, `TODO.md`, `docs/decisions/` (or `docs/adr/`).
2. In `CLAUDE.md`: a "How we work" section with the working rules above, then what's
   specific to this project.
3. claude.ai project with the repo attached. Instructions: "Follow CLAUDE.md in the repo."
4. Leave memory empty. Let it fill with facts as threads learn them; move anything that
   turns out to be a rule into `CLAUDE.md` by PR.

Starter section for `CLAUDE.md`:

```markdown
## How we work

### Rules live here
All rules for working in this repo live in this file. The project instructions only say
"follow CLAUDE.md". To change a rule, edit this file in a PR; don't add rules to project
instructions, memory or other notes.

### Content lives in the repo
Plans, research, reviews, notes and decisions go into the repo. An artifact, doc or chat
reply can show or draft it, but is never the only copy. Commit it in the same go. If they
disagree, the repo wins.

### Threads
A new thread for each new piece of work. Follow-ups and changes to work a thread is
doing, including its open PR, stay there. Unsure: would it get its own PR or title?

### Before starting any task
1. `git pull` the default branch.
2. Read the project memory.
3. Read the decisions that touch the task, newest first. Newer wins.

### Pull requests
Branch and PR for every change, one topic each. The session that opens a PR merges it
once CI is green and review comments are handled.
```

## Open

- Memory still lives outside the repo. Mirror it into a file (`docs/memory.md`) so it has
  history, or keep it a disposable cache?
- Self-merge suits a solo repo. With other people, which PRs still wait for a human?
- Several repos attached to one project: does each keep its own `CLAUDE.md` and the
  project point at one, or does one repo hold the rules for all?
