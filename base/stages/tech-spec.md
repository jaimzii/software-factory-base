# Stage: tech-spec

Worker: pm.

Inputs: Locked product spec, factory governance, repository state.

Outputs: Technical spec in the spec doc, board task breakdown, testing plan, model assignments per step, rollback path.

Gate: The foreman trace check before any build. Automatic fail conditions: breaking a hard product ruling, production changes without the owner authorization path, steps without exact files/changes/tests.

Exit: trace check PASS logged in spec doc Communication log.
