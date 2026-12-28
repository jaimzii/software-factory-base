# Stage: implement

Worker: epic-dev, directed by pm. Haiku-mechanical for single-file exact-change steps.

Inputs: Trace-checked tech spec, task breakdown, testing plan.

Outputs: Commits and PR to staging, test evidence, board task comments, heartbeat log entries every 10 minutes, step check-offs with model that ran each step and any rescue.

Rules: own worktree only, path in first log entry. Sequential subagents unless disjoint files. Blockers logged immediately. Re-read spec doc tail fresh before claiming no reply. No production merge, deploy, or migration without the owner authorization.

Exit: checks green, PR to staging merged or ready, evidence logged for sandbox sign-off.
