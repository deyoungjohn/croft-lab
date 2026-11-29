# Orchestrator.md — Governance & Decision Log

This document tracks orchestrator topology, handoff rules, and all orchestrator-level decisions for **Croft**.

---

## 1. Orchestrator Topology

| Role | Agent / Environment | Status | Authority |
|---|---|---|---|
| **Cloud Orchestrator** | Antigravity (remote Linux devbox) | **ACTIVE (Sole Orchestrator)** | Push to `main`, merge PRs, manage workspace & CI, coordinate subagents |
| **Local Orchestrator** | Local machine agent (TBD) | **NOT YET ONBOARDED** | Will share orchestrator authority once onboarded (e.g. local Adena/browser testing, local keys/signing, demo recording) |

### Dual-Orchestrator Coordination Protocol (When Both Are Active)
1. **Pull before acting:** Always `git pull --rebase` in both `croft` and `croft-lab` before starting a work block.
2. **Claim ownership of a task/milestone:** Note the active owner in `handoffs/` (or update the status table below) so both orchestrators do not edit the same files concurrently.
3. **Handoff notes:** When transferring work between Cloud and Local orchestrators, write a concise handoff note in `croft-lab/handoffs/YYYY-MM-DD-<topic>.md` covering: current branch/commit, what's verified, exact next steps, and any blockers.
4. **Conflict rule:** Never force-push `main`. If a conflict occurs, rebase or open a short-lived PR.

---

## 2. Decision Log

### DEC-001 — Initial Governance & Repo Split
- **Date:** 2026-11-29
- **Decided by:** User + Cloud Orchestrator
- **Decision:**
  - `deyoungjohn/croft-lab` (private) holds internal agent rules (`AGENTS.md`), orchestrator decisions (`Orchestrator.md`), phased build plan (`BUILD_PLAN.md`), permanent memory (`MEMORY.md`), friction log (`FRICTION_LOG.md`), blueprint, handoffs, and prompts.
  - `deyoungjohn/croft` (public) holds all production Gno code, tests, scripts, agent skill, public docs, and CI.
  - Rule 1 enforced: Only orchestrators push to `main`; all other agents push to branches and open PRs.
  - Cloud Orchestrator operates as sole orchestrator and pushes directly to `main` until Local Orchestrator joins.
- **Status:** Active

### DEC-002 — Toolchain Baseline for Workspace Setup
- **Date:** 2026-11-29
- **Decided by:** Cloud Orchestrator
- **Context:** Onyx RPC (`https://rpc.onyx.testnets.gno.land:443`) reports network `onyx-1`, node version `v1.0.0-rc.0` at block height `1506870+`. Latest `gnolang/gno` release tag is `v1.8.0` (published 2026-11-17).
- **Decision:** Install `gno`, `gnokey`, and `gnodev` from `gnolang/gno` `v1.8.0` into the Cloud Orchestrator devbox, and keep a shallow checkout at `/home/antigravity/gno-src` so `examples/` and docs can be inspected directly for every `VERIFY` item. Verify exact Onyx package compatibility in M0.
- **Status:** Active (pending M0 verification against live Onyx packages)

---

## 3. Pending M0 Decision Gates (From Blueprint §10)

These decisions will be resolved and logged here upon completing M0 Spikes:

| Gate | Question | Decision Rule | Status |
|---|---|---|---|
| **GATE-M0-1** | Can `gnomcp` sessions be path-limited to Croft realms? | If **no** → agent path prints ready-to-sign `gnokey` commands and txlinks only (still demoable). | Pending |
| **GATE-M0-2** | Can host realm store & call third-party `Widget` interface values safely (interrealm v2 §11.3)? | If **no** → third-party widget slots render via `<gno-frame>` embedding `r/<ns2>/dice/v0:widget/<owner>`, preserving tier rules. | Pending |
| **GATE-M0-3** | How long does `gpao` package approval take on Onyx? | If **> 24 hours** → deploy all packages in one batch by **2 Dec** and freeze package paths early. | Pending |
| **GATE-M0-4** | Can `txlink` / `$help` attach `-send` coins for Tip Jar buttons? | If **no** → button opens `$help` with instructions; agent & CLI print `gnokey ... -send 1000000ugnot`. | Pending |
| **GATE-M0-5** | Does `r/sys/names` / `r/sys/namereg` expose a realm-callable ownership check? | Follow verified API for `Claim(cur, handle)`; document in `docs/VERIFY.md`. | Pending |
