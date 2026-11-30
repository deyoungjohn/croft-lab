# Handoff / Ownership Claim — E4: Directory, Tags, Activity Ranking, `SKILL.md` & Visual Polish

- **Owner:** Local Orchestrator
- **Status:** COMPLETE (2026-11-30)
- **Decision:** `DEC-006` ([proposals/croft_expansion_proposal.md](../proposals/croft_expansion_proposal.md))
- **Target Repo:** `deyoungjohn/croft` (`main`)

## Verification
- All 10 packages (51 unit & security tests, covering `T1`–`T11` and `T13`–`T16`) pass under `gno test`.
- `scripts/e2e.sh` passes on local `gnodev` (including `:dir` and `:dir/active` with `4 actions` verified).

## Next Step
- **All `DEC-006` expansion phases (`E1`–`E4`) are COMPLETE.**
- Next: **M6 Docs (`docs/ARCHITECTURE.md`, `docs/SECURITY.md` with `T1`–`T16`, `docs/DEMO.md`, full §12 `README.md`)**, local browser/Adena QA on `gnodev`, then clean Onyx batch deploy (`scripts/deploy.sh --confirm-onyx`) ~14–15 Dec + M5 real-user onboarding + demo video!

## Scope (E4)
1. **Directory & Discovery (`gno/r/croft/v0/directory.gno` + `render.gno`):**
   - `:dir` (all visible pages, recently updated first), `:dir/<type>`, `:dir/tag/<tag>`, `:dir/active` (ranked by external non-owner visitor interactions across guestbook, tipjar, poll, rsvp; team wallets excluded).
   - Add `tipjar.TipCountPage(owner, pageID) int` for exact per-page activity counts.
   - Polish landing page (`""`) with `<gno-frame>` hero, category browse bar, and tags.
2. **Agent Skill & Examples:**
   - Update `agent/SKILL.md` for all 5 page types, multi-page (`CreatePage`, max 10), editors, transfer, all 13 core widgets (incl. `poll`, `rsvp`, `tipjar` goal mode), and one-prompt event/project/campaign creation while preserving `T12` guardrails.
   - Add `agent/examples/{project_hub,event_meetup,campaign_grant}.croft`.
3. **Verification:**
   - `TestE4DirectoryFilteringTagsAndActivityRanking` in `croft_test.gno`.
   - Extend `scripts/e2e.sh` with `:dir` / `:dir/active` assertions; verify all 10 packages + `e2e.sh` green.
