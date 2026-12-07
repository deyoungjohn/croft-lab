# Croft — Gnome Tavern Hackathon Sprint TODO (Dec 7–17, 2026)

> **Target Submission:** Dec 17, 2026 (Hard Deadline: Dec 18, 2026 01:00 UTC)  
> **Hackathon:** [Gnome Tavern Hackathon | Gno.land](https://dorahacks.io/hackathon/gnome-tavern/detail)  
> **Rubric:** Technical Quality **40%** · User Appeal **20%** · Creativity **20%** · Docs & Demo **20%**  
> **Retention Target (4x Prize, up to $8,000 for 1st):** Live on mainnet at M3 & M6, ≥1 release/month, **50 unique addresses by M3 / 100 by M6**.  
> **Live Field Snapshot (Dec 7):** 302 submitted BUIDLs. Real top-tier competition: infra/security (*WardScan, Ariadne, SentinelRail, Realm Tap, Flowrail, tm2-conformance*), AI/MCP (*Errand, TavernBoard, Guildhall, Magna Coda*), and single-feature social realms (*TavernWall, Tavern Board, SeatBond, Hush, PledgePoll*).

---

## 1. Host Croft Studio Publicly at `https://croft.incepture.dev` (Vercel)
- [x] Prepare `croft/studio` for Vercel production (`DEFAULT_NETWORK="onyx"` in production, `force-dynamic` on `/api/check-slug`, `metadataBase: https://croft.incepture.dev` + OpenGraph/Twitter metadata, `studio/vercel.json`, `studio/.env.example`)
- [x] Update default `studioURL` in `gno/r/croft/v0/state.gno` to `https://croft.incepture.dev`
- [ ] Apply & merge `feat/vercel-prod-croft-incepture-dev` to `deyoungjohn/croft` `main`
- [ ] Import `deyoungjohn/croft` into Vercel with **Root Directory** set to `studio` (Framework: Next.js, Build Command: `npm run build`)
- [ ] Attach custom domain `croft.incepture.dev` in Vercel Project → Settings → Domains
- [ ] Configure DNS record for `croft` subdomain on `incepture.dev` (`CNAME` → `cname.vercel-dns.com` or Vercel's assigned record) and verify HTTPS SSL certificate is active
- [ ] Smoke-test `https://croft.incepture.dev`:
  - [ ] Confirm network selector defaults to **Onyx Testnet (`onyx-1`)**
  - [ ] Confirm `/api/check-slug?network=onyx&slug=test-slug` returns 200 JSON without caching
  - [ ] Confirm Adena connects and builds a valid `PublishCroftfile` tx for `onyx-1`

## 2. Deploy `/v0` Packages to Onyx Testnet (`onyx-1`) Immediately
- [ ] Verify deployer wallet (`g12q0hsqt0pkmdmzrqjmmesqt0j4a6c6n2752gun`, namespace `nym-croft001`) has sufficient Onyx testnet GNOT
- [ ] Deploy all 10 packages in dependency order to `https://rpc.onyx.testnets.gno.land:443` (`chainid: onyx-1`):
  1. `gno/p/croftkit/v0`
  2. `gno/r/guestbook/v0`
  3. `gno/r/tipjar/v0`
  4. `gno/r/feed/v0`
  5. `gno/r/poll/v0`
  6. `gno/r/rsvp/v0`
  7. `gno/r/croft/v0` (comes pre-configured with `studioURL = "https://croft.incepture.dev"`)
  8. `gno/r/home/v0`
  9. `gno/r/thirdparty/dice/v0` (deployed under `<ns2>` / `nym-croft002` to prove true cross-namespace 3rd-party sandboxing)
  10. `gno/r/thirdparty/evil/v0` (deployed under `<ns2>` / `nym-croft002` to prove panic/abuse containment)
- [ ] Verify `https://onyx.testnets.gno.land/r/nym-croft001/croft/v0:build` redirects cleanly to `https://croft.incepture.dev`
- [ ] End-to-end live test: publish a page from `https://croft.incepture.dev` via Adena in <60 seconds and confirm it renders at `https://onyx.testnets.gno.land/r/nym-croft001/croft/v0:<slug>`

## 3. Spotlight Croft's Technical Moat (40% Technical Quality Bucket)
- [ ] **Untrusted 3rd-party widget sandboxing (`Mode B`):** Register and showcase `thirdparty/dice` running cleanly inside a live Croft page alongside `thirdparty/evil` failing safely without breaking the host page
- [ ] **Non-custodial on-chain goal escrow (`r/tipjar`):** Demonstrate a live funding goal locking GNOT on-chain until target is met, then auto-paying out 100% to the chosen beneficiary wallet
- [ ] **1-tx multi-realm atomic publishing (`PublishCroftfile`):** Document and demo how one declarative `Croftfile` syncs `r/croft`, `r/poll`, `r/rsvp`, `r/tipjar`, `r/feed`, and `r/guestbook` in a single transaction with flat top-level `v0:<slug>` URLs and zero backend/indexer

## 4. Ship a Real `gnomcp` AI-Agent Publishing Flow
- [ ] Verify `gnomcp` connects cleanly to Onyx (`rpc.onyx.testnets.gno.land:443`) with Croft's `PublishCroftfile` signature
- [ ] Record a 30-second segment showing an AI agent using `gnomcp` to generate a `Croftfile` and publish/update a live Croft page on Onyx—proving Croft is both human-friendly (Studio) and agent-native (`Croftfile` + `gnomcp`)

## 5. Seed 10–15 Real, Shareable Pages on Onyx (20% User Appeal + Retention Readiness)
- [ ] Create crisp showcase pages across all 5 page types on `onyx-1`:
  - [ ] **Community:** e.g. `gnome-tavern` ("Gnome Tavern Builders Hub") with Member Updates, On-Chain Poll, and Funding Goal
  - [ ] **Event:** e.g. `demo-day` with Schedule + live On-Chain RSVP
  - [ ] **Project:** e.g. `croft` (Croft's own on-chain homepage!) with Hero, Showcase, Roadmap, FAQ, and 3rd-party `dice` widget
  - [ ] **Campaign:** live escrowed Funding Goal with progress bar and contributor activity
  - [ ] **Portfolio:** creator portfolio page using flat username slug
- [ ] Share the live `https://croft.incepture.dev` and `onyx.testnets.gno.land/r/nym-croft001/croft/v0:dir` links in Gno Discord / builder channels to onboard external creators, poll votes, RSVPs, and tips before judging

## 6. Lock Down Docs & Demo Video (20% Docs & Demo Bucket)
- [ ] Finalize public `README.md` (clear value prop, live Onyx links, `https://croft.incepture.dev` link, quickstart, `gnomcp` usage, and screenshots)
- [ ] Finalize `ARCHITECTURE.md` (10-package architecture diagram, Mode B sandboxing invariants, 1-tx multi-realm sync flow, non-custodial escrow flow)
- [ ] Finalize `SECURITY.md` (threat model, `thirdparty/evil` containment proofs, input validation & slug ownership guarantees)
- [ ] Record a tight **≤3-minute demo video** covering:
  1. Visual build in `https://croft.incepture.dev` (drag-and-drop, 6-color `gnoweb` picker, bare emoji picker)
  2. Pre-Adena validation & live on-chain slug uniqueness check
  3. 1-tx Adena publish to `onyx-1`
  4. Live `gnoweb` interaction (poll vote + escrowed funding goal + member update)
  5. `gnomcp` AI agent publishing/updating a Croft page
  6. 3rd-party sandboxed widget (`dice` working + `evil` safely contained)
- [ ] Submit BUIDL on DoraHacks (`https://dorahacks.io/hackathon/gnome-tavern`) by **Dec 17, 2026** (confirm no `"Gno"` prefix in project name, live Onyx link, public repo, README, and demo video all verified)
