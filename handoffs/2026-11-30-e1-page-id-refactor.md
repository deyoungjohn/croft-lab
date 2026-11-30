# Handoff / Ownership Claim — E1: Page-Scoped Identity, Multi-Page, Editors & Transfer

- **Owner:** Local Orchestrator
- **Status:** COMPLETE (2026-11-30)
- **Decision:** `DEC-006` ([proposals/croft_expansion_proposal.md](../proposals/croft_expansion_proposal.md))
- **Target Repo:** `deyoungjohn/croft` (`main`)

## Verification
- All 8 packages (43 unit & security tests, including `T1`–`T11` + `T13`) pass under `gno test`.
- `scripts/e2e.sh` passes on local `gnodev` (multi-page `CreatePage`, `AddEditor`, editor `SetTitleFor`, `OfferTransfer`/`AcceptTransfer`, `PostPage`, `SignPage`/`RetractPage`, `TipPage`, Mode B `home/v0`, third-party `dice/v0`).
- Logged `FL-009` in `FRICTION_LOG.md` (`runtime.AssertOriginCall()` frame-depth rule).

## Next Step
- Ready for **E2 (Page types, tags, 1-click starter templates, and pure widgets in `croftkit/v0`)**. Either orchestrator may claim E2 via a new handoff note.

## Scope (E1)
1. **Page-scoped widget state (`(owner address, pageID string)`):**
   - Add `PageID string` to `croftkit.RenderCtx`.
   - Update `guestbook/v0`, `tipjar/v0`, `feed/v0` to key state by `(owner, pageID)` (empty `pageID` = default/Mode B standalone page; non-empty = Croft page slug). Zero import cycles preserved; Mode B `home/v0` works unchanged.
2. **Multi-page per owner in `croft/v0`:**
   - Support primary page `<handle>` plus sub-pages `<handle>/<slug>` (capped at 5 pages per owner).
   - Add `CreatePage(cur, slug)` / `ApplyCroftfileFor(cur, slug, src)` (keeping backward-compatible single-page helpers for primary page).
3. **Editors / co-owners:**
   - `AddEditor(cur, slug, editor)` / `RemoveEditor(cur, slug, editor)` (owner-only).
   - Editors can edit content/slots (`ApplyCroftfileFor`, `SetTitle`, `SetTheme`, `AddSlot`, `RemoveSlot`, `MoveSlot`) but **cannot** transfer ownership, manage editors, or hide/unpublish the page (`T13`).
4. **Two-step ownership transfer:**
   - `OfferTransfer(cur, slug, newOwner)` (owner-only) → `AcceptTransfer(cur, slug)` (pending owner-only).
   - Updates `pages` + owner index cleanly.
5. **Verification:**
   - All existing tests (`T1`–`T11`) + new `T13` (editor privilege escalation), multi-page isolation, and transfer tests green under `gno test`.
   - `scripts/e2e.sh` updated and passing on local `gnodev`.

## Coordination Note for Cloud Orchestrator
- Local Orchestrator is actively editing `croft/gno/p/croftkit/v0`, `croft/gno/r/croft/v0`, `croft/gno/r/{guestbook,tipjar,feed,home}/v0`, and `croft/scripts/e2e.sh` for E1.
- Please wait for E1 completion commit on `croft` `main` (or coordinate via `handoffs/`) before modifying those packages.
