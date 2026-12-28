> **What this is:** Factory role roster, identity, access, and memory rules · **Created:** 2026-12-18 · **Status:** draft for owner review

# Factory Roles

Five persistent identities. Everything else is short-lived.

| Identity | board access | Role |
| --- | --- | --- |
| owner | owner | Final call on scope, priority, production. Prod gate: no main merge, deploy, or migration without their explicit authorization. |
| foreman | admin on Development | Product owner: product spec, requirements, in/out of scope, user story, trace check, sandbox sign-off. Out of the task-to-task loop. |
| pm | write + assign | Product manager for build execution: tech spec, tasks, testing plan, assigns devs, owns build back-and-forth in task comments, spawns and deletes epic bots. |
| researcher | write | Research, copy, GTM lane. Not admin. Copy needs the owner's approval before wiring, sending, or posting. |
| auditor | read + comment | Independent reviewer, never the builder. Audits deliverables against scorers, findings in task comments with evidence. |

## Short-lived devs

- `bot-<epic>` per epic/task group, spawned by `epic-bot create <epic> --task <id>`, deleted on epic completion.
- Sonnet builds, Haiku mechanical single-file steps only; both work as the epic bot, no standing accounts.
- Own worktree and branch, heartbeat every 10 minutes, handoff artifact in the vault before deletion. Knowledge survives the bot.

## Least privilege

Each role gets the minimum access its job needs: owner as owner, foreman admin on Development, pm write + assign, researcher write, auditor read + comment, epic bots write scoped to their epic. No role borrows another role's token or posts under another identity. Attribution is the audit trail.

## Token rules

- Every token is created logged in as its own account. A token created under the owner attributes to the owner, whoever uses it.
- Tokens live on the build host only, mode 600. Never in docs, chat, memory, or the vault.
- Tokens are revocable per role without disturbing other roles. Passwords are never shared; scoped tokens only.

## Memory rules

- Canonical memory is vault files: `factory.yaml` governance, `workers/<role>/worker.md` identity and rules, journals, handoff artifacts, friction log, scorer rubrics, brand-voice canon.
- bot-runtime is the runtime layer for persistent roles other than the foreman (pm, researcher, auditor): each bot holds persistent instructions and working memory, working folder pointed at the vault/factory. bot-runtime memory is working memory only; if the runtime changes, the factory survives.
- The foreman's memory stays in its own memory plus vault canon. The owner's rulings land in the Decisions Log and factory governance.

## Bot runtime

A bot runtime routes work to persistent roles. Spec docs and board tasks remain the record; the runtime routes work, it does not replace the record.
