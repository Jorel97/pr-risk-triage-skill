# PR Risk Triage

Use this skill when an agent needs to review a pull request for merge risk,
especially when the user asks for a practical code review rather than a broad
style pass.

## Workflow

1. Read the PR title, description, changed files, and any failing checks.
2. Identify the behavioral surface: inputs, outputs, persistence, auth,
   network calls, permissions, and user-visible UI.
3. Review the diff from highest blast radius to lowest. Prioritize correctness,
   data loss, security, privacy, concurrency, migrations, and missing tests.
4. For each finding, include a severity, exact file/line or function reference,
   reproduction path, expected behavior, actual behavior, and a concrete fix.
5. If a concern is plausible but not proven, mark it as an open question rather
   than a finding.
6. End with a merge-readiness verdict: `block`, `needs follow-up`, or `ready`.

## Output Format

Start with findings, ordered by severity. Keep summaries secondary.

```markdown
## Findings

- [P1] Short title
  File/function:
  Risk:
  Reproduction:
  Fix:

## Open Questions

- Question or assumption that affects review confidence.

## Verdict

`block` | `needs follow-up` | `ready`
```

## Review Heuristics

- Treat missing regression coverage as a finding when the code changes shared
  behavior, auth, billing, money movement, migrations, or deletion paths.
- Check that validation happens before side effects.
- Check that retries, pagination, and empty states are deterministic.
- Check that new API fields are backward compatible.
- Check that logs do not leak secrets, tokens, emails, wallet keys, or private
  payloads.
- Avoid nitpicks unless they hide a concrete maintenance or behavioral risk.

## Stop Conditions

Stop once all changed behavioral surfaces have been inspected and the verdict is
supported by specific evidence. Do not invent test results; say which commands
were not run when verification is incomplete.

