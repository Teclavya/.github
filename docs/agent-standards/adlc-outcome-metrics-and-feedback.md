# ADLC Outcome Metrics & Production-Feedback Operating Procedure

- **Version:** `1.0.0`
- **Status:** Draft for Engineering Owner Review
- **Parent Standard:** [Teclavya/.github#3](https://github.com/Teclavya/.github/issues/3) | **Tracks:** [Teclavya/.github#7](https://github.com/Teclavya/.github/issues/7)
- **Related:** [ADLC Maturity Rubric & Risk Matrix](./adlc-maturity-rubric-and-risk-matrix.md) · [ADLC Agent Role Contracts](./adlc-agent-role-contracts.md)

> **Core Principle:** Speed is never treated as the sole success measure. ADLC is evaluated on **quality-adjusted delivery outcomes** (defects, rework, security, human review load, and cost) against a complexity- and risk-matched baseline.

---

## 1. Outcome Metrics Catalog

| Metric | Definition & Calculation | Data Source | Owner | Cadence |
|---|---|---|---|---|
| **Lead / Cycle Time** | Issue opened → PR merged (`development`); coding start → PR ready | GitHub Issues / PR timestamps | Engineering Lead | Weekly / Per Pilot |
| **Human Approval Wait** | Time PR/spec spends awaiting required human gate sign-off | GitHub review request → approval timestamps | Engineering Owner | Weekly |
| **Escaped Defects & CFR** | `Escaped = P0/P1 bugs found within 14d post-merge / merged PRs`; `CFR = failed deploys / total deploys` | GitHub `[SIGNAL]` issues + CI/deploy logs | Release / SRE Owner | Per Release / Monthly |
| **Recovery Time (MTTR)** | Incident detected → service restored / rollback verified | Incident / deploy timestamps | SRE / Ops Owner | Per Incident |
| **Rework & Review Findings** | `PRs with post-review fix commits / total PRs`; review findings per KLOC | `review-*.md` artifacts + Git history | QA / Review Lead | Weekly / Per Pilot |
| **Test Coverage & Seeded Detection** | Unfiltered line/branch coverage (`>=85%`); `% of seeded defects caught` | CI coverage reports + pilot/lab logs | QA Owner | Every PR / Pilot |
| **Cost per Accepted Change** | Total LLM/agent/tool compute spend (including failed/abandoned runs) / count of merged PRs | Agent runtime audit logs | Platform / FinOps Owner | Weekly / Monthly |
| **Human Review Effort** | Median human minutes spent reviewing + approval latency per PR | Reviewer survey / PR review logs | Engineering Owner | Bi-weekly / Per Pilot |

---

## 2. Baseline & Complexity-Adjusted Comparison Method

1. **Establish Pre-ADLC Baseline:** Measure at least 2 weeks (with `≥5` merged PRs per evaluated risk×complexity bucket) of conventional SDLC / Level 2 AI-Assisted work before comparing Level 3–5 agentic workflows.
2. **Stratify by Risk & Complexity:** Compare changes only within the same bucket:
   - **Risk Tier:** `Low` vs `Medium` vs `High` (per [`adlc-maturity-rubric-and-risk-matrix.md`](./adlc-maturity-rubric-and-risk-matrix.md)).
   - **Complexity Band:** `Small` (1–2 files, no schema/API change), `Medium` (multi-file or new endpoint), `Large` (cross-service or migration).
3. **Balanced Scorecard Rule:** A workflow is **not** considered improved if cycle time drops while escaped defects, rework rate, or human review burden increases.

---

## 3. Production-Signal-to-Intent Operating Procedure

```text
Telemetry / Alert / User Report
  │
  ▼
1. Verify Signal (SRE / Ops Owner or Release Agent read-only check)
  │  ├─ False positive / transient noise → Log & close (do NOT create engineering work)
  │  └─ Verified regression / SLO breach / recurring friction
  ▼
2. Trace Origin
  │  └─ Link to originating PR #, release tag, or commit SHA
  ▼
3. Create Follow-Up Issue
  │  └─ Use `.github/ISSUE_TEMPLATE/adlc-production-signal.md`
  │  └─ Classify risk tier & assign accountable human owner
  ▼
4. Feed Next ADLC Cycle (Intent → Spec → Plan → Code+Tests → Review)
```

---

## 4. Privacy-Safe Logging & Retention

- **No PII or Secrets in Metrics/Logs:** Strip user emails, tokens, payment IDs, and raw request payloads before writing audit or telemetry records. Use opaque `task_id`, keyed/salted `tenant_hash`, and `commit_sha`.
- **Retention Windows:**
  - Agent execution audit logs & tool traces: **90 days** (or per compliance policy for High-risk financial/auth changes).
  - Aggregated delivery metrics (cycle time, CFR, cost/change): **12 months** for trend comparison.
  - Review artifacts (`review-*.md`) in Git: permanent with repository history.

---

## 5. ADLC Pilot Report Template

```markdown
# ADLC Pilot Report: `<Pilot Name / Issue #>`

- **Date Range:** `<YYYY-MM-DD> to <YYYY-MM-DD>` | **Owner:** `@<handle>`
- **Scope & Risk Tier:** `<Low|Medium|High>` | **ADLC Level Tested:** `<Level 3|4|5>`

## 1. Results vs. Baseline (Matched Complexity & Risk)
| Metric | Baseline (SDLC / L2) | Pilot (ADLC) | Delta | Notes |
|---|---|---|---|---|
| Cycle Time | | | | |
| Human Approval Wait | | | | |
| Human Review Effort | | | | |
| Rework / Review Findings | | | | |
| Coverage / Seeded Defects Caught | | | | |
| Cost per Accepted Change | | | | |
| Escaped Defects & CFR | | | | |
| Recovery Time (MTTR) | | | | |

## 2. Limitations & Observed Failure Modes
- <!-- e.g., flaky test retries, context truncation, false-positive review findings -->

## 3. Autonomy Recommendation
- **Decision:** `Hold at Current Level` | `Expand to <Scope>` | `Rollback to <Level>`
- **Rationale & Required Guardrails:**
```
