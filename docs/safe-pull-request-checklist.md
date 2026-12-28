# Safe Pull Request Checklist

A lightweight checklist for changes that should be easy to understand, verify, and maintain.

## Before opening a pull request

- [ ] **Keep the scope focused.** Prefer one coherent change per pull request.
- [ ] **Explain the reason.** Describe the problem or maintenance need, not only the files changed.
- [ ] **Preserve compatibility.** Call out changes to public interfaces, configuration, data formats, and supported environments.
- [ ] **Avoid secrets.** Never commit passwords, API keys, access tokens, private certificates, or production credentials. If a secret is exposed, revoke or rotate it; deleting it from the latest commit is not sufficient.
- [ ] **Check the diff.** Look for generated files, unrelated formatting, accidental binary files, and unexpected deletions.

## Verification

- [ ] Run the smallest relevant test set, then broader checks when practical.
- [ ] Record the exact commands and meaningful results in the pull request.
- [ ] If a check cannot be run, state why and describe the remaining risk.
- [ ] For documentation-only changes, verify links, headings, examples, and code blocks.

## Review and merge

- [ ] Make the change understandable to someone who did not implement it.
- [ ] Address substantive review feedback or explain why a suggestion is not applicable.
- [ ] Confirm required CI checks and repository review policies are satisfied.
- [ ] Use a merge strategy consistent with the repository's contribution policy.
- [ ] After merging, verify the default branch contains the intended change.

## Suggested pull request description

```markdown
## Why
What problem or maintenance need does this change address?

## What changed
- ...

## Verification
- [ ] Command/check: ...
- Result: ...

## Risks and compatibility
Known risks, behavior changes, and migration notes (or "None known").
```

## Principles

1. **Small changes are easier to review.** Reduce unrelated edits and keep the diff focused.
2. **Evidence beats claims.** Report checks that actually ran; do not describe unrun tests as passing.
3. **Security is part of correctness.** Treat credentials, permissions, input validation, and data exposure as first-class concerns.
4. **Make uncertainty visible.** Document assumptions, limitations, and follow-up work instead of hiding them.
5. **Protect the default branch.** Never weaken branch protections merely to make a merge easier.
