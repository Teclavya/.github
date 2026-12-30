# Implementation Plan: `<Feature / Change Name>`

- **Spec:** `specs/<feature>/spec.md` | **Risk Tier:** `<Low|Medium|High>` | **ADLC Level:** `<1|2|3|4|5>`

## Architecture Decisions & Alternatives
- **Chosen Option:**
- **Alternatives Considered:**
- **Contract / Schema Impact:** <!-- APIs, DTOs, Flyway V__ + compensating/down-migration SQL -->

## Task Breakdown & Agent Role Contracts
| Task | Assigned Role | Scope / Branch | Estimate | Budget / Cap & Escalation | Depends On |
|---|---|---|---|---|---|
| T1 | Coding Agent | `feature/<slug>` | | 3 retries / 120m / 250k tok; halt on High-risk drift | Spec approved |
| T2 | Test / QA Agent | `feature/<slug>` | | 30m; halt if coverage `<85%` | T1 |
| T3 | Independent Review | `feature/<slug>` (read-only) | | 20m / 80k tok; `REJECT` on missing proof | T2 |

## Dependencies & Rollback Approach
- **Dependencies:**
- **Rollback Command / Procedure:** <!-- e.g., `git revert <sha>` or compensating `V__` / down-migration SQL -->
