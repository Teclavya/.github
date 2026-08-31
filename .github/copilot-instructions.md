# Universal AI Agent Token Discipline & Anti-Duplicate Execution Standard

_Single Source of Truth (SSOT) across all AI Agents: Antigravity, Claude Code, OpenCode, Copilot, Cursor, Gemini CLI_

---

## 1. Core Principles: Anti-Duplicate Work & Durable Memory

1. **Inspect Before Action**: Before executing any code, task, or build step, inspect `specs/<feature>/FEATURE.md`, `.ai/CURRENT_TASK.md`, `.ai/DECISIONS.md`, or `git log` to verify existing progress. Never re-derive or re-implement work already completed.
2. **Durable State Standard**: Every feature maintains `specs/<feature>/FEATURE.md` on its feature branch. When starting or resuming, read state from disk (`FEATURE.md` + `git log`), not by re-reading long chat history.
3. **Collision Avoidance**: Check `.coordination/locks.md` (if present) before modifying shared files across concurrent sessions.
4. **Single-Task Focus**: Work on one focused unit per session. Complete the unit, commit clean code, update `FEATURE.md`, and present a single pasteable resume prompt.

---

## 2. Token Discipline & Context Optimization

1. **Context Starvation for Main Thread**: Main orchestrator agents must keep context lean. Never dump large source files into main transcript. Delegate heavy file reads, grep searches, and test output collection to subagents that return structured summaries.
2. **No Idle Polling**: Never run background `sleep` loops, polling timers, or repeated `status` checks. Launch background tasks/subagents and stop. The system automatically resumes execution when notifications arrive.
3. **Prompt Caching**: Set `cache_control: "ephemeral"` on stable system prompts.
4. **Model Tier Routing Matrix**:
   - **Fast / Light Tier** (Haiku / Flash-Lite / Fast): Searches, file discovery, grep, log parsing, mechanical tasks.
   - **Standard Tier** (Sonnet / Pro / Standard): Orchestration, feature coding, unit testing, debugging, DoD auditing.
   - **Frontier / Deep Tier** (Opus / High-Reasoning): Complex architectural decisions, security boundaries (JWT/crypto/RBAC), database migrations, and escalated 2-reviewer gate.

---

## 3. SDLC Pipeline & Definition of Done (DoD)

1. **7-Stage SDLC Pipeline**: Grooming $\rightarrow$ Phase 0 Feasibility $\rightarrow$ Phase 1 Requirements $\rightarrow$ Phase 2 Architecture $\rightarrow$ Phase 3a LLD $\rightarrow$ Phase 3b Implementation $\rightarrow$ Phase 4 QA & Audit.
2. **Mandatory Contract Impact Analysis**: Always execute Contract Impact Analysis before altering APIs, endpoints, proto schemas, or database tables.
3. **2-Reviewer Gate**:
   - **Reviewer 1 (Architecture/Security)**: Verifies contract alignment, RBAC, and double-blind isolation.
   - **Reviewer 2 (Adversarial Refutation)**: Actively hunts for edge cases and regressions outside the diff.
4. **"Complete, Not Deployed" Model**:
   - **DoD PASS Verdict** = Implemented + 2-Reviewer Gate Cleared + Independent `dod-audit` PASS + Staging Verification Sign-Off.
   - Production deployment is tracked separately as an operational/business decision.

---

## 4. Universal Cross-Tool Configuration Reference

- **Claude Code**: `~/.claude/CLAUDE.md` and repository `CLAUDE.md`
- **Antigravity / Gemini**: `~/.gemini/config/rules/universal-agent-rules.md`
- **GitHub Copilot**: `.github/copilot-instructions.md`
- **OpenCode & Cursor**: `AGENTS.md` / `.cursorrules` / `CONVENTIONS.md`
