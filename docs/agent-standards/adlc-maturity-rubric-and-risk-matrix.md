# ADLC Maturity Rubric, Risk Taxonomy & Human Approval Matrix

- **Version:** `1.0.0`
- **Status:** Draft for Engineering Owner Review
- **Parent Standard:** [Teclavya/.github#3](https://github.com/Teclavya/.github/issues/3) | **Tracks:** [Teclavya/.github#4](https://github.com/Teclavya/.github/issues/4)
- **Related:** [LLM-Agnostic Engineering Standard](./llm-agnostic-engineering-standard.md) · [ADLC Agent Role Contracts](./adlc-agent-role-contracts.md)

> **Non-Negotiable Rule:** No agent can self-authorise a higher autonomy level, reclassify a change downward in risk, or waive a mandatory control. Risk classification and human approval gates are enforced deterministically outside agent prompts.

---

## 1. ADLC Maturity Rubric (Levels 1–5)

Maturity is selected **per product, service, change type, and risk**. Level 5 is not a universal target; a service may operate at Level 3 for database migrations and Level 4 for unit-tested UI fixes.

| Level | Name | Observable Capabilities | Required Controls | Entry Criteria | Exit Criteria (to Next Level) |
|---|---|---|---|---|---|
| **1** | **Agile SDLC** | Humans write specs, code, tests, and reviews; AI has no material lifecycle role. | Git branch protection, PR reviews, CI build/test gates. | Standard Git repo + CI pipeline. | Team agrees on `AGENTS.md` and basic prompt/review hygiene. |
| **2** | **AI-Assisted** | AI suggests stories, code snippets, and tests; humans author and accept/reject every edit. | Human-in-the-loop on all edits; no autonomous commits or tool execution. | `AGENTS.md` present; secrets excluded from AI context. | Traceable spec/PR templates adopted; deterministic local test suite green. |
| **3** | **AI-Built** | Agents draft specs, plans, code, and tests on isolated branches; humans approve requirements/design, review code, and own release. | Isolated worktrees (`feature/*`), `REQ-XX` traceability, unfiltered test evidence, 2-reviewer gate, human PR approval. | Reproducible local/CI test harness; risk taxonomy active. | Independent verifier roles separated from builder; audit logging enabled. |
| **4** | **AI-Led** | Separate agents execute bounded build, test, security, and independent review stages; humans approve specs, exceptions, and releases. | Dual-agent independent review (Confirmatory + Adversarial), role contracts enforced, cost/retry caps, DoD audit `PASS`. | Role contracts ([`adlc-agent-role-contracts.md`](./adlc-agent-role-contracts.md)) enforced; automated SAST/lint/coverage gates. | Outcome metrics baseline active; production-signal-to-intent loop verified in sandbox. |
| **5** | **ADLC (Continuous)** | Agents coordinate `Plan + Design → Build + Test + Deploy → Maintain`; verified production signals generate traceable follow-up intent. | Telemetry-driven intent intake, automated rollback triggers, human gates on all Medium/High-risk actions, continuous audit trail. | Level 4 proven over ≥1 release cycle with zero escaped P0/P1 defects from agent changes. | Ongoing quarterly audit of escaped defects, cost/change, and approval SLA. |

---

## 2. Five-Factor Risk Classification Taxonomy

Every change MUST be classified **before execution** using the five factors below. **The highest-scoring factor determines the overall risk tier** (no averaging down).

| Factor | Low Risk | Medium Risk | High Risk |
|---|---|---|---|
| **1. Impact** | Cosmetic, docs, internal refactor, or isolated test hardening; zero user/API contract break. | Shared service logic, non-breaking API/UI behavior change, or integration update. | Auth/RBAC, payments/billing, tenant isolation, PII/privacy, destructive data ops, or prod security controls. |
| **2. Reversibility** | Single-commit `git revert`; zero persistent state change. | Reversible via feature flag or backward-compatible rollback script. | Irreversible or costly to reverse (destructive DDL, ledger/payment mutation, secret rotation, prod data backfill). |
| **3. Blast Radius** | Single module/service in isolated dev environment. | Multiple internal modules or cross-service consumer within staging/test. | Multi-tenant production traffic, external customers, billing/compliance, or org-wide infra. |
| **4. Data Sensitivity** | Synthetic/golden test data or public docs only; zero PII/secrets. | Internal operational metadata or anonymized staging fixtures. | Customer PII, JWT/OAuth credentials, Stripe/PSP tokens, or live production databases. |
| **5. Detectability** | Caught immediately by deterministic unit tests, linter, or compiler. | Requires integration/E2E tests or staging canary observation. | Silent failure mode (auth bypass, cross-tenant leak, billing drift, async race) requiring security/audit inspection. |

### Teclavya Context Examples

- **Low Risk:**
  - Adding unit tests or fixing a typo in `teclavya-web` UI copy with zero API/auth change.
  - Updating `docs/agent-standards/` markdown or `.github` templates.
  - Refactoring a pure helper function in `learning-path` with existing unfiltered Vitest/JUnit coverage.
- **Medium Risk:**
  - Updating `teclavya-web` or `admin-web` multi-step UI workflows with existing API contracts.
  - Adding internal non-breaking helper endpoints in a single service with unit + integration tests.
  - Integrating a new non-PII telemetry event in `teclavya-agent-runtime`.
- **High Risk (Forces Tier C — Human Owner Approval):**
  - **Database Migrations & Cross-Service Contracts:** Any Flyway `V__` schema migration, public API contract change, or `apigatewayserv` routing/rate-limit change.
  - **Multi-Tenant Isolation:** Modifying tenant header propagation (`X-Tenant-ID`), JPA tenant filters, or edge auth.
  - **Payments:** Any change to `billing-service` Stripe webhooks, credit/subscription ledgers, or idempotency keys.
  - **Authentication & Authorization:** Changes to `saas-authentication-system`, JWT signing/validation, RBAC roles, or OAuth2 flows.
  - **Privacy & PII:** Handling learner/user emails, resumes (`resume-builder`), voice/video recordings (`mockInterview`), or prod DB exports.
  - **Production Operations:** Deploying to `release`/`main`/prod, modifying K8s manifests/Nginx/systemd, or running destructive migrations (`DROP`/`TRUNCATE`).

---

## 3. Human Approval Matrix

> **Alignment with [LLM-Agnostic Engineering Standard](./llm-agnostic-engineering-standard.md):** `Low Risk` maps to **Tier A/B** (pre-authorised merge only where repo policy permits; otherwise Human Owner merges), `Medium Risk` requires **Engineering Owner** merge, and `High Risk` maps to **Tier C** (**Named Human Owner** approval & merge). **All tiers** require the identical 2-reviewer verification gate (Confirmatory + Adversarial) before PR creation.

| Lifecycle Action | Low Risk (Tier A/B) | Medium Risk | High Risk (Tier C) | Accountable Human Role | Required Evidence Before Approval |
|---|---|---|---|---|---|
| **Planning & Spec (`P1`/`P2`)** | Agent drafts; auto-proceeds if scoped to approved issue | Engineering Owner approves spec & contract impact | Engineering Owner + Security/Arch Reviewer approve spec & threat model | Engineering Owner (plus Sec/Arch Lead for High) | Frozen `REQ-XX` spec, risk tier, rollback plan, threat/countermeasure check (High) |
| **Code Merge (`feature/* → development`)** | 2 independent reviews (Confirmatory + Adversarial) + green CI; owner or pre-authorised merge | 2 independent reviews + Engineering Owner merge | 2 independent reviews + Security/DBA check + **Named Human Owner merge** | Engineering Owner (never the implementing agent) | Unfiltered test output, >=85% coverage, 2 review artifacts, Pre-Merge DoD `PASS` |
| **Data Migration (Flyway / Schema)** | N/A (all schema migrations are **High Risk**) | N/A (all schema migrations are **High Risk**) | Engineering Owner + DBA/Tech Lead approve | Engineering Owner / DBA Lead | Forward `V__` + compensating `V__` / down-migration SQL tested locally, zero lock/data-loss proof |
| **Release Promotion (`development → release → test`)** | Release Owner approves promotion PR | Release Owner approves promotion PR | Release Owner + Engineering Owner approve | Release Owner | Clean merge, staging/test E2E green, health checks `200 OK` (Staging Sign-Off) |
| **Production Deploy (`release → prod → main`)** | **Human Owner approval required** (no autonomous prod deploy) | **Human Owner approval required** | **Named Production Approver + Security/Ops sign-off** | Production Owner / SRE Lead | Test-env E2E `PASS`, SAST clean, rollback command verified, change ticket |
| **Rollback** | Pre-authorised on health-check failure if 1-commit revert | Release Owner executes/approves | Production Owner + Incident Commander approve | Release Owner / Incident Commander | Failing health/SLO metric, target SHA/tag, post-rollback verification |
| **Incident Response** | Agent may gather read-only logs/status | Human leads; agent proposes diagnostics | **Human Incident Commander owns all containment & prod actions** | Incident Commander | Timeline, blast radius, containment action, follow-up RCA issue |

---

## 4. Exception Handling, Escalation, Stop-Work & Re-Assessment Triggers

### Stop-Work Triggers (Immediate Halt)
An agent MUST halt execution and escalate to the Human Owner when any of the following occurs:
1. Scope expands into a higher risk tier (e.g., a Low-risk UI fix touches auth/tenant headers).
2. A secret, `.env` credential, or customer PII is encountered in context or logs.
3. Three (3) consecutive fix iterations fail to resolve a defect/test failure.
4. A deterministic policy gate, SAST scan, or authorization check fails.
5. An instruction conflicts with `AGENTS.md`, risk controls, or role boundaries.

### Escalation Format (Single Batched Block)
```text
Trigger:                <stop-work or exception reason>
Current Risk Tier:      <Low / Medium / High> → Proposed: <Tier>
Impact / Blast Radius:  <affected service, data, or contract>
Default Recommendation: <safest option + 1-line rationale>
Required Human Action:  <exact approval, decision, or command>
```

### Risk Re-Assessment Triggers
Re-classify risk from scratch before continuing if:
- New files in auth, billing, gateway, or migrations are added to the diff.
- A dependency, external API, or LLM provider boundary changes.
- Test coverage drops below 85% or an E2E/integration check is skipped.
- Production telemetry reveals an unexpected regression after release.

### Exception Policy
- Temporary control waivers require a **named Human Owner** approval recorded in the PR/issue with an **expiry date** and **remediation issue link**.
- Agents may **never** request or grant self-waivers.
