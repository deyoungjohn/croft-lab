# MEMORY.md — Croft Permanent Agent Memory

This is the shared, persistent log of project state, build decisions, changes, updates, and fixes for **Croft**. Every agent should read this at session start and append updates after completing meaningful work.

---

## 1. Current Project Snapshot

- **Project:** Croft — On-chain personal homepages with untrusted third-party widgets on Gno.land (Gnome Tavern Hackathon)
- **Deadline:** 18 Dec 2026, 01:00 UTC (target submission: 17 Dec 2026)
- **Current Phase:** Phase 0 (Workspace & Governance Setup) → Next: Phase 1 (M0 Spikes & VERIFY)
- **Active Orchestrator:** Cloud Orchestrator (Antigravity); Local Orchestrator not yet onboarded
- **Public Code Repo:** `deyoungjohn/croft` (`/home/antigravity/deyoungjohn/croft`)
- **Private Lab Repo:** `deyoungjohn/croft-lab` (`/home/antigravity/deyoungjohn/croft-lab`)
- **Target Testnet:** Onyx (`onyx-1`)
  - RPC: `https://rpc.onyx.testnets.gno.land:443` (verified reachable 2026-11-29; node version `v1.0.0-rc.0`, block height `1506870+`)
  - Faucet: `https://faucet.gno.land`
- **Registered Namespaces:** `<ns>` = *TBD in M0*, `<ns2>` (third-party demo) = *TBD in M0*
- **Gno Toolchain:** `gnolang/gno` `v1.8.0` (published 2026-11-17) installed in Cloud Orchestrator devbox; source at `/home/antigravity/gno-src`

---

## 2. Crucial Build Decisions

| ID | Date | Decision | Rationale |
|---|---|---|---|
| DEC-001 | 2026-11-29 | Dual-repo split (`croft-lab` private, `croft` public) + Orchestrator-only `main` push | Keeps internal coordination/prompts private and enforces PR review discipline once worker agents join. |
| DEC-002 | 2026-11-29 | Install `gnolang/gno` `v1.8.0` (`gno`, `gnokey`, `gnodev`) + shallow source checkout | Matches latest release for local testing and provides `examples/` for mandatory `VERIFY` checks. |

*(See `Orchestrator.md` for full governance details and pending M0 decision gates.)*

---

## 3. Deployment Registry (Onyx `onyx-1`)

| Package / Realm | Path | Version | Deployed Height / Tx | gpao Status |
|---|---|---|---|---|
| `croftkit` | `gno.land/p/<ns>/croftkit/v0` | v0 | *Not deployed* | Pending |
| `croft` (host) | `gno.land/r/<ns>/croft/v0` | v0 | *Not deployed* | Pending |
| `guestbook` | `gno.land/r/<ns>/guestbook/v0` | v0 | *Not deployed* | Pending |
| `tipjar` | `gno.land/r/<ns>/tipjar/v0` | v0 | *Not deployed* | Pending |
| `feed` | `gno.land/r/<ns>/feed/v0` | v0 | *Not deployed* | Pending |
| `home` (Mode B) | `gno.land/r/<ns>/home/v0` | v0 | *Not deployed* | Pending |
| `dice` (3rd-party) | `gno.land/r/<ns2>/dice/v0` | v0 | *Not deployed* | Pending |

---

## 4. Open Questions / Active Blockers

All 7 open questions from Blueprint §14 are tracked in `croft/docs/VERIFY.md` for M0 Spikes:
1. `r/sys/names` / `r/sys/namereg` realm-callable ownership check
2. `txlink` / `$help` `-send` coin attachment support
3. Interrealm v2 third-party `Widget` interface storage & canonical-type check (§11.3)
4. Storage-deposit payer semantics for realm writes in user transactions
5. `gnomcp` session fields (path allowlist, spend cap, expiry)
6. `gpao` approval latency on Onyx & version re-approval rules
7. Block height / time source availability for guestbook rate limits

---

## 5. Chronological Change Log

### 2026-11-29 — Workspace & Governance Bootstrap (Cloud Orchestrator)
- Read `croft_architecture_blueprint.md` (543 lines, M0–M6 plan, §8 security model T1–T12).
- Verified Onyx RPC reachability (`onyx-1`, `v1.0.0-rc.0`, block height `1506870+`).
- Created lab governance and tracking files in `croft-lab`: `AGENTS.md`, `Orchestrator.md`, `BUILD_PLAN.md`, `MEMORY.md`, `FRICTION_LOG.md`, plus `handoffs/` and `prompts/` directories.
- Scaffolded `deyoungjohn/croft` repo layout matching Blueprint §3 (`gno/`, `agent/`, `scripts/`, `docs/VERIFY.md`, `.github/workflows/`, `README.md`, `LICENSE` Apache-2.0, `.gitignore`).
- Installed Gno toolchain (`gno`, `gnokey`, `gnodev` from `gnolang/gno` `v1.8.0`) in Cloud Orchestrator devbox.
