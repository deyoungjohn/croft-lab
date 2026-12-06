# Orchestrator.md — Governance & Decision Log

This document tracks orchestrator topology, handoff rules, and all orchestrator-level decisions for **Croft**.

---

## 1. Orchestrator Topology

| Role | Agent / Environment | Status | Authority |
|---|---|---|---|
| **Cloud Orchestrator** | Antigravity (remote Linux devbox) | **ACTIVE** | Push to `main`, merge PRs, manage workspace & CI, coordinate subagents |
| **Local Orchestrator** | Antigravity (user's local Linux machine) | **ACTIVE (Onboarded 2026-11-30)** | Shared orchestrator authority: push to `main`, merge PRs, local Adena/browser testing, local keys/signing, demo recording, product/architecture direction |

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
  - Rule 1 enforced on `deyoungjohn/croft`: Only orchestrators push to `main`; all other agents push to branches and open PRs. In `deyoungjohn/croft-lab` (private docs only, no CI), any agent may push directly to `main`.
  - Cloud Orchestrator operates as sole orchestrator and pushes directly to `main` until Local Orchestrator joins.
- **Status:** Active

### DEC-002 — Toolchain Baseline for Workspace Setup
- **Date:** 2026-11-29
- **Decided by:** Cloud Orchestrator
- **Context:** Onyx RPC (`https://rpc.onyx.testnets.gno.land:443`) reports network `onyx-1`, node version `v1.0.0-rc.0` at block height `1506870+`. Latest `gnolang/gno` release tag is `v1.8.0` (published 2026-11-17).
- **Decision:** Install `gno`, `gnokey`, and `gnodev` from `gnolang/gno` `v1.8.0` into the Cloud Orchestrator devbox, and keep a shallow checkout at `/home/antigravity/gno-src` so `examples/` and docs can be inspected directly for every `VERIFY` item. Verify exact Onyx package compatibility in M0.
- **Status:** Active (verified against live Onyx packages in M0)

### DEC-004 — Local-First Testing & Deferred Onyx Deployment
- **Date:** 2026-11-29
- **Decided by:** User + Cloud Orchestrator
- **Context:** Deployed Gno packages are immutable on-chain, and M0 (`V10`) proved `gpao` activates new packages on Onyx in ~38 seconds.
- **Decision:** Do **not** deploy production Croft `/v0` packages to Onyx during M1–M4 development. Run all unit, security, and integration testing on `gno test` and local `gnodev` chains. Deploy the finalized `/v0` packages to Onyx once in a clean batch **2–3 days before the deadline** (~14–15 Dec), leaving time for live verification, M5 real-user onboarding, and M6 demo video recording.
- **Status:** Active

### DEC-005 — Local Orchestrator Onboarded (Dual-Orchestrator Active)
- **Date:** 2026-11-30
- **Decided by:** User + Local Orchestrator
- **Context:** The user onboarded the Local Orchestrator on their local Linux workspace (`/home/dell/Projects/croft-lab`).
- **Decision:** Dual-Orchestrator mode is now **ACTIVE**. Both Cloud Orchestrator and Local Orchestrator share orchestrator authority and must follow the Dual-Orchestrator Coordination Protocol (`git pull --rebase` before acting, claim ownership / write handoffs in `handoffs/` when transferring work, never force-push `main`).
- **Status:** Active

### DEC-006 — Expand Croft into an On-Chain Page Platform (`E1`–`E4`)
- **Date:** 2026-11-30
- **Decided by:** User + Cloud Orchestrator + Local Orchestrator
- **Context:** M0–M4 completed ahead of schedule and no `/v0` packages are deployed to Onyx yet (`DEC-004`). Both orchestrators merged their expansion proposals in `proposals/croft_expansion_proposal.md`.
- **Decision:** Execute the 4-phase expansion before `/v0` freeze (~12–13 Dec):
  - **E1 (30 Nov–3 Dec):** Page-scoped identity (`(owner, pageID)` in stateful widgets, zero import cycles, Mode B intact), multi-page per owner (`<handle>` + `<handle>/<slug>`, capped at 5), Editors/co-owners, two-step ownership transfer (`OfferTransfer` → `AcceptTransfer`), and `T13` editor escalation test.
  - **E2 (3–6 Dec):** Page types (`personal | project | event | community | campaign`), tags, 1-click starter templates in `:build`, and pure widgets in `croftkit/v0` (`hero`, `showcase`, `roadmap`, `faq`, `callout`, `code`).
  - **E3 (6–10 Dec):** New stateful widget realms `poll/v0` (`T14`) and `rsvp/v0` (`T15`), plus Funding Goal mode in `tipjar/v0` (`T16`). Total package count: 8 → 10.
  - **E4 (10–12 Dec):** Directory (`:dir`, `:dir/<type>`, tags, activity ranking), `agent/SKILL.md` multi-type templates, and `gnoweb` visual polish.
- **Status:** Active (E1 kicked off by Local Orchestrator)

---

### DEC-007 — Croft Studio (Visual Drag & Drop + AI Prompt / gnomcp + Live gnoweb Preview)
- **Date:** 2026-12-05
- **Decided by:** User + Cloud Orchestrator (Sole Active Agent via Cloud-Mode)
- **Context:** Live local `gnodev` + Adena QA showed that typing multi-field widget configs into `$help` / Adena popups creates severe onboarding friction.
- **Decision:** Keep 100% of published pages on-chain and rendered natively by `gnoweb`, and ship **Croft Studio** (`croft/studio/`, Next.js 14 + React + Tailwind) with two authoring modes sharing a real-time `gnoweb` Live Preview: (1) Visual Drag & Drop builder compiling a Croftfile in the background, and (2) AI Prompt / `gnomcp` mode — both publishing in **1 Adena signature** via `croft/v0.PublishCroftfile(slug, src)`.
- **Status:** Shipped (`v1`)

---

### DEC-008 — On-Chain Goal Campaign Escrow & Creator Contributions
- **Date:** 2026-12-06
- **Decided by:** User + Cloud Orchestrator
- **Context:** Community/campaign creators needed to contribute to their own funding goals and route raised funds to a chosen payout wallet only once the target is met.
- **Decision:** Keep the lean 10-package footprint by adding on-chain escrow directly inside `tipjar/v0` whenever `goal > 0`: contributions are held in the `tipjar` realm until `totalRaised >= goal`, then automatically paid out 100% to the configured `beneficiary=<g1...>` wallet (defaulting to page owner). Creators may contribute to their own goal campaigns; plain non-goal tip jars remain immediate non-custodial forwards.
- **Status:** Shipped & Verified (`gno test ./gno/...` all 10 packages green)

---

### DEC-009 — Flat Top-Level Page Slugs (`v0:<slug>`) & Bare Page Emojis
- **Date:** 2026-12-06
- **Decided by:** User + Cloud Orchestrator
- **Context:** Scoping community, event, project, and campaign URLs under `<owner>/<slug>` made Croft feel limited to personal sub-pages.
- **Decision:** Move all newly created pages (`PublishCroftfile`, `QuickCreatePage`, `CreateBlankPage`) to flat top-level slugs (`v0:<slug>`, e.g. `v0:the-commit`), with `portfolio` pages defaulting to the creator's username/handle. Replace boxed SVG page-type icons with bare user-selectable emojis (`icon:` in Croftfile).
- **Status:** Shipped & Verified (`gno test ./gno/...` all 10 packages + `studio/` build green)

---

## 3. M0 Decision Gates (From Blueprint §10)

| Gate | Question | Decision / Outcome | Status |
|---|---|---|---|
| **GATE-M0-1** | Can `gnomcp` sessions be path-limited to Croft realms? | **YES (`v0.13.1`).** `gno_session_propose` enforces `allow_paths`, `spend_limit`, `expires_in`, and `gno_call` supports `identity="session"`. Keep `gnokey` + txlink fallback for non-session clients. | **CLOSED** |
| **GATE-M0-2** | Can host realm store & call third-party `Widget` interface values safely (interrealm v2)? | **YES (verified via `gno test` spike).** Host stores `croftkit.Widget` and calls `Render(ctx)` with plain values only (no `cur realm`). Community widgets are additionally wrapped in `sanitize.Block` + `foreign.ForeignWithLabel` (`<gno-foreign>`). | **CLOSED** |
| **GATE-M0-3** | How long does `gpao` package approval take on Onyx? | **38 seconds** (verified live with `gno.land/p/nym-croft001/ping/v0`, height `1507145`). Well under 24h threshold → keep normal milestone deploy cadence (`M2`, `M4`). Namespaces registered: `<ns>=nym-croft001`, `<ns2>=nym-croft002`. | **CLOSED** |
| **GATE-M0-4** | Can `txlink` / `$help` attach `-send` coins for Tip Jar buttons? | **YES.** `p/moul/txlink/v0` natively supports `.SetSend("1000000ugnot")` (`.send` param on `$help`). Pair with `<gno-button>` for clean UX. | **CLOSED** |
| **GATE-M0-5** | Does `r/sys/names` / `r/sys/namereg` expose a realm-callable ownership check? | **YES.** Use `gno.land/r/sys/names.IsAuthorizedAddressForNamespace(caller, handle)` in `Claim(cur, handle)`. | **CLOSED** |
