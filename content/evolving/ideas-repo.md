---
title: "Ideas repo: one place for every idea, worked by Claude"
tags: [evolving, ideas]
status: trial
---

One private git repo catches every idea, from the first sentence to "has its own repo".
You talk to Claude in a project chat; Claude files, shapes and keeps the records. Git
is the only copy of anything worth keeping.

The [ideas inbox](ideas-inbox.md) is the same move inside one repo. This is the level above:
ideas before they have a repo, and a record of every project.

The general setup underneath (rules, memory and plans in the repo, not in project settings)
is the [repo-backed Claude project](repo-backed-project.md); this page adds the ideas layer.

## Why

| without it | failure |
|---|---|
| ideas in chats and notes apps | gone with the session; nobody finds them again |
| plan lives in a chat reply or a shared doc | drifts from what was built; two versions, no history |
| one long chat for everything | context fills up; one PR mixes five topics |
| rules in prompts, memory and notes | they disagree; nobody knows which one wins |
| statuses never updated | the list lies: shipped things look open, dead ones look alive |

## The pieces

| piece | role |
|---|---|
| ideas repo | markdown records with frontmatter; the single source of truth |
| `CLAUDE.md` | every working rule, changed only by PR |
| project chat | where you talk; a coordinator Claude starts a thread per piece of work |
| threads | one per piece of work, each ends in its own PR |
| project memory | facts a fresh thread would otherwise ask again; never rules |
| viewer | small private web app showing every record at a glance |
| review | you skim PRs; a regular run fixes stale statuses |

## Three kinds of record

| kind | what | where | status field |
|---|---|---|---|
| idea | might become a project | `ideas/<slug>.md` | `maturity` |
| project | has its own repo | `projects/<slug>/README.md` | `status` |
| feature | improves an existing project | `projects/<slug>/ideas/<slug>.md` | `maturity` |

```
ideas/                one file per idea, kebab-case slug
  _template.md
projects/<slug>/
  README.md           repo, url, status
  ideas/              features for that project
templates/repo/       docs skeleton copied into each new project repo
TODO.md               chores that are not ideas, one checkbox line each, deleted when done
CLAUDE.md             the rules
```

Projects that predate the repo still get a record, so new ideas can relate to them.

```yaml
---
title: Plant watering bot
pitch: A cheap sensor-driven bot that waters houseplants before they wilt.
maturity: spark
created: 2026-10-15     # never changes
updated: 2026-10-15     # bumped on every real edit
tags: [hardware, home]  # reused; a shared tag groups a family
became:                 # only when promoted: projects/<slug>
---
```

Projects carry `status`, `repo`, `url`, and `idea` (the file they grew from). `pitch`
earns its keep: one line, what and why. It's what you scan, and what Claude matches
new ideas against.

## Lifecycle

```mermaid
stateDiagram-v2
  [*] --> spark: captured in your words
  spark --> explored: research, open questions
  explored --> shaped: purpose, goals, non-goals, name
  shaped --> promoted: you create the repo
  spark --> feature: improves an existing project
  explored --> feature
  spark --> parked
  explored --> parked
  shaped --> parked
```

| scale | values |
|---|---|
| idea `maturity` | `spark`, `explored`, `shaped`, `promoted` (+ `became:`), `parked` (say why) |
| project `status` | `building`, `live` (usable and in use, even locally), `parked` |
| feature `maturity` | `spark`, `explored`, `shaped`, `building` (link PR), `shipped`, `parked` |

Move a record up only when its file supports the new level.

## Flow

1. **Capture fast.** Drop a sentence in the chat. Claude checks for an existing record on
   the topic, writes the file at `spark` with your words as the body, no invented detail,
   and opens the PR in the same go.
2. **Shape in one file.** Research, open questions, name candidates: all in the idea's body.
   Needs a second file → ready for its own repo.
3. **Promote.** You create the repo (Claude can't); Claude copies the docs skeleton
   ([ADRs](../principles/adr.md), [architecture](../principles/architecture.md), naming,
   research) and seeds it from the idea. Links go one way: idea → project. The project
   repo never mentions the private ideas repo.
4. **Decide in files.** Every decision you make gets an ADR in the project repo, in the same
   PR as the work. Before a task Claude reads the ones that touch it, newest first; newer
   wins over older, over notes, over memory.

## Working rules

The heart of it. All in `CLAUDE.md`, project-independent, copyable as is.

| rule | what it means |
|---|---|
| everything in git | plans, research, reviews, decisions are committed. A chat reply, artifact or shared doc may show a draft, never the only copy. Disagree → the repo wins |
| commit in the same go | capture and PR happen together; nothing waits in a chat to be "written up later" |
| rules live in one file | project instructions say only "follow CLAUDE.md". A rule changes by PR, so it has a diff and a reason |
| one thread per piece of work | a new idea or a new feature gets its own thread, even if the project already has one open. Follow-ups stay. Test: would it get its own PR or title? |
| before a task | pull, read project memory, read the relevant decisions |
| a PR for every change | one topic each; the thread that opens it merges it once CI is green and comments are handled |
| memory is a cache | short facts (a preference, a limit of the tools), not what the repo says |

## Coordinator and threads

```mermaid
sequenceDiagram
  participant You
  participant C as Coordinator
  participant T as Thread
  participant R as Repo
  You->>C: "oh, and an idea..."
  C->>T: start thread, with your message
  T->>R: pull, read memory + decisions
  T->>R: branch, commit, PR, merge
  T->>C: result or question
  C->>You: one-line summary, link to thread
```

The coordinator does no work itself. It works out what you meant and routes it, so a
stray thought never derails a thread mid-task.

## Viewer and review

- **Viewer.** Reads a clone, pulls every few minutes, shows every record on one page:
  search, tag and status filters, a board. Listens on localhost, reached over a private
  network: as private as the repo, no login to build.
- **PRs.** Small and single-topic, so skimming what Claude filed and how it worded it is quick.
- **Review run.** Records drift: work happens in project repos and nobody bumps the idea.
  A regular run walks every record, checks the project repos, fixes stale statuses,
  suggests what's worth picking up.

## Start your own

1. Private repo: `ideas/_template.md`, `projects/`, `TODO.md`, `templates/repo/`.
2. `CLAUDE.md`: record kinds, frontmatter, scales, capture rule, then the working rules above.
3. A Claude project on the repo; its instructions: "Follow CLAUDE.md."
4. Drop your first idea in the chat.

## Open

- The review run is planned, not built: which status changes may it make alone, which only propose?
- `parked` mixes "done, served its purpose" and "set aside". Add a `done` status?
- Publish a starter template repo to "Use this template" from?
