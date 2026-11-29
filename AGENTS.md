# AGENTS.md — Hard Rules for Croft Agents

This file defines non-negotiable rules for every AI agent working on **Croft**. Every agent MUST read `AGENTS.md`, `Orchestrator.md`, `BUILD_PLAN.md`, `MEMORY.md`, and `FRICTION_LOG.md` before starting work.

---

## 1. Git & Branching Rules (Hard Rules)

1. **Rule 1 — Orchestrator-Only `main` Push (Public Code Repo):**
   - In **`deyoungjohn/croft`** (public production code repo), **only an Orchestrator may push directly to `main`**.
   - All other agents (feature, test, research, or specialist agents) working on `deyoungjohn/croft` **MUST** create a dedicated branch (e.g. `feat/<topic>`, `fix/<topic>`, `spike/<topic>`, `docs/<topic>`), push to that branch, and open a Pull Request to be reviewed and merged by an Orchestrator.
   - In **`deyoungjohn/croft-lab`** (private docs repo, no CI), any agent may push directly to `main` (e.g. updating `MEMORY.md`, `FRICTION_LOG.md`, handoffs, or prompts). Always `git pull --rebase` before pushing.
   - Never force-push `main`. Never rewrite published history on `main` in either repo.

2. **Dual-Orchestrator Model:**
   - Croft is governed by two orchestrators:
     - **Cloud Orchestrator** (remote devbox / Antigravity) — **ACTIVE**
     - **Local Orchestrator** (user's local machine) — **PENDING ONBOARDING**
   - Until the Local Orchestrator is onboarded, the Cloud Orchestrator is the sole active orchestrator and may push to `main`.
   - Once both orchestrators are active, they must follow the handoff protocol in [`Orchestrator.md`](Orchestrator.md) before pushing to `main` to prevent conflicting writes.

---

## 2. Repository Boundaries

| Repository | Visibility | Purpose | What Belongs Here |
|---|---|---|---|
| `deyoungjohn/croft-lab` | **Private** | Internal workspace & coordination | `AGENTS.md`, `Orchestrator.md`, `BUILD_PLAN.md`, `MEMORY.md`, `FRICTION_LOG.md`, `croft_architecture_blueprint.md`, `handoffs/`, `prompts/` |
| `deyoungjohn/croft` | **Public** | Production codebase & public docs | `gno/` packages & realms, `agent/SKILL.md`, `agent/examples/`, `agent/templates/`, `scripts/`, `docs/` (`ARCHITECTURE.md`, `SECURITY.md`, `VERIFY.md`, `DEMO.md`, `METRICS.md`), `.github/workflows/`, `README.md`, `LICENSE` |

- **Never leak private lab materials** (prompts, internal handoffs, strategy notes, private keys, or team wallet secrets) into `deyoungjohn/croft`.
- **Never commit production Gno code** into `deyoungjohn/croft-lab`.

---

## 3. Gno & Engineering Rules

1. **VERIFY Before Coding:**
   - **Never invent a Gno API.** Before writing code that uses any Gno stdlib, `p/` package, `r/sys/` realm, interrealm v2 syntax, banker API, `txlink`, `<gno-button>`, `<gno-frame>`, or `gnomcp` tool, verify it against the actual Gno source (`examples/` and docs at the release Onyx runs) and record the finding in `croft/docs/VERIFY.md`.
   - If a verified API differs from a sketch in the blueprint, follow the verified API and document the deviation in `croft/docs/VERIFY.md` and `croft-lab/MEMORY.md`.

2. **Package & Import Discipline:**
   - Keep package count minimal and version every path (`/v0`) because Gno packages are immutable and require `gpao` approval.
   - **Local-First Testing — No Early Onyx Deploys:** Never deploy production Croft `/v0` packages to Onyx until full local testing (`gno test` + local `gnodev` e2e) is complete. Because deployed Gno packages are immutable (and `gpao` activates in ~38s), all development and testing runs against `gno test` and local `gnodev` chains; Onyx deployment happens once in a clean batch ~2–3 days before the deadline (~14–15 Dec).
   - **No import cycles:** Stateful widget realms (`guestbook`, `tipjar`, `feed`) **NEVER** import the host realm (`r/<ns>/croft/v0`). The host imports widget adapters; widgets key state by owner `address`.

3. **Security Invariants (Non-Negotiable):**
   - Every write function enforces caller identity and ownership (`caller == page.Owner` where required).
   - User-only write functions reject realm callers; `RegisterKind` *requires* a realm caller.
   - The host **never** passes a `realm` handle (`cur`) to a widget.
   - All user-supplied text and all community-widget output must be sanitized against `<gno-button>`, txlink, and raw HTML forgery, and truncated to the tier byte budget.
   - Links allow `https://` only (`javascript:` and `data:` are rejected) and display the domain alongside link text.
   - `tipjar` is strictly non-custodial: forwarded in the same transaction, zero balance retained.
   - `guestbook` uses the Retract (signer refund) / Hide (no delete, no refund) / Purge (delayed owner cleanup) split to respect storage deposits.
   - Never commit `gno/thirdparty/evil/v0` to any deployment script; it is a test-only hostile fixture.

4. **Testing Gate:**
   - `gno test ./gno/...` must pass cleanly before merging any PR or pushing code changes to `main`.
   - Every threat in Blueprint §8.1 (`T1`–`T12`) must have its corresponding test (`T12` manual + skill test).

5. **Branding & Licensing:**
   - Project name is **Croft** (no "Gno" prefix; no implied official Gno.land branding).
   - Public repo license is **Apache-2.0**; credit all imported packages.

---

## 4. Secrets & Safety

- **Never** commit private keys, seed phrases, mnemonics, session tokens, or API keys to either repository.
- **Never** print or log secret material in Croftfiles, on-chain posts, PR descriptions, or lab docs.
- Team wallets used for seeding must be clearly separated from external user metrics (`admins`/`team` exclusion list).

---

## 5. Logging & Memory Discipline

Every agent (and especially the Orchestrator) must keep the lab logs current:

- **`Orchestrator.md`**: Record every orchestrator-level decision (architecture trade-offs, M0 decision-rule triggers, scope changes, PR merge decisions, dual-orchestrator handoffs).
- **`MEMORY.md`**: Record every meaningful change, milestone update, deployed package path, and build decision. This is the permanent shared memory across sessions and agents.
- **`FRICTION_LOG.md`**: Record every bug, wrong assumption, Gno/Onyx quirk, or tooling snag, along with its root cause and verified fix, so no agent hits the same wall twice.
