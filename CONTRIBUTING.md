# Contributing

This repository collects practical engineering guidance. Contributions should be small, reviewable, technically accurate, and useful outside any single vendor or project.

## Before opening a pull request

- Explain the problem the change addresses and who benefits.
- Prefer a focused change over unrelated cleanup.
- Verify commands, links, version-specific claims, and examples against authoritative documentation where practical.
- Do not include credentials, tokens, private URLs, personal data, or production secrets.
- Mark assumptions and environment-specific behavior explicitly.
- Keep documentation accessible: use descriptive headings, concise paragraphs, and copyable examples.

## Pull request expectations

A pull request should include:

1. **Context** — the problem or motivation.
2. **Change summary** — what changed and what did not.
3. **Validation** — checks performed, with exact commands when useful.
4. **Risk notes** — compatibility, security, migration, or operational impact.
5. **Follow-ups** — known limitations that are intentionally deferred.

If a check was not run, say so. Never report an unexecuted check as passing.

## Review principles

Reviewers should focus on correctness, security, maintainability, scope, and clarity. Ask questions when intent is unclear; distinguish blocking defects from suggestions. A clean diff and passing automated checks do not replace human judgment for security-sensitive changes.

## Safe change boundaries

- Never weaken authentication, authorization, branch protection, or required checks merely to make a change merge.
- Do not commit generated credentials or real user data.
- Prefer reversible, narrowly scoped changes.
- For risky changes, document a rollback or recovery path.

## Documentation changes

Use stable links where possible. Include dates for time-sensitive guidance. Avoid presenting undocumented platform behavior as a guarantee.
