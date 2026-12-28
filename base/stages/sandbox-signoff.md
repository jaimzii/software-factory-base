# Stage: sandbox-signoff

Worker: foreman.

Inputs: Staging/sandbox build, test evidence, acceptance criteria from product spec.

Outputs: Sign-off verdict logged in spec doc, defects list back to implement when failing, production recommendation to the owner when passing.

Gate: The foreman sign-off. Verification against live evidence (running build, screenshots, logs, database checks), never builder summaries alone. Unverified items are named as unverified.

Exit: PASS to prod stage pending the owner authorization, or defects returned to implement.
