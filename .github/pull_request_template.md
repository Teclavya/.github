<!-- Read AGENTS.md before opening a PR. Every claim below must match the actual git diff. -->

## Summary & Scope
- **What & Why:** <!-- Concise explanation of the change -->
- **In Scope:** <!-- Bullet list -->
- **Out of Scope / Known Limitations:** <!-- Explicitly list deferred work, edge cases, or known limitations -->

## Linked Issue, Spec & Risk Classification
- **Issue:** <!-- Fixes #123 | Related #456 -->
- **Specification:** <!-- Link to specs/<feature>/spec.md -->
- **Risk Tier:** `Low` | `Medium` | `High`
- **ADLC Level:** `Level 2` | `Level 3` | `Level 4` | `Level 5`
- **Required Human Gates:** <!-- e.g., P1 Spec, P2 Design, Code Merge, Prod Deploy -->

## Requirements Traceability
| Req / Item | File / Symbol | Verification Test / Proof | Status |
|---|---|---|---|
| `REQ-01` | | | |

## Test Plan & Verification Evidence (Unfiltered)
- [ ] Unfiltered unit/integration tests pass (`<command>` → `X/Y passed`, `0` skipped)
- [ ] Coverage `>= 85%` on changed files (`<XX%>`)
- [ ] Lint / typecheck / build pass (`<command>`)
- [ ] Review evidence linked (`review-1-confirmatory.md`, `review-2-adversarial.md`)

```text
<!-- Paste concise unfiltered test summary output here -->
```

## Security & Secret Checks
- [ ] No secrets, `.env.*`, `*.pem`/`*.key`, or PII exposed in code, diffs, or logs
- [ ] Input validation & deterministic auth/RBAC checks verified (no agent self-approval)
- [ ] SAST / dependency scan clean (no High/Critical findings)

## Deployment & Rollback Readiness
- [ ] Target branch is `development` (never `release` or `main` directly)
- [ ] No DB migration (or compensating `V__` / down-migration SQL tested locally)
- [ ] Rollback command/procedure verified: <!-- e.g., `git revert <sha>` -->
