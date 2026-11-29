# Croft — Phased Build Plan

Derived from [`croft_architecture_blueprint.md`](croft_architecture_blueprint.md).
- **Target Network:** Gno.land Testnet **Onyx** (`onyx-1`, RPC `https://rpc.onyx.testnets.gno.land:443`, faucet `https://faucet.gno.land`)
- **Hard Deadline:** 18 Dec 2026, 01:00 UTC (DoraHacks Gnome Tavern Hackathon)
- **Target Submission:** 17 Dec 2026 (keep 17 Dec as fix-only buffer; **no new features after 15 Dec**)

---

## Critical Path Summary

```
Phase 0 (Setup)
   └─▶ M0 Spikes (28–29 Nov) ──[namespace + gpao latency + API VERIFY]──┐
         ├─▶ M1 Kit + Host (30 Nov–3 Dec)                               │
         │     └─▶ M2 Stateful Widgets (4–7 Dec) ──[Onyx deploy #1]     │ (if gpao > 24h:
         │           └─▶ M3 Builder + Plugins (8–10 Dec)                │  batch deploy by 2 Dec)
         │                 └─▶ M4 Agent + Composability (11–12 Dec) ◄───┘
         │                       └─▶ M5 Real Users (13–15 Dec)
         │                             └─▶ M6 Ship (16–17 Dec)
```

---

## Phase 0 — Workspace & Governance Setup (29 Nov)
**Goal:** Establish dual-repo governance, local Gno toolchain, and clean `croft` scaffold.

- [x] Read blueprint (`croft_architecture_blueprint.md`)
- [x] Create lab governance docs in `croft-lab`: `AGENTS.md`, `Orchestrator.md`, `BUILD_PLAN.md`, `MEMORY.md`, `FRICTION_LOG.md`, `handoffs/`, `prompts/`
- [x] Install Gno toolchain (`gno`, `gnokey`, `gnodev`) + `gnolang/gno` `v1.8.0` source checkout for `VERIFY`
- [x] Scaffold `deyoungjohn/croft` directory tree (`gno/`, `agent/`, `scripts/`, `docs/`, `.github/workflows/`, `README.md`, `LICENSE`, `docs/VERIFY.md`)
- [x] Push initial setup commits to `main` in both repos

**Exit Criteria:** Both repos initialized and pushed; `gno version`, `gnokey version`, `gnodev` working in devbox.

---

## Phase 1 (M0) — Spikes & API Verification (28–29 Nov)
**Goal:** Eliminate every unknown before writing production code. Record all findings in `croft/docs/VERIFY.md` and log triggered decision rules in `Orchestrator.md`.

### Tasks
1. **Namespace & Onyx Setup (M0-a):**
   - Verify `r/sys/names` / `r/sys/namereg` registration rules and namespace format on Onyx.
   - Register `<ns>` (and a second namespace `<ns2>` for third-party widget demo) on Onyx using faucet-funded keys (note: keep keys outside git!).
2. **gpao Approval Latency Test (M0-b):**
   - Deploy a trivial test package to Onyx and measure `gpao` approval time.
   - Verify whether new version paths (`/v1`) require separate approval.
3. **gnomcp Session Spike (M0-c):**
   - Inspect current `gnoverse/gno-mcp` release: exact tool names (`render`, `eval`, `call`, session tools) and session-scoping fields (path allowlist, spend cap, expiry).
   - Attempt a path-scoped session call on Onyx.
4. **txlink & gnoweb v1.7+ Spike (M0-d):**
   - Verify `p/moul/txlink` (or current path) support for prefilled args + empty free-text args.
   - Verify `$help` form rendering and whether `-send` coins can be attached via txlink/`$help`.
   - Compare `<gno-button>` vs txlink markdown links for builder UX.
5. **Interrealm v2 & Stdlib Spike (M0-e):**
   - Verify exact crossing syntax (`cur realm`, `cross`, caller extraction, user-vs-realm caller check).
   - Verify whether a host realm can store & call a third-party `Widget` interface value safely and what canonical-type check (§11.3) requires.
   - Verify `p/nt/markdown/sanitize/v0` (or current sanitize path + functions).
   - Verify `avl`, `ufmt`, `banker` (`OriginSend`, `NewBanker(BankerTypeRealmSend)`), block height/time source, storage-deposit payer semantics, and `testing` helpers.

### Decision Rules
- `gnomcp` sessions cannot be path-limited → Agent path prints `gnokey` commands + txlinks only.
- Third-party interface storage not supported/safe → Third-party widgets use `<gno-frame>` embedding `r/<ns2>/dice/v0:widget/<owner>`.
- `gpao` takes > 24 hours → Batch-deploy all packages by 2 Dec and freeze paths early.

**Exit Criteria:** All 7 open questions (§14) and all `VERIFY` tags resolved in `croft/docs/VERIFY.md`; M0 decision gates closed in `Orchestrator.md`.

---

## Phase 2 (M1) — Pure Library (`croftkit`) + Core Host Realm (30 Nov–3 Dec)
**Goal:** A page created from a Croftfile renders cleanly on `gnodev`, with full unit tests and CI green.

### Deliverables (`croft/`)
1. **`gno/p/croftkit/v0/`** (pure library, zero state):
   - `widget.gno`: `Widget` interface, `RenderCtx`, `Budget`
   - `croftfile.gno`: `Spec`, `Slot`, `Parse(src)`, `Format(s)` enforcing all limits (≤4 KB file, ≤80 char title, ≤12 slots, ≤512 B slot cfg, ≤8 `https://` links, printable chars only)
   - `safe.gno`: sanitization helpers wrapping verified sanitize package (escaping `<gno-button>`, txlink, raw HTML)
   - `theme.gno`: `ember`, `oak`, `moss` palettes
   - `links.gno` & `bio.gno`: pure core widgets
   - Comprehensive unit tests (`*_test.gno`): golden valid/invalid Croftfiles, boundary tests (`N` and `N+1`), `Parse(Format(s)) == s` round-trip, unicode/control-char fuzz table, forgery corpus
2. **`gno/r/croft/v0/`** (host realm MVP):
   - State: `pages`, `byOwner`, `kinds`, `admins`
   - Write functions: `Claim`, `ApplyCroftfile`, `SetTitle`, `SetTheme`, `AddSlot`, `RemoveSlot`, `MoveSlot`, `SetHidden`
   - Read functions: `Validate(src)`, `Catalog()`, `PageOf(owner)`, `Croftfile(handle)`
   - Render routes: `""` (landing), `<handle>`, `source:<handle>`
   - Page render pipeline (header, slot loop, budget enforcement, tier sanitization, footer)
3. **CI:** `.github/workflows/test.yml` running `gno test ./gno/...`

**Security Tests Covered:** `T1` (`TestEditByStrangerPanics`), `T2` (`TestRealmCallerRejected`), `T4` (`TestLinkSchemeRejected`), `T11` (`TestClaimRequiresNamespace`).

**Exit Criteria:** Page created from Croftfile renders on `gnodev`; `gno test ./gno/...` green locally and in GitHub Actions.

---

## Phase 3 (M2) — Stateful Widget Realms (4–7 Dec)
**Goal:** Interactive stateful widgets live, tested, and deployed to Onyx.

### Deliverables (`croft/`)
1. **`gno/r/guestbook/v0/`**:
   - `Sign(cur, owner, msg)` (non-owner only, ≤280 B, sanitized, per-signer per-owner rate limit ~1 day of blocks)
   - `Retract(cur, owner, seq)` (signer deletes, receives storage-deposit refund)
   - `Hide(cur, seq, bool)` (owner hides without deleting/taking refund)
   - `Purge(cur, seq)` (owner deletes hidden entry only after delay)
   - Adapter implementing `croftkit.Widget` (last 10 visible entries + Sign txlink)
2. **`gno/r/tipjar/v0/`**:
   - `Tip(cur, owner, note)` (non-owner only, `ugnot` only, min 0.1 GNOT, forwards 100% immediately, zero balance retained, note ≤80 B)
   - Config `amounts=1,5` (1–3 presets, 0.1–100 GNOT)
   - Adapter rendering total received, top 5 tippers, latest 5 notes, tip buttons/instructions
3. **`gno/r/feed/v0/`**:
   - `Post(cur, text)` (≤280 B, keeps last 50 posts, older deleted with refund to poster)
   - Adapter rendering latest 5 posts newest-first
4. **Host wiring:** Register `guestbook`, `tipjar`, `feed` adapters as `core` kinds in `r/<ns>/croft/v0` (zero import cycles — widgets never import host).
5. **Deployment scripts:** `scripts/deploy.sh` for Onyx batch deployment.

**Security Tests Covered:** `T3` (`TestGuestbookButtonForgeryEscaped`), `T8` (`TestSignRateLimited`), `T9` (`TestTipForwardsAndHoldsNothing`), `T10` (`TestHideKeepsEntry`, `TestPurgeDelay`).

**Exit Criteria:** Security tests T1–T4 and T8–T10 green; `croftkit`, `croft`, `guestbook`, `tipjar`, `feed` verified end-to-end on local `gnodev`. *(Per `DEC-004`, Onyx deployment is deferred until all code & tests are finalized, ~2–3 days before the deadline.)*

---

## Phase 4 (M3) — Browser Builder, Plugin System & Metrics (8–10 Dec)
**Goal:** First-class browser builder (<90s onboarding), untrusted third-party plugin security model, and real retention metrics.

### Deliverables (`croft/`)
1. **Browser Builder & Owner UI (`r/<ns>/croft/v0`):**
   - `Render("build")`: Step-by-step txlink/`<gno-button>` flow (Claim → Title & Theme → Add Widgets → Apply Croftfile)
   - `Render("edit:<handle>")`: Reorder (↑/↓), remove slot, hide/unhide controls
   - `Render("catalog")`: All widget kinds, trust tiers, cfg hints, and import snippets
2. **Third-Party Plugin System:**
   - `RegisterKind(cur, w)` (realm caller required, namespace prefix check, canonical-type check or `<gno-frame>` per GATE-M0-2, `Describe()` ≤120 B, starts at `community`)
   - `SetTier(cur, kind, tier)` and `Disable(cur, kind, bool)` (admin-gated kill switch & curation)
   - Per-tier output pipeline (`core` 4 KB / `verified` 2 KB / `community` 1 KB quoted & stripped)
3. **Hostile Test Fixture (`gno/thirdparty/evil/v0` — test-only, never deployed):**
   - Attempts state mutation, `<gno-button>` forgery, budget overflow, and kind spoofing.
4. **On-Chain Metrics (`Render("metrics")` + landing page summary):**
   - Track `Pages`, `VisiblePages`, `Interactions`, `UniqueActors`, `UniqueVisitorsActing`, `ByFunction`, `ImportsKnown`
   - Exclude `admins`/team wallets from public counters; document in `docs/METRICS.md`.
5. **End-to-End Integration Script (`scripts/e2e.sh`):**
   - Spins up `gnodev`, deploys all packages, creates 3 pages from 3 keys, signs, tips, retracts, hides, and diffs rendered markdown against golden output. Wire into CI.

**Security Tests Covered:** `T3` (`TestCommunityWidgetCannotEmitButton`), `T5` (`TestWidgetCannotMutateHost`), `T6` (`TestBudgetTruncates`, `TestDisabledKindRendersPlaceholder`), `T7` (`TestKindPrefixEnforced`).

**Exit Criteria:** All security tests T1–T11 green; a fresh user can create a page in browser with Adena in < 90 seconds; `scripts/e2e.sh` passing in CI.

---

## Phase 5 (M4) — Agent Skill & Composability Showcase (11–12 Dec)
**Goal:** End-to-end agent page creation + live proof of widget composability outside the host realm.

### Deliverables (`croft/`)
1. **Agent Integration:**
   - `agent/SKILL.md` written strictly against verified `gnomcp` tools (or CLI/txlink fallback per GATE-M0-1), including prompt-injection guardrails (`T12`).
   - `agent/examples/*.croft` sample Croftfiles.
   - `agent/templates/home.gno.tmpl` Mode B graduation template.
2. **Mode B Graduated Realm (`gno/r/home/v0`):**
   - Team's own standalone homepage importing `croftkit` + `guestbook`, `tipjar`, `feed` adapters (~15-line composition).
   - Verified on local `gnodev` (deployed to Onyx in the final batch ~2–3 days before deadline).
3. **Third-Party Demo Widget (`gno/thirdparty/dice/v0`):**
   - Kind `nym-croft002.roll` (deterministic per block height, no randomness claims).
   - Verified on local `gnodev` from a separate key/namespace (`nym-croft002`) and registered with Croft.
4. **Seed Script (`scripts/seed.sh`):**
   - Clearly labelled team demo pages (excluded from external retention metrics).

**Security Tests Covered:** `T12` (prompt-injection skill rules + manual verification).

**Exit Criteria:** Agent creates a page from a one-sentence prompt against local `gnodev`; `home/v0` and `dice/v0` verified end-to-end on local `gnodev`; **all `/v0` packages ready for single clean Onyx batch deployment (~2–3 days before deadline, per `DEC-004`)**.

---

## Phase 6 (M5) — Real Users & Friction Fixes (13–15 Dec)
**Goal:** Real external adoption on Onyx and polish. **Feature freeze at end of 15 Dec.**

### Tasks
1. Share Croft in `#gnome-tavern-hackathon` on Gno Discord.
2. Onboard at least **15 real external pages** on Onyx with non-owner interactions (guestbook signs, tips).
3. Fix UX friction and edge cases surfaced by real users; log every fix in `FRICTION_LOG.md` and `MEMORY.md`.
4. Optionally approach another Gnome Tavern builder with a ready-made widget PR/integration.

**Exit Criteria:** Metrics page shows ≥ 15 external pages and real non-owner visitor actions; zero known P0/P1 bugs.

---

## Phase 7 (M6) — Docs, Demo Video & Submission (16–17 Dec)
**Goal:** Complete submission checklist (Blueprint §12) and submit on DoraHacks by **17 Dec** (1 day before 18 Dec 01:00 UTC deadline).

### Deliverables
- [ ] `README.md` with all §12 sections, live Onyx links, CI badge, Apache-2.0 credits
- [ ] `docs/ARCHITECTURE.md` with architecture diagram
- [ ] `docs/SECURITY.md` with full threat table (`T1`–`T12`) and storage-deposit notes
- [ ] `docs/VERIFY.md` finalized with every API and Gno release checked
- [ ] `docs/METRICS.md` and `docs/DEMO.md`
- [ ] Demo video (≤ 2:45 / ≤ 3:00 max) following Blueprint §11 script with real Onyx transactions
- [ ] DoraHacks submission submitted and verified (repo, live Onyx links, demo video, short description)

**Exit Criteria:** Every box in Blueprint §12 checked; submission confirmed on DoraHacks by 17 Dec.
