# End-to-End Sample Trace (ADLC Artifact Chain)

Demonstrates how a single **Low-risk** change flows through all 6 ADLC stages using the shared templates:

1. **Intent ([`adlc-intent.md`](../../../.github/ISSUE_TEMPLATE/adlc-intent.md)):**
   - Issue `#101`: *"Add health-check timeout configuration to `teclavya-agent-runtime`."* Risk: `Low` (isolated config, 1-commit revertable).
2. **Specification ([`adlc-spec-template.md`](./adlc-spec-template.md)):**
   - `REQ-01`: Health-check timeout defaults to `5000ms`, configurable via `HEALTH_TIMEOUT_MS`, bounded `[500, 30000]`.
3. **Plan ([`adlc-plan-template.md`](./adlc-plan-template.md)):**
   - Coding Agent updates config loader + unit tests on `feature/101-health-timeout`; QA runs unfiltered suite; Independent Reviewers audit diff. Rollback: `git revert <sha>`.
4. **Code + Tests ([`pull_request_template.md`](../../../.github/pull_request_template.md)):**
   - PR `#102` against `development`, linking `#101`, `spec.md`, `REQ-01`, risk tier `Low`, and rollback command.
5. **Review Evidence ([`adlc-review-evidence-template.md`](./adlc-review-evidence-template.md)):**
   - Unfiltered tests `42/42 passed (91% coverage)`; Confirmatory (`PASS`) + Adversarial (`PASS`) on separate tiers; Owner `@meruvak` approves merge.
6. **Production Signal ([`adlc-production-signal.md`](../../../.github/ISSUE_TEMPLATE/adlc-production-signal.md)):**
   - Staging telemetry shows 99th-percentile health check at `4800ms` under load → verified signal opens follow-up `#115` referencing PR `#102`.
