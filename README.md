# software-factory (base)

> **What this is:** A declarative agent factory template: roles, workers, stages, scorers and governance gates · **Created:** 2026-12-28 · **Status:** private portfolio extract

This is a copy prepared for a portfolio. It is disconnected from live systems and ships with blank or placeholder config.

## Problem

Agent builds drift when roles, sign-offs and definitions of done live in chat. This puts them in files that can be diffed and reviewed.

## Architecture

- `base/ROLES.md`: identities, least privilege, token and memory rules
- `base/workers/`: one file per role (foreman, PM, short-lived epic developer, mechanical worker, researcher, auditor)
- `base/stages/`: product spec, tech spec, implement, sandbox sign-off, each with inputs, outputs, gate and exit
- `base/scorers/`: rubrics for honest status reporting, scope discipline and fidelity to product rulings
- `base/MODEL-POLICY.md`, `base/ISSUES.md`: which model tier does what, and how issues move

Gates: the tech spec is trace-checked before any build, verification runs against live evidence rather than builder summaries, the auditor never builds what it audits, and production needs the owner's explicit authorization.

## What it proves

Designing how agents are allowed to work: separated duties, least privilege, evidence-based sign-off and scoring of the process itself.

## What it does not claim

- There is no runtime in this repo. These are definitions that people and agent tools follow.
- The gates are written rules, not code that enforces them.
- The per-domain factories are not included.

## Status

Draft, extracted from a private repo.
