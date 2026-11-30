# Handoff / Ownership Claim — E2: Page Types, Tags, Templates & Pure Widgets

- **Owner:** Local Orchestrator
- **Status:** COMPLETE (2026-11-30)
- **Decision:** `DEC-006` ([proposals/croft_expansion_proposal.md](../proposals/croft_expansion_proposal.md))
- **Target Repo:** `deyoungjohn/croft` (`main`)

## Verification
- All 8 packages (46 tests) pass under `gno test`.
- `scripts/e2e.sh` passes on local `gnodev`.

## Next Step
- Ready for **E3 (`r/<ns>/poll/v0` + `r/<ns>/rsvp/v0` + `tipjar/v0` Funding Goal mode, `T14`–`T16`)**. Either orchestrator may claim E3 via a new handoff note.

## Scope (E2)
1. **Bump `MaxPagesPerOwner` from 5 to 10** (per user instruction).
2. **Page types & tags in `croftkit/v0`:**
   - `type:` (`personal | project | event | community | campaign`, default `personal`)
   - `tags:` (comma-separated, ≤5 tags, lowercase ASCII/digits/`-`)
   - 1-click starter Croftfile templates (`StarterTemplate(pageType)`).
3. **6 Pure Widgets in `croftkit/v0` (zero new realms):**
   - `hero`, `showcase`, `roadmap`, `faq`, `callout`, `code` — all strictly sanitized against `<gno-button>`, `$help`, raw HTML, and dangerous URL schemes.
4. **Host wiring in `croft/v0`:**
   - Persist `Page.Type` & `Page.Tags`; add `SetTypeFor` / `SetTagsFor`.
   - Register all 6 pure widgets as `core` kinds in `init()`.
   - Upgrade `:build` with 1-click Starter Templates and new widget buttons; show type badge & tags on rendered pages.
5. **Verification:**
   - Unit + forgery tests for all 6 pure widgets, `type:`/`tags:` round-trip, and 10-page limit.
   - `gno test` across all 8 packages + local `gnodev` `scripts/e2e.sh` green.
