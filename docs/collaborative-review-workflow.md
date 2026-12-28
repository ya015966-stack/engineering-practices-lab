# Collaborative Review Workflow

A second set of eyes is most useful when review is independent, scoped, and evidence-based. This workflow keeps collaboration practical without treating approval as a substitute for validation.

## 1. Agree on the change

- State the problem, intended outcome, and explicit non-goals before editing.
- Keep the proposed change small enough for a reviewer to understand in one pass.
- Identify files, interfaces, and users that could be affected.

## 2. Review independently

The author should summarize the change and its risks. The reviewer should inspect the diff independently and check:

- correctness and edge cases;
- security and privacy implications;
- compatibility and operational impact;
- whether tests or documentation support the claims;
- whether the change is narrower than the problem requires.

## 3. Resolve findings with evidence

- Record blocking findings separately from suggestions.
- For each finding, explain the impact and a concrete way to verify a fix.
- Do not mark a concern resolved solely because the code changed; inspect the resulting diff or test evidence.
- If a check cannot be run, state that limitation explicitly.

## 4. Preserve an auditable result

The pull request should describe the rationale, review outcome, validation performed, and any accepted residual risk. Keep collaboration attribution in the commit metadata where appropriate; do not use attribution as a substitute for an actual contribution.

## 5. Keep access safe

Use least-privilege repository permissions, avoid sharing credentials, and never weaken branch protections or required checks to accelerate a review.
