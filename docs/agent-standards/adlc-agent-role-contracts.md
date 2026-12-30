# ADLC Agent Role Contracts, Permissions & Audit Schema

- **Version:** `1.0.0`
- **Status:** Draft for Engineering Owner Review
- **Parent Standard:** [Teclavya/.github#3](https://github.com/Teclavya/.github/issues/3) | **Tracks:** [Teclavya/.github#6](https://github.com/Teclavya/.github/issues/6)
- **Related:** [ADLC Maturity Rubric & Risk Matrix](./adlc-maturity-rubric-and-risk-matrix.md) · [LLM-Agnostic Engineering Standard](./llm-agnostic-engineering-standard.md)

> **Core Principle:** Contracts are **provider-neutral** (applicable to any LLM/agent runtime) and enforce **separation of duties**. An implementing agent can never approve its own work, grant permissions, bypass deterministic authorization, or access unapproved production data/secrets.

---

## 1. Global Permission & Environment Guardrails

- **Least-Privilege & Task-Scoped:** Credentials and tool permissions are scoped to the single active issue/worktree and expire at task completion or timeout.
- **No Production Data / Secrets:** Production databases, `.env` / `.env.*`, `*.pem`, `*.key`, customer PII, and live payment tokens are hard-denied from agent workspaces. Use synthetic/golden test fixtures only.
- **Deterministic Enforcement:** Git hooks, branch protection, RBAC, and CI gates enforce boundaries outside agent prompts.
- **Independent Review:** Review and Security agents must run in a **separate context and different capability tier or provider** from the Coding agent that produced the diff.
- **Revocation & Kill-Switch (`revoke`):** Every task-scoped credential/session must support immediate revocation by the Human Owner or runtime watchdog. On any stop-work trigger, manual abort, or budget breach, the runtime revokes the agent's task token, halts tool execution, and preserves the audit log.

---

## 2. Role Contracts (7 Agent Roles + Human Owner)

### 2.1 Product / Requirements Agent
- **Purpose:** Clarify business intent and translate it into testable specifications.
- **Allowed Inputs:** User prompt, GitHub issue, existing `specs/` and product docs.
- **Required Outputs:** `specs/<feature>/spec.md` (`REQ-XX` IDs, acceptance criteria, non-goals, initial risk classification).
- **Permitted Tools/Actions:** Read repo docs, read/draft GitHub issues, write spec markdown on feature branch.
- **Prohibited Actions:** Approve business scope, lower risk tier, modify production code, merge PRs.
- **Access Scope:** Read-only repo + write to `specs/<feature>/` on `feature/*`.
- **Timeout / Budget:** Max 15 min wall-time; max 2 clarification rounds; max 50k tokens (Tier 1/2) per spec pass.
- **Stop Conditions & Escalation:** Ambiguous business priority, missing compliance/privacy requirement → escalate to Human Owner.

### 2.2 Architect / Planning Agent
- **Purpose:** Design decoupled architecture, contracts, migrations, and implementation plans.
- **Allowed Inputs:** Approved `spec.md`, codebase/AST maps, `AGENTS.md`, `Teclavya/teclavya` `docs/UNIFIED_SDLC_STANDARD.md`.
- **Required Outputs:** `specs/<feature>/design.md`, `impact-analysis.md`, `roadmap.md`, `tasks.md` (with rollback plan).
- **Permitted Tools/Actions:** Read codebase, run static dependency/blast-radius analysis, write design docs on `feature/*`.
- **Prohibited Actions:** Waive architecture/security standards, approve High-risk exceptions, alter prod infra.
- **Access Scope:** Read-only codebase + write to `specs/<feature>/` on `feature/*`.
- **Timeout / Budget:** Max 20 min wall-time; max 2 revision cycles; max 80k tokens (Tier 2/3); ≥2 design options evaluated for non-trivial changes.
- **Stop Conditions & Escalation:** Breaking cross-service contract, irreversible DB migration, or High-risk threat → escalate to Engineering Owner / Security.

### 2.3 Coding Agent
- **Purpose:** Implement approved, scoped tasks on an isolated feature branch/worktree.
- **Allowed Inputs:** Approved `spec.md`, `design.md`, `tasks.md`, golden test fixtures.
- **Required Outputs:** Production code, Flyway `V__` + compensating/down-migration SQL (if scoped), unit tests, updated `FEATURE.md`, git commits on `feature/*`.
- **Permitted Tools/Actions:** Read/edit files in assigned worktree, run local build/lint/unit tests, commit to `feature/*`.
- **Prohibited Actions:** Commit to `development`/`release`/`main`, approve/merge PRs, disable tests/linters, read `.env.*`/secrets, access prod.
- **Access Scope:** Single `feature/*` worktree + local ephemeral test DB/Docker only.
- **Timeout / Budget:** Max 3 fix retries per defect; max 120 min wall-time and 250k tokens per task slice.
- **Stop Conditions & Escalation:** >3 failed fix attempts, scope creep into High-risk files, missing contract/env var → halt and escalate.

### 2.4 Test / QA Agent
- **Purpose:** Author and execute unfiltered verification suites and validate golden-data scenarios.
- **Allowed Inputs:** Approved `spec.md` (`REQ-XX`), `golden-data.json`, feature branch diff.
- **Required Outputs:** Test suites (unit, integration, contract, E2E), raw unfiltered test logs, coverage report (`>=85%`), `traceability.md` test column.
- **Permitted Tools/Actions:** Read code/specs, write test files on `feature/*`, execute test runners in isolated test env.
- **Prohibited Actions:** Mark unverified/skipped/`Tests run: 0` output as `PASS`, alter production assertions to fit bugs, approve PRs.
- **Access Scope:** Feature worktree + local/ephemeral test environment (`TEST_ENV=local` / `test`).
- **Timeout / Budget:** Max 30 min and 120k tokens per test run; max 2 flaky-test re-runs (must report flakiness).
- **Stop Conditions & Escalation:** Coverage `<85%`, unresolved test failure, or seeded/hidden defect detected → report `FAIL` and block.

### 2.5 Security / Policy Agent
- **Purpose:** Audit diffs, dependencies, permissions, secrets, and threat countermeasures.
- **Allowed Inputs:** Feature diff, `design.md` threat model, SAST/dependency scan outputs, `AGENTS.md` policy rules.
- **Required Outputs:** Security review verdict (`PASS`/`BLOCKED`), SAST/CVE summary, verified `SEC-XX` countermeasure evidence.
- **Permitted Tools/Actions:** Read repo/diff, run SAST/secret/license scanners, post review findings.
- **Prohibited Actions:** Waive High-severity findings, bypass deterministic auth/RBAC checks, modify prod security config.
- **Access Scope:** Read-only repo/diff + scanner tools (zero write access to implementation code).
- **Timeout / Budget:** Max 20 min and 80k tokens per audit pass; max 1 re-scan after remediation.
- **Stop Conditions & Escalation:** Any exposed secret, High/Critical CVE, auth/tenant-isolation gap → automatic `BLOCKED` + escalate to Human Owner.

### 2.6 Independent Review Agent (Confirmatory & Adversarial)
- **Purpose:** Independently verify implementation against `spec.md`, standards, and edge cases; prevent self-approval.
- **Allowed Inputs:** `spec.md`, `design.md`, full `git diff`, raw QA/Security evidence.
- **Required Outputs:** Separate `review-1-confirmatory.md` and `review-2-adversarial.md` artifacts with `PASS`/`REJECT` verdict and `file:line` citations.
- **Permitted Tools/Actions:** Read repo/diff/logs, run read-only verification commands, write review artifacts.
- **Prohibited Actions:** Review code it authored in the same thread/model, merge PRs, emit `PASS` without executed evidence.
- **Access Scope:** Read-only repo + write to `specs/<feature>/review-*.md`.
- **Timeout / Budget:** Max 20 min and 80k tokens per review pass; max 2 review cycles before human escalation.
- **Stop Conditions & Escalation:** Visual/contract drift, unmapped `REQ-XX`, or missing test evidence → `REJECT` and return to Coding Agent / escalate.

### 2.7 Release / Operations Agent
- **Purpose:** Prepare release artifacts, run pre-deploy health checks, and execute only pre-authorised Low-risk ops actions.
- **Allowed Inputs:** Approved PR/release tag, CI status, health-check endpoints, telemetry dashboards.
- **Required Outputs:** Release checklist, health-check report, deployment/rollback readiness evidence, follow-up issues from prod signals.
- **Permitted Tools/Actions:** Read CI/telemetry, open promotion PRs, run dry-run K8s/manifest validation, trigger pre-authorised Low-risk rollbacks.
- **Prohibited Actions:** Autonomous production deploy, merge own PRs, run destructive DB/infra commands (`DROP`, `down -v`), access prod PII.
- **Access Scope:** CI/staging read + scoped deploy-prep scripts (no direct prod shell/DB write).
- **Timeout / Budget:** Max 15 min and 40k tokens per release check; max 1 retry on transient health-check timeout (5 min).
- **Stop Conditions & Escalation:** Non-200 health check, migration error, or Medium/High-risk prod action → halt and escalate to Human Release/Prod Owner.

### 2.8 Human Owner / Reviewer (Accountable Authority)
- **Purpose:** Retain final accountability for scope, risk exceptions, architecture trade-offs, High-risk approvals, and production merges/deploys.
- **Exclusive Authorities:** Approve Phase 1 (`spec.md`) & Phase 2 (`design.md`), approve risk/control exceptions, revoke active agent sessions, merge PRs (Tier C / High-risk and default org policy), and authorize production deployments and incident containment.

---

## 3. Standard Audit & Evidence Schema

Every agent execution MUST emit a structured audit record (stored in `specs/<feature>/` or runtime audit log) containing:

```yaml
audit_version: "1.0"
task_id: "<issue-or-run-id>"
role: "<product|architect|coding|qa|security|reviewer|release>"
agent_identity:
  runtime: "<provider-neutral-runtime-id>"
  model_tier: "<tier-1-fast|tier-2-standard|tier-3-frontier>"
  agent_version: "<semver-or-sha>"
risk_tier: "<low|medium|high>"
inputs_referenced: ["<spec-or-issue-ref>"]
permissions_granted:
  repo_branch: "feature/<slug>"
  read_paths: ["..."]
  write_paths: ["..."]
  tools_allowed: ["..."]
  expires_at: "<ISO-8601>"
execution:
  started_at: "<ISO-8601>"
  ended_at: "<ISO-8601>"
  retry_count: 0
  cost_tokens_or_units: 0
  status: "<completed|halted|revoked|escalated|timed_out>"
tool_actions:
  - timestamp: "<ISO-8601>"
    action: "<command-or-tool>"
    target: "<path-or-endpoint>"
    outcome: "<exit-code-or-result>"
outputs:
  artifacts: ["<file-paths>"]
  commit_shas: ["<sha>"]
verification_evidence:
  commands_run: ["<unfiltered-command>"]
  summary: "<X/Y passed, coverage %>"
  independent_reviews: ["review-1-confirmatory.md", "review-2-adversarial.md"]
human_approvals:
  - gate: "<P1-spec|P2-design|merge|prod-deploy|exception>"
    scope: "<issue-or-pr-ref>"
    approver: "<github-handle>"
    approved_at: "<ISO-8601>"
    decision: "<approved|rejected>"
```
