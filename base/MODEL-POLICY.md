# Model policy

> **What this is:** Which model runs which factory role, set to keep session limits under control · **Created:** 2026-12-20 · **Status:** active

- **Opus (@pm):** tech specs and trace-checks only. No routine back-and-forth, triage, testing runs, or board updates.
- **Sonnet (@builder):** everything else. PM back-and-forth, triage, build coordination, live tests, board comments.
- **Haiku:** purely mechanical single-file exact-change steps.
- **@auditor / @boardadmin:** cheap models. Auditor and board admin never need Opus.
- Live test runs capped and batched. No repeated 10-case runs without the foreman approval.
- Persistent bots carry instructions + working folder + history every turn; that overhead is real. Keep bot context lean.
