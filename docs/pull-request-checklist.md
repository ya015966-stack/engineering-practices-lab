# Pull Request Checklist

Use this checklist proportionally to the risk and size of the change. Not every item applies to every documentation-only contribution.

## Scope and intent

- [ ] The change solves a clearly stated problem.
- [ ] The diff is limited to the intended scope.
- [ ] Unrelated formatting or generated-file churn has been avoided.
- [ ] The description explains user-visible and operational effects.

## Correctness and validation

- [ ] Relevant tests, linters, builds, or documentation checks were run.
- [ ] Results are reported accurately; skipped checks are identified.
- [ ] Examples and commands were checked for current syntax.
- [ ] Boundary cases and failure behavior were considered.

## Security and privacy

- [ ] No secrets, credentials, personal data, or private infrastructure details are included.
- [ ] Authentication and authorization behavior is preserved or explicitly reviewed.
- [ ] Inputs, outputs, logs, and error messages do not expose sensitive information.
- [ ] Dependencies and external links are appropriate for the change.

## Compatibility and operations

- [ ] Compatibility and migration implications are documented.
- [ ] Configuration defaults remain safe.
- [ ] Rollback or recovery is understood for operationally risky changes.
- [ ] Monitoring or follow-up work is identified where necessary.

## Review readiness

- [ ] The PR title is specific and the description is complete.
- [ ] Screenshots or examples are included when they materially clarify the change.
- [ ] Review feedback has been addressed or explicitly discussed.
- [ ] The final diff has been inspected before merge.

## Risk-based review depth

A typo fix usually needs a lightweight check. Changes to authentication, authorization, cryptography, data deletion, migrations, deployment, or access controls deserve deeper review and appropriate tests. Do not treat this checklist as a substitute for domain expertise or required organizational controls.
