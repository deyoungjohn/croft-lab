# Handoff / Ownership Claim — E3: `poll/v0`, `rsvp/v0` & `tipjar/v0` Funding Goal Mode

- **Owner:** Local Orchestrator
- **Status:** COMPLETE (2026-11-30)
- **Decision:** `DEC-006` ([proposals/croft_expansion_proposal.md](../proposals/croft_expansion_proposal.md))
- **Target Repo:** `deyoungjohn/croft` (`main`)

## Verification
- All 10 packages (50 unit & security tests, including `T1`–`T11`, `T13`–`T16`) pass under `gno test`.
- `scripts/e2e.sh` passes on local `gnodev` (including `poll.Create`/`Vote` and `rsvp.Configure`/`Join`/`CheckIn`).

## Next Step
- Ready for **E4 (Directory `:dir` / `:dir/<type>` / tag filters / activity ranking, `agent/SKILL.md` multi-type update, and `gnoweb` visual polish)**. Either orchestrator may claim E4 via a new handoff note.

## Scope (E3)
1. **`gno/r/poll/v0`** (`gno.land/r/nym-croft001/poll/v0`): page-scoped `(owner, pageID)` on-chain polls, 2–5 options, optional block-height deadline, 1 address = 1 vote (`T14`), owner close, live Unicode bar charts + `<gno-button>` vote links.
2. **`gno/r/rsvp/v0`** (`gno.land/r/nym-croft001/rsvp/v0`): page-scoped event RSVP with capacity cap (`T15`), deposit-fair attendee `Cancel`, owner `CheckIn`, attendee list + `<gno-button>` Join/Cancel links.
3. **`gno/r/tipjar/v0` Funding Goal mode (`T16`)**: optional `goal=<GNOT>` and `label=<title>` in widget cfg, live progress bar + backers wall, strictly non-custodial (zero balance retained).
4. **Host & infra wiring**: register `poll` and `rsvp` as `core` widgets in `croft/v0`, expose stats on `:metrics`, update `gnowork.toml`, `.github/workflows/test.yml`, `scripts/deploy.sh`, and `scripts/e2e.sh`.
