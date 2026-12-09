# Croft — Human Pre-Submission Checklist (`HUMAN_TODO.md`)

> **Target Submission:** Dec 17, 2026 (Hard Deadline: **Dec 18, 2026, 01:00 UTC**)  
> **Hackathon:** [Gnome Tavern Hackathon | Gno.land](https://dorahacks.io/hackathon/gnome-tavern/detail)  
> **Live Studio:** `https://croft.incepture.dev`  
> **Target Testnet:** Onyx (`onyx-1` · `https://onyx.testnets.gno.land/r/nym-croft001/croft/v0`)

Use this checklist to test every surface, widget, and button by hand before shipping the final DoraHacks submission.

---

## 1. Environment & Deployment Setup
- [ ] Merge the latest bundles with `fetch-croft-bundles.sh && apply-croft-bundles.sh`
- [ ] Confirm Vercel (`studio/` root directory) has `OPENROUTER_API_KEY` set for **Production** and **Preview** (and redeployed after saving)
- [ ] Verify `https://croft.incepture.dev` loads over HTTPS with no console errors and defaults to **Onyx Testnet (`onyx-1`)**
- [ ] Verify deployer wallet (`g12q0hsqt0pkmdmzrqjmmesqt0j4a6c6n2752gun`, `nym-croft001`) and 3rd-party wallet (`g10t5qrzt0h30nee5utjpluf5080e3xh80hwngh2`, `nym-croft002`) have Onyx GNOT
- [ ] Deploy all 10 `/v0` packages to `onyx-1` in dependency order:
  1. [ ] `gno/p/croftkit/v0`
  2. [ ] `gno/r/guestbook/v0`
  3. [ ] `gno/r/tipjar/v0`
  4. [ ] `gno/r/feed/v0`
  5. [ ] `gno/r/poll/v0`
  6. [ ] `gno/r/rsvp/v0`
  7. [ ] `gno/r/croft/v0`
  8. [ ] `gno/r/home/v0`
  9. [ ] `gno/r/thirdparty/dice/v0` (under `nym-croft002`)
  10. [ ] `gno/r/thirdparty/evil/v0` (under `nym-croft002`)
- [ ] Verify `https://onyx.testnets.gno.land/r/nym-croft001/croft/v0:build` redirects cleanly to `https://croft.incepture.dev`

---

## 2. Create & Publish Every Page Type (All 5 Core Types + Project Sub-Templates)
Publish at least one real, shareable page of every type via Studio + Adena and inspect each live on `gnoweb`:
- [ ] **Community** (`type: community`) — e.g. `gnome-tavern` ("Gnome Tavern Builders Hub")
- [ ] **Event** (`type: event`) — e.g. `demo-day` (meetup/demo day with live RSVP & schedule)
- [ ] **Project — Technical** (`type: project`) — e.g. `croft` (protocol/app homepage with code, roadmap, showcase)
- [ ] **Project — Creative** (`project:creative` template) — e.g. creative drop/zine showcase
- [ ] **Project — Research** (`project:research` template) — e.g. research hub with FAQ, links, poll
- [ ] **Project — Agent Swarm** (`project:swarm` template) — multi-agent orchestration project page
- [ ] **Campaign** (`type: campaign`) — escrowed Funding Goal with progress bar + beneficiary payout wallet
- [ ] **Portfolio** (`type: portfolio`) — personal homepage (confirm blank slug defaults to username/wallet, max 1 portfolio per wallet)

---

## 3. Create & Test 20 Widgets End-to-End (All 17 Built-In + 3 Third-Party / Repeatable Tests)
Create pages containing every widget below, verify Live Preview matches `gnoweb` 1-to-1, and interact with every stateful widget on-chain:

### Built-In Pure & Structural Widgets (11)
1. [ ] **`hero`** — Headline, subheadline, badge, and CTA link (confirm valid `https://` validation and no external cover/hero image URLs)
2. [ ] **`bio`** — Bio / Intro paragraph with spaces & punctuation
3. [ ] **`links`** — Multiple links (`https://` + `/r/...` realm path), verify 2-column layout and clicking each link
4. [ ] **`experience`** — Role/award entries
5. [ ] **`schedule`** — Timed sessions with strict 24h `HH:MM` format + passes/tracks
6. [ ] **`services`** — Structured title + description rows; test both **Cards** and **Compact** card density
7. [ ] **`showcase`** (Selected Works) — Add/remove multiple works, test the **Status** dropdown (`live`, `beta`, `wip`, `archived`, etc.), link URL, and **Cards vs Compact** preview
8. [ ] **`roadmap`** — Milestones across `[done]`, `[active]`, `[goal]`, `[planned]`
9. [ ] **`faq`** — Multiple Q&A rows
10. [ ] **`callout`** — Test all 3 styles (`info`, `tip`, `warning`)
11. [ ] **`code`** — Code snippet with language label (e.g. `gno`)

### Built-In Stateful On-Chain Widgets (6)
12. [ ] **`feed`** (Updates / Member Updates) — Post an update on-chain and verify author shows username or short wallet address (not page slug)
13. [ ] **`poll`** — Publish a 1-tx poll with 2–5 options, cast a vote on `gnoweb`, verify 1-address-1-vote tallies update
14. [ ] **`rsvp`** — Publish a 1-tx RSVP with custom capacity & heading, click **RSVP** and **Private RSVP**, verify seat count increments
15. [ ] **`guestbook`** — Sign guestbook on-chain (verify `max` byte limit enforcement)
16. [ ] **`donate`** (Funding Goal Escrow) — Contribute GNOT, verify escrow progress bar updates, and hit goal on a small test campaign to verify 100% auto-payout to the chosen `beneficiary` wallet (including creator self-contribution)
17. [ ] **`tipjar`** — Confirm zero hardcoded `"Fuel the Change"` headline; send a tip from a second wallet and confirm immediate non-custodial forward

### Repeatable & Third-Party Sandboxed Widgets (3 — reaches 20 total widget checks)
18. [ ] **Second `callout` / `code` widget on the same page** — Verify repeatable widgets can be added multiple times while singleton widgets show **"Already added"** and are disabled
19. [ ] **3rd-Party `dice` widget (`gno.land/r/nym-croft002/dice/v0`)** — Register/attach via Mode B (`:catalog` / `RegisterWidget`) and verify it renders cleanly inside `<gno-foreign>` on a live Croft page
20. [ ] **3rd-Party `evil` widget (`gno.land/r/nym-croft002/evil/v0`)** — Verify panic/abuse containment proves an untrusted widget cannot crash or hijack the host page

---

## 4. Click Every Single Button to Ensure It Works

### Croft Studio Header & Navigation
- [ ] **Croft Realm (Onyx / Local)** link opens the live realm in a new tab
- [ ] **Croftfile (`XXXB`)** button opens modal → click **Copy Croftfile**, inspect `gnokey` fallback, click **X** / ESC to close
- [ ] **Connect Adena** button connects wallet and displays truncated `g1...` address
- [ ] **Publish Page** button:
  - [ ] Clicking with invalid/empty fields blocks Adena, switches to Visual, and scrolls to the first invalid field/widget
  - [ ] Clicking with a slug already owned by another wallet blocks Adena with inline error
  - [ ] Clicking with valid fields opens Adena, signs in 1 tx, and shows the live `Open` link toast
- [ ] **Visual Drag & Drop** ↔ **AI Prompt / gnomcp** tab toggle preserves all form fields, widgets, AND AI prompt/chat history without wiping
- [ ] **Desktop split-pane divider** drags smoothly (50%–70%) and double-click resets to 50/50
- [ ] **Mobile Builder / Preview** floating pill scrolls cleanly between panes
- [ ] **Live Preview Dark / Light** toggle flips preview theme accurately

### Visual Drag & Drop Builder Controls
- [ ] Page type pills (**Community**, **Event**, **Project**, **Campaign**, **Portfolio**) switch cleanly without losing drafts in other types
- [ ] **Use template** button populates starter widgets (and Project sub-template switcher works for Technical / Creative / Research / Agent Swarm)
- [ ] **Page Emoji** button opens 32-emoji modal → pick preset, test invalid custom text rejection, click **OK** and **Cancel**
- [ ] **Avatar** picker (Portfolio only) → select preset, clear avatar
- [ ] **Palette / Accent** 6-circle picker → test all 6 `gnoweb` colors
- [ ] **Button style** (`Filled` / `Outline`) and **Card density** (`Cards` / `Compact`) visibly update Live Preview
- [ ] **Add Widget** modal → multi-select widgets, verify already-added singletons are disabled, click **OK** and **Cancel**
- [ ] Every widget card: **drag handle** reorder, **expand/collapse** chevron, **add item**, **remove item**, **delete widget** trash button

### AI Prompt / gnomcp Agent Controls
- [ ] Type `"hey"` → verify conversational reply (no empty-response error) + **AgentProgress** 3×3 grid loader + tight **AgentActivity** trace
- [ ] Type a vague prompt (e.g. `"build me a page"`) → verify **ApprovalCard** pauses with questions → select answers → click **Submit response** → verify agent resumes and builds the page
- [ ] Request a major structural change on an existing page → verify **ApprovalCard** pauses with **Approve & Apply**, **Request changes**, and **Reject** buttons (test all 3)
- [ ] Click a **Follow-up idea** chip → verify it sends and updates Live Preview
- [ ] Click **New chat** → verify conversation resets cleanly
- [ ] Close and reopen the tab → verify zero chat data was persisted
- [ ] Click **Fine-tune in Visual Drag & Drop →** → verify generated page is editable visually
- [ ] **gnomcp Agent Mode**: click **Copy prompt**, toggle **Paste agent Croftfile**, paste a valid Croftfile, click **Load into Live Preview**

### On-Chain `gnoweb` Realm Buttons (`r/nym-croft001/croft/v0`)
- [ ] Home (`v0`): **Get started**, **Explore directory**, **Open Croft Studio**, **Widget catalog**, **Live metrics**, category filter links (`All`, `Most Active`, `Communities`, `Events`, `Projects`, `Campaigns`, `Portfolios`)
- [ ] Onboarding (`v0:start`):
  - [ ] **Set username** works without creating a portfolio
  - [ ] **Use default avatar** and **Use Mike / Maya / Daniel / ...** buttons work with or without a username (never force `displayName` or portfolio creation)
- [ ] Builder (`v0:build`): **Open Croft Studio**, **Set username & avatar**, **Explore directory**, **PublishCroftfile** (no `(1 tx)` label), **Claim Gno username**
- [ ] Directory (`v0:dir`): search/filter links and opening published pages
- [ ] Widget Catalog (`v0:catalog`) & Live Metrics (`v0:metrics`): verify counts and links match live on-chain state
- [ ] Published Page (`v0:<slug>`): **Edit in Studio** (`?edit=<slug>`), **Fork in Studio** (`?fork=<slug>`), **View Source** (`:source/<slug>`), plus all widget action buttons (**Vote**, **RSVP**, **Private RSVP**, **Post Update**, **Sign Guestbook**, **Donate / Tip**)

---

## 5. `gnomcp` Agent Flow & Community Seeding
- [ ] Test `gnomcp` against `rpc.onyx.testnets.gno.land:443` using `agent/SKILL.md` to publish and update a live page
- [ ] Share `https://croft.incepture.dev` and `https://onyx.testnets.gno.land/r/nym-croft001/croft/v0:dir` in Gno Discord / builder channels to get external wallets creating pages, voting, RSVPing, and tipping

---

## 6. Final Docs, Demo Video & DoraHacks Submission
- [ ] Review & finalize `README.md`, `ARCHITECTURE.md`, and `SECURITY.md` with live Onyx URLs and screenshots
- [ ] Record a tight **≤3-minute demo video** showing:
  1. Visual Drag & Drop + Live Preview in `https://croft.incepture.dev`
  2. AI Prompt agent (AgentProgress loader, AgentActivity trace, ApprovalCard confirmation)
  3. 1-tx Adena publish to `onyx-1` + live `gnoweb` interaction (Poll, RSVP, Escrow Funding Goal, Updates)
  4. `gnomcp` AI agent publishing a Croftfile
  5. 3rd-party sandboxed widget (`dice` working + `evil` safely contained)
- [ ] Submit BUIDL on [DoraHacks](https://dorahacks.io/hackathon/gnome-tavern) by **Dec 17, 2026** (verify project name has no `"Gno"` prefix, repo is public, live Onyx link works, and demo video plays cleanly)
