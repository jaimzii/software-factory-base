# Issue process

> **What this is:** How issues enter, move, and close on the Development board · **Created:** 2026-12-20 · **Status:** active

## Intake
Every issue becomes a board task. No chat-only issues.
- Title: `ISSUE: <symptom>`
- Description: observed, expected, evidence (link/screenshot/log), severity
- Labels: `issue`, one of `p0` / `p1` / `p2`

## Severity
- **P0** launch blocker. Jumps queue. Foreman and owner notified same day.
- **P1** launch week.
- **P2** post-launch.

## Triage
The PM triages daily: assign epic bot, fold into existing task, or link as duplicate. No parallel duplicate work.

## Fix loop
Fix discussed in task comments. PR linked on task. The foreman verifies live. Auditor spot-checks P0/P1.

## Close rule
Close only on verified evidence, never on builder claim. Reopen on regression with new evidence.

## Roles
- Board admin: labels, views, board mechanics.
- PM: triage and assignment.
- The foreman: product ruling, verification, sandbox sign-off.
- The owner: scope, production, spending.
