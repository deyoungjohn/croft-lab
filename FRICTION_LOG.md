# FRICTION_LOG.md — Bugs, Wrong Assumptions & Fixes

This log records every bug, failed assumption, Gno/Onyx quirk, or tooling snag encountered while building **Croft**, along with its root cause and verified fix. Check this file before debugging strange behavior so we never hit the same wall twice.

---

## Entry Format

```markdown
### FL-NNN — Short descriptive title
- **Date:** YYYY-MM-DD
- **Phase / Area:** (e.g., M0 / interrealm, M1 / croftkit, M2 / tipjar, CI / gnodev)
- **Symptom / Wrong Assumption:** What we expected vs. what actually happened.
- **Root Cause:** Why it happened (include exact error message or Gno release detail).
- **Fix / Workaround:** Exact change or verified API that resolved it.
- **Prevention:** Rule, test, or `VERIFY.md` note added to prevent recurrence.
```

---

## Logged Entries

### FL-001 — `gnodev` binary moved to `contribs/gnodev`
- **Date:** 2026-11-29
- **Phase / Area:** Phase 0 / Toolchain setup
- **Symptom / Wrong Assumption:** Assumed `gnodev` lived under `gno.land/cmd/gnodev` (and then `contribs/gnodev/cmd/gnodev`).
- **Root Cause:** In `gnolang/gno` `v1.8.0`, `gnodev`'s `main` package is directly at `contribs/gnodev` (`go install .`).
- **Fix / Workaround:** Ran `(cd /home/antigravity/gno-src/contribs/gnodev && go install .)` — installed cleanly to `/go/bin/gnodev`.
- **Prevention:** Use `contribs/gnodev` in CI and setup scripts.

### FL-002 — Interrealm v2 `cross` syntax requires `cross(cur)` with a bare identifier
- **Date:** 2026-11-29
- **Phase / Area:** M0 / Interrealm v2 (`V5`)
- **Symptom / Wrong Assumption:** Blueprint §6.5 sketched `croft.RegisterKind(cross, myWidget)`. Compiling against `gno v1.8.0` failed with `cannot use cross (value of type func(rlm realm) realm) as realm` and passing `cross(testing.OriginRealm())` failed with `cross argument must be a bare realm-typed identifier (a name, not an expression)`.
- **Root Cause:** In Interrealm v2 (`v1.8.0`), `cross` is a built-in function taking a bare `realm`-typed identifier (`cross(cur)`). Tests needing a crossing context declare `func TestX(cur realm, t *testing.T)`.
- **Fix / Workaround:** Always call crossing functions as `pkg.Fn(cross(cur), ...)` and declare crossing tests as `func TestX(cur realm, t *testing.T)`.
- **Prevention:** Recorded in `croft/docs/VERIFY.md` (`V5`).

### FL-003 — `OriginSend()` is in `chain/runtime/unsafe`, not `chain/banker`, and requires two guards
- **Date:** 2026-11-29
- **Phase / Area:** M0 / Banker API (`V6`)
- **Symptom / Wrong Assumption:** Blueprint §6.4 sketched `banker.OriginSend()` and `NewBanker(BankerTypeRealmSend)`.
- **Root Cause:** In `gno v1.8.0`, `OriginSend()` lives in `chain/runtime/unsafe`, `banker.NewBanker(bt, cur)` requires `cur realm`, `NewBanker(BankerTypeReadonly, cur)` panics (must use `banker.NewReadonlyBanker()`), and `OriginSend()` must be paired with `runtime.AssertOriginCall()` + `cur.Previous().IsUserCall()` to prevent `maketx run` / intermediate-realm TOCTOU envelope consumption.
- **Fix / Workaround:** In `tipjar.Tip`: enforce `runtime.AssertOriginCall()` + `cur.Previous().IsUserCall()`, read `unsafe.OriginSend()`, and forward with `banker.NewBanker(banker.BankerTypeOriginSend, cur).SendCoins(cur.Address(), owner, sent)`.
- **Prevention:** Recorded in `croft/docs/VERIFY.md` (`V6`); add dedicated `tipjar` security tests.

### FL-004 — `<gno-frame>` does NOT embed external realms; `<gno-foreign>` is the real sandbox
- **Date:** 2026-11-29
- **Phase / Area:** M0 / gnoweb markdown (`V2`, `V5`)
- **Symptom / Wrong Assumption:** Blueprint §6.1 suggested `<gno-frame>` as a fallback to embed `gno.land/r/<ns2>/dice/v0:widget/<owner>`.
- **Root Cause:** Per `gno.land/pkg/gnoweb/markdown/ext_frame.go`, `<gno-frame>` takes zero attributes and is purely a bordered markdown card. Meanwhile, `gno.land/p/nt/markdown/foreign/v0` (`ForeignWithLabel`) provides `<gno-foreign label="...">`, gnoweb's real isolated goldmark sub-instance sandbox for foreign realm markdown.
- **Fix / Workaround:** Use direct third-party `Widget` interface storage (verified working in V5 spike) + `sanitize.Block` + `foreign.ForeignWithLabel` for community widgets.
- **Prevention:** Recorded in `croft/docs/VERIFY.md` (`V2`, `V5`) and `Orchestrator.md` (`GATE-M0-2`).

### FL-005 — `gnomcp` tool names use `gno_` prefix (`v0.13.1`)
- **Date:** 2026-11-29
- **Phase / Area:** M0 / Agent integration (`V9`)
- **Symptom / Wrong Assumption:** Blueprint §7 referred to `render`, `eval`, `call`.
- **Root Cause:** In `gnoverse/gno-mcp` `v0.13.1`, all tools are prefixed with `gno_` (`gno_render`, `gno_eval`, `gno_read`, `gno_call`, `gno_session_propose`, `gno_session_revoke`, `gno_auth_status`).
- **Fix / Workaround:** Author `agent/SKILL.md` strictly against the verified `gno_*` tool names and session args (`allow_paths`, `spend_limit`, `expires_in`, `master_address`, `identity="session"`).
- **Prevention:** Recorded in `croft/docs/VERIFY.md` (`V9`).

### FL-006 — Cross-realm panics in `gno test` require `revive()`, not `defer recover()`
- **Date:** 2026-11-29
- **Phase / Area:** M1 / Host realm tests
- **Symptom / Wrong Assumption:** `defer recover()` did not catch panics raised inside crossing calls (`SetTitle(cross(cur), ...)`).
- **Root Cause:** In Gno, a panic that crosses a realm boundary becomes an *abort* (transaction rollback), which `recover()` does not intercept; Gno's built-in `revive(fn)` (or `uassert.Aborts*`) intercepts cross-realm aborts.
- **Fix / Workaround:** Use `revive(fn)` in `assertPanics` helpers across all realm tests.
- **Prevention:** Standardize on `revive(fn)` for every crossing-function panic test in M1–M4.

### FL-007 — `sort.Slice` is not in Gno's `sort` stdlib
- **Date:** 2026-11-29
- **Phase / Area:** M2 / `tipjar/v0`
- **Symptom / Wrong Assumption:** Used `sort.Slice` to sort top tippers; failed with `undefined: sort.Slice`.
- **Root Cause:** Gno's `sort` stdlib omits reflection-based `sort.Slice` (only `sort.Sort(sort.Interface)` and typed helpers exist).
- **Fix / Workaround:** Used a compact inline insertion sort (no `sort` import needed, lower gas).
- **Prevention:** Use `sort.Interface` or inline sort for small slices in Gno packages.

### FL-008 — `BankerTypeOriginSend` checks `ctx.OriginSendRecipient`, which `testing.SetOriginSend` does not set
- **Date:** 2026-11-29
- **Phase / Area:** M2 / `tipjar/v0`
- **Symptom / Wrong Assumption:** `banker.NewBanker(banker.BankerTypeOriginSend, cur).SendCoins(...)` panicked in `gno test` with `cannot send from "<realm>": it did not receive the origin send of this message`.
- **Root Cause:** `gnovm/stdlibs/chain/banker/banker.go:83` checks `from != ctx.OriginSendRecipient`, which is populated by `MsgCall` on a chain node but not by `testing.SetOriginSend`.
- **Fix / Workaround:** Use `banker.NewBanker(banker.BankerTypeRealmSend, cur)` paired with `runtime.AssertOriginCall()` + `cur.Previous().IsUserCall()` + immediate forwarding of exact `unsafe.OriginSend()` (matching `r/gnoland/wugnot` and Blueprint §6.4).
- **Prevention:** Verified in `tipjar_test.gno` (`TestTipForwardsAndHoldsNothing`) and local `gnodev`.

### FL-009 — `runtime.AssertOriginCall()` must be called directly in the exported crossing function, not in an internal helper
- **Date:** 2026-11-30
- **Phase / Area:** E1 / `tipjar/v0`
- **Symptom / Wrong Assumption:** Refactored `Tip` and `TipPage` to delegate to an internal `tipPage(...)` helper that called `runtime.AssertOriginCall()`, which panicked with `invalid non-origin call`.
- **Root Cause:** `runtime.AssertOriginCall()` inspects the immediate GnoVM call-frame depth; delegating through an internal helper adds a stack frame and triggers the non-origin guard.
- **Fix / Workaround:** Call `runtime.AssertOriginCall()` and `cur.Previous().IsUserCall()` directly inside every exported crossing entrypoint (`Tip`, `TipPage`), then pass the verified `tipper` address into the shared internal helper.
- **Prevention:** Always place `runtime.AssertOriginCall()` directly at the top of exported crossing functions in `tipjar`, `poll`, `rsvp`, and any future coin/origin-sensitive realms.
