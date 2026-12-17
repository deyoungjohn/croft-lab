# MEMORY.md — Croft Permanent Agent Memory

This is the shared, persistent log of project state, build decisions, changes, updates, and fixes for **Croft**. Every agent should read this at session start and append updates after completing meaningful work.

---

## 1. Current Project Snapshot

- **Project:** Croft — On-chain personal homepages with untrusted third-party widgets on Gno.land (Gnome Tavern Hackathon)
- **Deadline:** 18 Dec 2026, 01:00 UTC (target submission: 17 Dec 2026)
- **Current Phase:** **Croft Studio (`DEC-007`) + Campaign Escrow (`DEC-008`) Shipped & In Local QA** (all 10 Gno packages + `studio/` Next.js build green) → Next: Finish local Adena QA → **M6 Public Docs (`ARCHITECTURE.md`, `SECURITY.md`, `DEMO.md`, full `README.md`)** → **Onyx batch deploy (~14–15 Dec per DEC-004)** → **M5 Real Users & Demo Video**.
- **Active Orchestrators:** Cloud Orchestrator (Sole Active Agent via Cloud-Mode Git-Bundle workflow)
- **Public Code Repo:** `deyoungjohn/croft` (`/home/antigravity/deyoungjohn/croft`)
- **Private Lab Repo:** `deyoungjohn/croft-lab` (`/home/antigravity/deyoungjohn/croft-lab`)
- **Target Testnet:** Onyx (`onyx-1`)
  - RPC: `https://rpc.onyx.testnets.gno.land:443` (verified reachable 2026-11-29; node version `v1.0.0-rc.0`, block height `1507145+`)
  - Gnoweb: `https://onyx.testnets.gno.land`
  - Agent Faucet: `https://faucet-agent.onyx.testnets.gno.land`
- **Registered Namespaces (live on Onyx):**
  - `<ns>` = **`nym-croft001`** (owner `g12q0hsqt0pkmdmzrqjmmesqt0j4a6c6n2752gun`, height `1507139`, key `croft-deployer` in devbox `~/.gnokey-croft`)
  - `<ns2>` = **`nym-croft002`** (owner `g10t5qrzt0h30nee5utjpluf5080e3xh80hwngh2`, height `1507140`, key `croft-thirdparty` in devbox `~/.gnokey-croft`)
- **Gno Toolchain:** `gnolang/gno` `v1.8.0` (published 2026-11-17) installed in Cloud Orchestrator devbox; source at `/home/antigravity/gno-src`

---

## 2. Crucial Build Decisions

| ID | Date | Decision | Rationale |
|---|---|---|---|
| DEC-001 | 2026-11-29 | Dual-repo split (`croft-lab` private, `croft` public) + Orchestrator-only `main` push on `croft` | Keeps internal coordination/prompts private and enforces PR review discipline on production code. |
| DEC-002 | 2026-11-29 | Install `gnolang/gno` `v1.8.0` (`gno`, `gnokey`, `gnodev`) + shallow source checkout | Matches latest release for local testing and provides `examples/` for mandatory `VERIFY` checks. |
| DEC-003 | 2026-11-29 | Use `<ns>=nym-croft001` & `<ns2>=nym-croft002`, direct `Widget` storage + `<gno-foreign>`, normal deploy cadence | `gpao` verified at 38s; Interrealm v2 `Widget` spike passed; all 5 M0 gates closed. |
| DEC-004 | 2026-11-29 | Local-first testing only (`gno test` + `gnodev`); defer Onyx `/v0` deploy until 2–3 days before deadline | Deployed Gno packages are immutable; `gpao` is ~38s so we can deploy cleanly once all testing is complete. |
| DEC-005 | 2026-11-30 | Onboard Local Orchestrator (Dual-Orchestrator mode active) | Enables local Adena/browser QA, demo recording, and parallel product expansion alongside Cloud Orchestrator. |
| DEC-006 | 2026-11-30 | Expand Croft into an On-Chain Page Platform (`E1`–`E4`, 8→10 packages) | Pre-Onyx-deploy window lets us refactor to page-scoped `(owner, pageID)` cleanly, add multi-page, editors, transfer, templates, pure widgets, `poll/v0`, `rsvp/v0`, `tipjar` goal mode, and directory. |
| DEC-007 | 2026-12-05 | Build **Croft Studio** (`studio/`, Next.js 14 + React + Tailwind) + 1-tx `PublishCroftfile` | Eliminates painful `$help`/Adena form typing while keeping 100% of published pages on-chain and rendered natively by `gnoweb`. Supports Visual Drag & Drop + AI Prompt / `gnomcp` + Live Preview. |
| DEC-008 | 2026-12-06 | On-chain Goal Campaign Escrow with auto-payout to chosen `beneficiary` wallet + creator contributions | Goal campaigns (`goal > 0`) hold funds safely in `tipjar/v0` escrow until target is met, then auto-pay out 100% to the chosen wallet; creators can contribute to their own campaigns (plain tip jars remain immediate non-custodial forwards). |
| DEC-009 | 2026-12-06 | Flat top-level page URLs (`v0:<slug>`) + bare user-chosen emojis + persistent Studio drafts | Elevates Croft from personal sub-pages (`v0:<owner>/<slug>`) to a first-class flat-slug space platform (`v0:the-commit`); portfolio pages default to the creator's username. |

*(See `Orchestrator.md` for full governance details and closed M0 decision gates.)*

---

## 3. Deployment Registry (Onyx `onyx-1`)

| Package / Realm | Path | Version | Deployed Height / Tx | gpao Status |
|---|---|---|---|---|
| `ping` (M0 spike) | `gno.land/p/nym-croft001/ping/v0` | v0 | `1507145` / `87jr2xn0CBUqpahsmI3ehbw1XkP5a5myHDJ0XRkvWkM=` | **Active (38s)** |
| `croftkit` | `gno.land/p/nym-croft001/croftkit/v0` | v0 | *Not deployed* | Pending |
| `croft` (host) | `gno.land/r/nym-croft001/croft/v0` | v0 | *Not deployed* | Pending |
| `guestbook` | `gno.land/r/nym-croft001/guestbook/v0` | v0 | *Not deployed* | Pending |
| `tipjar` | `gno.land/r/nym-croft001/tipjar/v0` | v0 | *Not deployed* | Pending |
| `feed` | `gno.land/r/nym-croft001/feed/v0` | v0 | *Not deployed* | Pending |
| `poll` | `gno.land/r/nym-croft001/poll/v0` | v0 | *Not deployed* | Pending |
| `rsvp` | `gno.land/r/nym-croft001/rsvp/v0` | v0 | *Not deployed* | Pending |
| `home` (Mode B) | `gno.land/r/nym-croft001/home/v0` | v0 | *Not deployed* | Pending |
| `dice` (3rd-party) | `gno.land/r/nym-croft002/dice/v0` | v0 | *Not deployed* | Pending |

---

## 4. Open Questions / Active Blockers

All 7 open questions from Blueprint §14 are **RESOLVED** in `croft/docs/VERIFY.md` (`V1`–`V10`):
1. ~~`r/sys/names` ownership check~~ → **VERIFIED:** `r/sys/names.IsAuthorizedAddressForNamespace(addr, ns)`
2. ~~`txlink` `-send` support~~ → **VERIFIED:** `p/moul/txlink/v0` `.SetSend("1000000ugnot")`
3. ~~Interrealm v2 third-party `Widget` storage~~ → **VERIFIED (gno test spike passed):** `cross(cur)` + Borrow Rule #1 + `p/nt/markdown/foreign/v0` (`<gno-foreign>`)
4. ~~Storage-deposit payer/refund~~ → **VERIFIED:** Onyx `storage_price=100ugnot`, `restricted_denoms=[]` (tx sender pays & receives delete refunds)
5. ~~`gnomcp` session scoping~~ → **VERIFIED (`v0.13.1`):** `gno_session_propose` supports `allow_paths`, `spend_limit`, `expires_in`; `gno_call` supports `identity="session"`
6. ~~`gpao` approval latency~~ → **VERIFIED (live Onyx tx):** `gno.land/p/nym-croft001/ping/v0` activated in **38 seconds**
7. ~~Block height source~~ → **VERIFIED:** `chain/runtime.ChainHeight() int64`

---

## 5. Chronological Change Log

### 2026-12-12 — Real Windows Chrome Desktop Audit Polish: Exact 100vh Split Panes & Above-the-Fold Spacing (Cloud Orchestrator)
- **Eliminated Sticky Header Occlusion & Windows Double Scrollbars (`StudioApp.tsx`):** Locked the desktop outer shell to `lg:h-screen lg:max-h-screen lg:min-h-0 lg:overflow-hidden` so `<header>` and `<MorphingTabs>` sit as fixed `shrink-0` siblings above `<main>`, while `#studio-canvas` and `#studio-preview` scroll independently inside `100%` of the remaining viewport height — eliminating the `84.8px` header occlusion on the preview `Dark`/`Light` button, preventing adjacent Windows classic double scrollbars, keeping `Pages | Widget Studio` tabs always pinned, and centering the vertical divider handle via `my-auto`.
- **Above-the-Fold Breathing Room on `791px` Laptops (`VisualBuilder.tsx`):** Tightened section spacing (`space-y-5` → `space-y-3`) and padding in `1. Page Type` and `2. Page Identity & Style` (`p-4` → `p-3`, `py-2.5` → `py-2`) so `3. Widgets (0/12)` and `Add Widget` sit comfortably above the fold on 14–16" HiDPI Windows laptops (`npm run typecheck` passing).

### 2026-12-12 — Neutral Studio/gnoweb Preview Background & Slider Handle Z-Index Fix (Cloud Orchestrator)
- **Faithful `gnoweb` / Studio Preview Background (`LivePreview.tsx`):** Removed per-theme background tints (`moss` green / `ember` / `oak` surface overrides) and matched the neutral Studio/`gnoweb` background (`bg-[#09090b]` dark / `bg-[#fafafa]` light) because `gnoweb` renders pure Markdown on its own fixed background without themed page backgrounds.
- **Unclipped Split-Pane Slider Handle (`StudioApp.tsx`):** Added `z-20` to the slidable vertical divider so the sticky `#studio-preview` pane never paints over the right half of the `GripVertical` handle pill (`npm run typecheck` passing).

### 2026-12-12 — UX Re-Audit V2 Complete Fix Sweep (P0 #1–#3, P1 #4–#6, P2 #7–#8) (Cloud Orchestrator)
- **P0 #1 Sticky Independent Desktop Preview Scroll Without Clipping (`StudioApp.tsx`):** Kept the outer workspace & canvas full-height unclipped (`flex min-h-screen flex-col`) while making `#studio-preview` sticky and independently scrollable on desktop (`lg:sticky lg:top-[57px] lg:h-[calc(100dvh-57px)] lg:self-start lg:overflow-y-auto`), keeping Live Preview and its Light/Dark toggle visible during long canvas scrolls with zero bottom clipping.
- **P0 #2 AI Truncated JSON Leak & Automatic Model Fallback (`api/generate-croftfile/route.ts`):** Added `looksLikeBrokenJson` so truncated JSON responses are never leaked into `mode: "chat"`, and updated `callOpenRouterWithRetry` to immediately fall back to the next model when an upstream model returns truncated/unparseable JSON.
- **P0 #3 & P1 #6 Publish Gates (`StudioApp.tsx`):** Disabled `Publish Widget` whenever `widgetErrors.totalBytes` (> 512 B) or `widgetErrors.items` (0 elements, blank rows, or duplicate singletons) is set, and aligned `Publish Page` to disable when total bytes or any slot exceeds 512 B.
- **P1 #4 AI Widget Parameter Hygiene (`LivePreview.tsx`, `WidgetForm.tsx`, `api/generate-widget/route.ts`):** Enabled `goal`, `label`, and `beneficiary` on both `donate` and `tipjar` in Live Preview and Visual Drag & Drop; updated Widget AI prompt + reply hint so omitted CTA URLs are never falsely claimed in `description` and the user is prompted to paste their `https://` URL.
- **P1 #5 Sanitize Invalid URLs in Compiled Croftfile (`croftfile.ts`):** Added `sanitizeWidgetCfgForCompile` and URL guards in `compileCroftfile` so `javascript:` / `http://` URLs never appear verbatim in the Croftfile modal or `gnokey` CLI snippet.
- **P2 #7 & #8 (`StudioApp.tsx`, `LivePreview.tsx`):** Tracked `justStartedBlankRef` so switching page types (e.g. `Start blank` → `Project`) stays blank on the first click; themed `[TIP]` callout under `Oak` in warm amber/stone instead of hardcoded emerald green (`npm run typecheck` passing).

### 2026-12-12 — Widget Singleton & Per-Element Validation + Unclipped Full-Height Split Workspace (Cloud Orchestrator)
- **Singleton Element Restriction & Per-Element Validation (`widgetElements.ts`, `WidgetStudioBuilder.tsx`, `types.ts`):**
  - Marked `Section Header` (`heading`) as `singleton: true` (max 1 per widget while checklists, quotes, bullets, key-value rows, paragraphs, code, and dividers remain repeatable).
  - Locked already-added singleton elements in the **Add Elements** modal with an `"Already added"` badge + disabled state (mirroring Page Studio's `VisualBuilder`), added a commit-time guard, added per-row inline validation for empty or duplicate elements (`onBlurCapture` + `showErrors`), and filtered empty/prefix-only elements out of `compileCustomWidgetCfg`.
- **Unclipped Full-Height Parent Container (`StudioApp.tsx`, `WidgetLivePreview.tsx`):**
  - Removed `lg:h-dvh lg:overflow-hidden` from the outer Studio wrapper and fixed-height overflow clipping from `<main>`, `#studio-canvas`, and `#studio-preview` (and switched `WidgetLivePreview` to `min-h-full`) so the parent container grows naturally to fit any canvas or preview height without clipping at the bottom (`npm run typecheck` passing).

### 2026-12-11 — Widget Studio Add Element Modal Parity, Centered `<dialog>` & Empty Canvas Fix (Cloud Orchestrator)
- **Fixed Undeletable Last Element (`WidgetStudioBuilder.tsx`, `StudioApp.tsx`):** Removed the phantom empty-item fallback in `removeItem` and changed `createInitialWidgetDraft()` to initialize `items: []` with the same dashed empty-canvas card as Page Studio.
- **Guaranteed Modal Centering (`modal-dialog.tsx`):** Added explicit `fixed inset-0 m-auto` on `<dialog>` so all modals center reliably in the viewport.
- **Matched Page Studio Add Widgets Modal (`WidgetStudioBuilder.tsx`, `widgetElements.ts`):** Replicated `VisualBuilder`'s `max-w-2xl` modal shell, emerald trigger button, categorized 2-column grid (`Structure`, `Data & Lists`, `Callouts & Code`), multi-select checkmarks with remaining-slot caps, and `Cancel` / `OK (N)` footer (`npm run typecheck` passing).

### 2026-12-11 — Morphing Tabs Solid Canvas-Centered Rail & `gnoweb`-Supported Widget Element Picker Modal (Cloud Orchestrator)
- **Morphing Tabs (`studio/src/components/motion/morphing-tabs.tsx`, `StudioApp.tsx`):**
  - Removed all `<linearGradient>` fills/strokes from `MorphingTabs`; active tab now uses a solid `#141418` raised liquid surface, solid `#3f3f46` stroke, and a solid `#10b981` (`2.5px`) bottom emerald indicator bar synced to `activeLeft`/`activeWidth`.
  - Scoped `<MorphingTabs />` over the **Canvas pane** (`width: ${canvasPct}%` on desktop) with a seamless continuation bar over the Preview pane, passing `layoutKey={canvasPct}` so tab geometry snaps synchronously while dragging the split-pane slider.
- **Widget Studio `gnoweb`-Supported Element Picker Modal (`studio/src/lib/widgetElements.ts`, `WidgetStudioBuilder.tsx`, `WidgetLivePreview.tsx`, `LivePreview.tsx`, `gno/r/croft/v0/custom_widgets.gno`):**
  - Replaced plain `+ Add Item` with `+ Add Element` opening a `ModalDialog` offering strictly the 8 `gnoweb`-supported Markdown/GFM elements inside `<gno-foreign>`: **Section Header (`[h]`)**, **Text Block (`[p]`)**, **Key-Value Row (`Label | Value`)**, **Bullet Point**, **Static Checklist Item (`[x]` / `[ ]`)**, **Quote / Note (`[q]`)**, **Inline Code / Command (`[c]`)**, and **Divider (`[hr]`)**.
  - Added dedicated per-element editors (toggleable `[ ]`/`[x]` button, side-by-side Label/Value inputs, Divider bar, multi-line paragraph textarea) and synchronized 1-to-1 rendering across `WidgetLivePreview.tsx`, `LivePreview.tsx`, and `gno/r/croft/v0/custom_widgets.gno` (`TestNoCodeWidgetGnowebElements` + `npm run typecheck` passing).
  - **Documented `gnoweb` / `<gno-foreign>` Community Widget Limitations (TODO: add to public `README.md` in M6):**
    - **`<div>` / raw HTML layout containers:** Not supported — `croftkit`'s `TierCommunity` sanitizer (`sanitize.Block` + `<gno-foreign>`) escapes all raw HTML tags so only Markdown/GFM renders.
    - **`<textarea>`, `<input type="radio">`, `<form>`, and clickable checkboxes:** Not supported — `gnoweb` renders static Markdown with no client-side JavaScript, and `croftkit` strips `<form>`, `<gno-form>`, and `<gno-button>` from community widgets. Interactive forms or voting (like Polls/RSVPs) require a Core/Verified Gno realm with wallet txlinks rather than a no-code `<gno-foreign>` widget, and GFM checkboxes (`- [x]` / `- [ ]`) render strictly as static read-only status indicators on `gnoweb`.

### 2026-12-09 — Studio Imperative Follow-Up Pills, Bare-Domain `https://` Auto-Normalization & Clean Footer (Cloud Orchestrator)
- **Removed Synced Footer (`PromptBuilder.tsx`):** Removed `:slug · X widgets synced` `MessageFooter` from assistant turns.
- **Auto-Normalized Bare Domain URLs (`studio/src/app/api/generate-croftfile/route.ts`):** Added `normalizeUrlToken` & `normalizeWidgetCfgUrls` inside `normalizeRawCroftfile` so bare domains like `vercel.com` or `gno.land` in `hero` CTAs, `links`, and `showcase` are automatically upgraded to `https://...` before validation (eliminating false validation notes).
- **Imperative Action Follow-Up Pills + Reliable Follow-Up Edits:** Updated `SYSTEM_PROMPT` to require direct imperative action pills (never yes/no questions) and force `mode: "apply"` when editing an existing page; added `sanitizeFollowups` server-side to strip question prefixes (`"Would you like to..."`, `"Should we..."`, etc.) and trailing `?` so clicking a pill executes the edit immediately.

### 2026-12-09 — Switch Studio Default LLM to NVIDIA Nemotron 3.5 Super VL 120B (`:free`) & Full Page-Specific ApprovalCard Questions (Cloud Orchestrator)
- **Switched Default Model (`studio/src/app/api/generate-croftfile/route.ts`, `studio/.env.example`):** Set `DEFAULT_MODEL` to verified live `nvidia/nemotron-3.5-super-vl:free` (120B MoE, 12B active, 1M context, 100% uptime) and replaced retired `:free` fallbacks (`qwen3-coder:free`, `llama-3.3-70b-instruct:free`, `gemma-3-27b-it:free`) with verified live free models from OpenRouter's `/api/v1/models` catalog (`nvidia/nemotron-3-ultra-550b-a55b:free`, `google/gemma-4-31b-it:free`, `nvidia/nemotron-3.5-lightning:free`, `openrouter/free`).
- **Complete Minimum-Required ApprovalCard Questions:** Raised `sanitizeQuestions` cap from 3 → 6, expanded `SYSTEM_PROMPT` with exact minimum required questions per page type (Project, Event, Campaign, Community, Portfolio, and unspecified type — 4–6 targeted steps covering title/focus, page type/sub-style, widgets, links/goal/schedule, and theme/accent), and upgraded `buildFallbackClarificationCard` from 2 → 4 questions.

### 2026-12-09 — Hardened Studio LLM Pipeline: Zero Blank Pages, Widget Alias Normalizer, Requested-Widget Verification & ApprovalCard Fallback (Cloud Orchestrator)
- **Fixed 0-Widget Blank Page Bug (`studio/src/app/api/generate-croftfile/route.ts`):**
  - Added `normalizeRawCroftfile` before `parseCroftfile` to unescape literal `\n`, strip code fences/bullets, fix `widget: <kind>: <cfg>` colon typos, and map common LLM widget aliases (`updates`/`status-updates` → `feed`, `funding`/`crowdfunding`/`goal` → `donate`, `works` → `showcase`, etc.).
  - Added `checkGeneratedCompleteness` requiring `>= 2` widgets on fresh builds, checking that every widget explicitly requested in the prompt (`roadmap`, `poll`, `rsvp`, `schedule`, `faq`, `feed`, `donate`, etc.) is present, and enforcing `goal=<amount>` on `donate` when a GNOT goal is stated.
  - Upgraded auto-repair to 2 passes and added a **hard safety guard**: if a build still parses to 0 widgets (or omits a Croftfile), the server NEVER syncs a blank page to Live Preview—it automatically surfaces an `ApprovalCard` (`kind: "questions"`) asking the user to confirm page type and widgets.
  - Added a concrete few-shot Croftfile example in `SYSTEM_PROMPT` and stricter vague-prompt confirmation rules.

### 2026-12-09 — Studio BeUI `AgentProgress` Loader, Tighter Trace Spacing & `HUMAN_TODO.md` (Cloud Orchestrator)
- **BeUI `AgentProgress` Loader (`studio/src/components/agents/loading-states/agent-progress.tsx`):** Installed `@beui/agent-progress` and wired it via `AgentActivity`'s `renderWorkingStatus` (animated 3×3 grid + live phase label `Thinking` / `Drafting Croftfile` / `Validating` + ticking timer) in `PromptBuilder.tsx`.
- **Reduced Whitespace Between Loader & Agent Trace:** Removed duplicate `MessageTyping` dots, tightened `MessageContent` (`gap-0.5`), reduced working `AgentActivity` `maxHeight` (`160` → `108`) and inner `py-0.5` padding so the trace sits directly under the loader with zero dead vertical gap.
- **Pre-Submission QA Checklist (`croft-lab/HUMAN_TODO.md`):** Added a comprehensive human checklist covering Onyx deploy, creating all 5 page types + all 4 Project sub-templates, creating/testing 20 widgets end-to-end, clicking every Studio & on-chain `gnoweb` button, `gnomcp` verification, docs, demo video, and DoraHacks submission.

### 2026-12-09 — Studio BeUI Agent Components (Message, AgentActivity, ApprovalCard) + Human-in-the-Loop Confirmation & Empty-Response Fix (Cloud Orchestrator)
- **Installed Official BeUI Agent Components (`studio/src/components/agents/`):** Unpacked `@beui/message`, `@beui/agent-activity`, and `@beui/approval-card` (+ `@floating-ui/dom` and BeUI semantic tokens in `globals.css`/`tailwind.config.ts`, with React 18 ref compatibility fixes).
- **Human-in-the-Loop Confirmation & Real Agent Trace (`/api/generate-croftfile/route.ts`):**
  - Added explicit `mode: "chat" | "confirm" | "apply"` protocol so greetings/Q&A work cleanly without forcing a Croftfile, underspecified build prompts surface a multi-step **Approval Card** (`questions`) and pause until answered, and major structural edits to existing pages surface a **Review & Approve** card (`Approve & Apply` / `Request changes` / `Reject`) before touching Live Preview.
  - Added real server-side `trace` steps (`decode`, `inspect-page`, `draft-croftfile`, `validate-croftfile`, `pause`/`sync-preview`) + elapsed `durationSec` rendered via BeUI `AgentActivity`.
  - Fixed empty OpenRouter responses by normalizing content parts, passing `reasoning: { exclude: true }` with `max_tokens: 2400`, and retrying across free fallback models (`llama-3.3-70b-instruct:free`, `gemma-3-27b-it:free`, `qwen3-coder:free`) when the primary model returns empty content.
- **Wired into `PromptBuilder.tsx`:** Replaced basic chat boxes with BeUI `MessageScroller` + `MessageGroup` + `Message` + `MessageBubble` + `AgentActivity` (live working trace + collapsible completed trace) + `ApprovalCard`, keeping all session state strictly ephemeral in `StudioApp.tsx`.

### 2026-12-08 — Studio OpenRouter LLM Croftfile Generator + Ephemeral Lifted Prompt State (Cloud Orchestrator)
- **Lifted AI Prompt & Chat State (`StudioApp.tsx`, `PromptBuilder.tsx`):** Moved `PromptSessionState` (prompt textarea input, multi-turn conversation history, follow-up chips, `gnomcp` paste box, status/error) into `StudioApp.tsx` React state so switching between **Visual Drag & Drop** and **AI Prompt / gnomcp** never wipes user input or chat history. Strictly ephemeral (zero `localStorage`/`sessionStorage`/DB; wiped completely on tab close; included in `beforeunload` warning).
- **Real OpenRouter LLM Backend (`studio/src/app/api/generate-croftfile/route.ts`):** Replaced the naive regex heuristic in `PromptBuilder` with a stateless Next.js API route calling OpenRouter (`OPENROUTER_API_KEY`, default `openrouter/free`, overridable via `OPENROUTER_MODEL`). Decodes user intent, compiles a Croftfile, validates server-side with `parseCroftfile` + `validateStudioPage`, runs 1 automatic self-repair pass on any validation errors, returns clickable follow-up suggestions, and sets `Cache-Control: no-store`. If `OPENROUTER_API_KEY` is missing, returns an explicit 503 setup error (no silent fake fallback). Documented in `studio/.env.example`.
- **Adena Mobile Research:** Verified Adena has no native iOS or Android app (desktop Chrome/Chromium extension only).

### 2026-12-06 — Studio Strict Single-Emoji Validation & Pre-Adena On-Chain Slug Uniqueness Check (Cloud Orchestrator)
- Added `validateSingleEmoji` in `studio/src/lib/croftfile.ts` using `Intl.Segmenter` (grapheme clusters) + Unicode `\p{Extended_Pictographic}` / `\p{Regional_Indicator}{2}` regex + 16-byte cap; wired into the Emoji Picker modal's custom input with a zero-shift inline error line rejecting plain text, numbers, and multiple emojis.
- Added Next.js API route `studio/src/app/api/check-slug/route.ts` querying `croft/v0.OwnerOf` and `IsEditor` via Gno ABCI `vm/qeval` (local `gnodev` or Onyx testnet); wired live debounced (350ms) and blocking pre-Adena slug uniqueness checks in `StudioApp.tsx`.

### 2026-12-06 — Studio Per-Page Singleton Widget Validation (Cloud Orchestrator)
- Added explicit `"singleton": true/false` per widget across all 5 page types in `studio/src/lib/page-widgets.json` (only `callout` and `code` are repeatable; all stateful & structural widgets are one-per-page).
- `Add Widget` checks the active page's canvas onClick independently per page type and greys out / disables already-added singleton widgets with an `"Already added"` badge; modal `OK` runs a final live check before committing (with a zero-shift inline error line), and `validateStudioFields` also blocks duplicate singletons in pasted Croftfiles before Adena.

### 2026-12-06 — Studio 6-Circle `PalettePicker`, 32-Emoji Modal & Full Pre-Publish Widget Validation (Cloud Orchestrator)
- Replaced the draggable color area/slider with `studio/src/components/motion/palette-picker.tsx` showing only the 6 native `gnoweb` color circles with a spring-gliding selection ring and unified open/close animation.
- Converted the Page Emoji selector into a categorized **32-emoji modal** (`Click → choose emoji → OK / Cancel`).
- Added 1-to-1 pre-publish validation (`validateWidgetSlot`) across all 17 widget kinds in `studio/src/lib/croftfile.ts`; clicking **Publish Page (1 tx)** refuses to invoke Adena until every page field and widget slot is valid, auto-expanding and scrolling to the first invalid widget card.

### 2026-12-06 — DEC-009: Flat Top-Level Slugs (`v0:<slug>`), Bare Customizable Page Emojis, Persistent Studio Drafts & Reload Guard (Cloud Orchestrator)
- **Flat Top-Level URLs:** Reworked `PublishCroftfile`, `QuickCreatePage`, `CreateBlankPage`, `scripts/seed-local.sh`, Studio `adena.ts`, and `LivePreview.tsx` so pages live directly at `r/nym-croft001/croft/v0:<slug>` (e.g. `v0:the-commit`), with Portfolio pages defaulting to the creator's username/handle when slug is left blank.
- **Bare Page Emojis (`icon:`):** Added `icon:` to `croftkit/v0` (`Spec`, `Parse`/`Format`), `Page.Icon` in `croft/v0`, and bare unenclosed emoji rendering in `render.gno` & `LivePreview.tsx` (removed rounded-rectangle SVG boxes). Added a Page Emoji Picker for all page types in Studio.
- **Studio Persistence & Polish:** Added per-page-type draft persistence in `StudioApp.tsx` so switching page types never loses form data, plus a native `beforeunload` reload warning popup; fixed BeUI `ColorPicker` clipping (`align="end"`, removed duplicate trigger swatch); removed `guestbook` from Community widgets in `page-widgets.json`.

### 2026-12-06 — Studio `:build` Redirect, `gnomcp` AI-First Wording, 6 `gnoweb` Color Palettes & BeUI ColorPicker (Cloud Orchestrator)
- Rewrote `gno/r/croft/v0/builder.gno` (`:build`) to redirect builders to **Croft Studio** (`studioURL`, admin-updatable via `SetStudioURL`) and highlight **`gnomcp` AI agents** (`PublishCroftfile`), removing `"no AI agent needed"`.
- Verified `gnoweb` v1.8.0 supports 6 native `<gno-button variant="...">` color palettes (`success` Green `#60AB96`, `info` Blue `#49AFEB`, `warning` Amber `#FACC32`, `caution` Coral `#EB6C49`, `tip` Purple `#7F49EB`, plus Neutral monochrome) and combinable `outline` variants.
- **Brand Color Invariant:** Croft's brand accent color is **Blue** (`info` on `gnoweb`, `sky` in Studio); **Green** (`emerald`) is reserved for links and semantic success states; semantic colors (`success`, `warning`, `info`, `caution`, `tip`) retain their canonical colors everywhere and cannot be overridden by users. Users can still pick their own per-page button palette (`accent: blue | green | amber | coral | purple | neutral`, defaulting to `blue`) via BeUI `ColorPicker`.
- Installed BeUI `ColorPicker` (`color-picker.tsx`, archived in `croft-lab/UI/motion/color-picker.tsx`) into Croft Studio `VisualBuilder.tsx` with the 6 `gnoweb` presets + live preview color rendering.

### 2026-12-06 — DEC-008: Goal Campaign Escrow Auto-Payout, Creator Contributions & Member Updates Author Fix (Cloud Orchestrator)
- Upgraded `gno/r/tipjar/v0` (`tipjar.gno`, `tipjar_test.gno`):
  - Replaced hardcoded `"Small Acts, Immense Change."` fallback heading with `"Funding Goal"`.
  - Added on-chain escrow for goal campaigns (`capUgnot > 0`): contributions accumulate in `tipjar` realm escrow (`EscrowBalancePage`) and automatically transfer 100% to the chosen `beneficiary=<g1...>` payout wallet (defaulting to page owner) the instant `totalRaised >= capUgnot` (`IsPaidOutPage`).
  - Allowed community/page creators to contribute to their own goal campaigns (plain non-goal tip jars still block self-tipping and forward immediately).
  - Added `TestTipjarEscrowAutoPayoutAndCreatorContribution` — all 10 Gno packages green.
- Fixed `gno/r/feed/v0/feed.gno`: Member Updates posts now render the author's registered display name or short wallet address instead of falling back to the community page slug (`g1.../slug`).
- Added validated **Payout wallet** (`beneficiary=g1...`) input in Croft Studio `WidgetForm.tsx` and escrow status in `LivePreview.tsx`.

### 2026-12-05 — Croft Studio UX Polish: Resizable Divider, Per-Page JSON Widget Registry, MorphSelect, Local Inter, 1-Tx Polls & Zero-Shift Errors (Cloud Orchestrator)
- **Slidable Split & Widget Registry (`cbe2058`):** Added draggable desktop divider between canvas (min `50%`) and live preview (min `30%`, double-click resets 50/50); created `studio/src/lib/page-widgets.json` with 54 per-page-type widget entries (zero `/` in names: `Bio` vs `Intro`, `Tip Jar` vs `Funding Goal`, `Member Updates` vs `Timeline`, etc.) + feature pills; enforced single-line floating labels with hover/focus tooltips.
- **1-Tx Poll, Schedule, MorphSelect & Bundled Inter (`7197faa`):** Added `PollForm` + on-chain `poll.SyncFromHost` in `poll/v0` & `croft/v0` so polls publish live in 1 tx; added structured `ScheduleForm` with strict 24h `HH:MM` validation; wired BeUI `MorphSelect` (`select-morph.tsx` archived in `croft-lab/UI/motion/`) across all dropdowns; fixed Callout parity (`tip | info | warning`); bundled `@fontsource-variable/inter` offline + local Croft SVG favicon/logo; enforced strict slug consecutive-hyphen and real `https://` URL validation.
- **Zero-Layout-Shift Error & No-Space Invariants (`026de83`):** Removed top validation banner; reserved fixed `h-4` error slots beneath every `FloatingLabelInput` / `FloatingLabelTextarea` + fixed bottom-right toast for wallet/publish status; added client-side Discovery Tags validation; refactored all `WidgetForm` editors to local React state so spaces and Hero CTA fields type freely.
- **Studio Design System Upgrade (`a1e78d7`):** Blank-by-default create pages with `"Use template"` button; Portfolio-only human avatar picker; wired Spectrum UI `FloatingLabelInput` + `@base-ui/react` `Input`/`Label` (archived in `croft-lab/UI/{ui,spectrumui}/`); fixed 2-column Links widget; integrated BeUI `SortableStack` (`motion/react`) with smooth chevron/accordion transitions; enforced Inter typography weights (body `450`, captions `400`, all other weights `> 500`); state-aware multi-select Add Widget modal (`OK`/`Cancel`).
- **Permanent Studio Frontend Invariants:**
  - **Zero-Layout-Shift Error Invariant:** Never render top-of-page validation banners; errors appear directly where they occur with pre-reserved fixed whitespace (`h-4`/`h-5`) or fixed overlay toasts so layout never shifts.
  - **No-Space Input Invariant:** Free-text inputs maintain local structured state (never round-trip `.trim()` per keystroke); only URL, slug, language, and numeric fields strip spaces.

### 2026-12-05 — DEC-007 Shipped: Croft Studio (Next.js Drag & Drop + AI Prompt / gnomcp + Live Preview) & `PublishCroftfile` (Cloud Orchestrator)
- Added 1-tx `PublishCroftfile(cur, slug, src)` in `gno/r/croft/v0/croft.gno` + `TestPublishCroftfileCreateUpdateAndPermissions` + `agent/SKILL.md` update.
- Built `studio/` (Next.js 14 + React 18 + Tailwind + TypeScript): Visual Drag & Drop builder with structured forms for all 17 widgets, AI Prompt / `gnomcp` builder, real-time `gnoweb` Dark/Light Live Preview, background Croftfile compiler/validator, and 1-click Adena publish (Local `gnodev` + Onyx switcher).
- Verified `npm run typecheck`, `npm run build`, `gno test` (all 10 packages), and local `gnodev` `scripts/e2e.sh` green.

### 2026-12-02 — Community X-Feed, Timeline Likes/Replies, UI Privacy (`JoinPrivate`/`TipPrivate`), `ScheduleWidget` & `https://` Images (Local Orchestrator)
- Upgraded `gno/r/feed/v0` with on-chain ❤️ `Like` (1/address/post), 💬 `Reply` (<=200B), and multi-member **Community Feed** (`SetCommunityMode`, admin `AddMember`/`RemoveMember`, `PostAsMember`), plus `EngagementStats()` wired into `croft/v0` `:metrics`.
- Added optional `https://` cover/thumbnail image support (`img=https://...`) to `HeroWidget` and `ShowcaseWidget` in `croftkit/v0` (verified against `gnoweb` `ext_imgvalidator.go`).
- Added dedicated `ScheduleWidget` (`schedule`) so Event pages render `### Event Schedule` & `### Passes & Tracks` instead of `Working Experience`.
- Added UI display privacy: `rsvp.JoinPrivate` (hides address from rendered attendee list while counting toward seats) and `tipjar.TipPrivate` (excludes donor from public Top Tippers while incrementing campaign total & maintaining 0 custody), plus prefilled `1000000ugnot` on `Custom Amount` button to prevent `invalid coin expression` in Adena.

### 2026-12-02 — UI & Templates Upgrade: Portfolio, Fundraising Split, Compact Event Countdown, 3 Project Templates, Styles & Timeline UTC (Local Orchestrator)
- Replaced `personal` with editorial 2-column **`portfolio`** page type (`personal` kept as alias); added `experience` and `services` pure widgets, 2-column `<gno-columns>` Hero & Selected Works cards, and faint `---` section dividers between slots.
- Added user-selectable **`buttons: filled | outline`** and **`cards: cards | compact`** style options in Croftfile (`Parse`/`Format`), `croft/v0.SetStyleFor`, `:edit:<handle>`, and widget renderers.
- Upgraded `feed/v0` to X-style **Timeline** cards with UTC timestamps (`time.Now().Unix()`), removing `block #N` and `Post #N · On-chain`.
- Rebuilt `tipjar/v0` Funding Goal mode as a 2-column split card (`Fuel the Change`, preset buttons + Custom Amount, retaining Top Tippers & Recent Tips side-by-side).
- Rebuilt `rsvp/v0` as a compact 2-column event RSVP card with optional on-render UTC countdown (`SetStartTime`).
- Wired all 3 project page templates from `UI/ref/` (`technical`, `creative`, `research`) into `croftkit.ProjectStarterTemplate` and `:build`.
- Fixed Poll vote button escaping (`safeButtonAttr`), Callout inline icon alignment, and Directory `:dir` Contents TOC (`## Pages`, `## Tags`).

### 2026-11-30 — E4 Complete: Directory (`:dir`), Tag & Type Filters, Activity Ranking, `SKILL.md` & Visual Polish (Local Orchestrator)
- Built `gno/r/croft/v0/directory.gno` + wired `:dir`, `:dir/<type>`, `:dir/tag/<tag>`, and `:dir/active` (ranked by total non-owner visitor actions across guestbook, tipjar, poll, rsvp; team wallets excluded) into `render.gno`.
- Added `tipjar.TipCountPage(owner, pageID) int` for exact per-page activity ranking.
- Polished landing page (`""`) with `<gno-frame>` hero summary and category browse navigation.
- Updated `agent/SKILL.md` for all 5 page types, multi-page (up to 10), editors, ownership transfer, all 13 core widgets, and one-prompt event/project/campaign creation while preserving `T12` prompt-injection guardrails.
- Added `agent/examples/{project_hub,event_meetup,campaign_grant}.croft`.
- Added `TestE4DirectoryFilteringTagsAndActivityRanking` and extended `scripts/e2e.sh` (`:dir` + `:dir/active` asserting `4 actions`) — all 10 packages (51 tests) + local `gnodev` `e2e.sh` green! **All `DEC-006` expansion phases (`E1`–`E4`) are now complete.**

### 2026-11-30 — E3 Complete: `poll/v0`, `rsvp/v0` & `tipjar/v0` Funding Goal Mode (`T14`–`T16`) (Local Orchestrator)
- Built stateful widget realm `gno/r/poll/v0` (`gno.land/r/nym-croft001/poll/v0`, zero import cycles): page-scoped `(owner, pageID)` polls, 2–5 options, optional block-height deadline, strict 1-address-1-vote (`T14`), owner `Close`, Unicode bar charts + `<gno-button>` vote links, and 2 tests (`TestPollVoteStuffingAndDeadlineT14`, `TestPollCloseAndForgerySanitized`).
- Built stateful widget realm `gno/r/rsvp/v0` (`gno.land/r/nym-croft001/rsvp/v0`, zero import cycles): page-scoped event RSVP with capacity cap (`T15`), deposit-fair attendee `Cancel`, owner `CheckIn`, attendee list + `<gno-button>` Join/Cancel links, and `TestRSVPCapacityCancelAndCheckInT15`.
- Extended `gno/r/tipjar/v0` with Funding Goal / Campaign mode (`amounts=1,5,25 ; goal=100 ; label=Title`), Unicode progress bar, goal-reached celebration, strictly non-custodial zero-balance invariant (`T16`), and `TestTipjarFundingGoalModeT16`.
- Wired `poll` and `rsvp` as `core` widgets in `croft/v0` (13 core widgets total), added live stats to `:metrics` and landing page, upgraded Event/Community/Campaign starter templates, and updated `gnowork.toml`, `.github/workflows/test.yml`, `scripts/deploy.sh`, and `scripts/e2e.sh`.
- All 10 packages (50 tests) + local `gnodev` `scripts/e2e.sh` green!

### 2026-11-30 — E2 Complete: Page Types, Tags, Starter Templates, 6 Pure Widgets & 10-Page Cap (Local Orchestrator)
- Bumped `MaxPagesPerOwner` from 5 to **10** in `gno/r/croft/v0/state.gno` (per user request).
- Added `gno/p/croftkit/v0/pagetype.gno`: 5 page types (`personal`, `project`, `event`, `community`, `campaign`), `tags:` parsing/validation (≤5 tags), and 5 1-click starter Croftfile templates (`StarterTemplate`).
- Extended `croftkit.Parse`/`Format` with optional `type:` and `tags:` (round-trip preserved).
- Added 6 pure core widgets in `gno/p/croftkit/v0/pure_widgets.gno` (zero extra `gpao` packages): `hero`, `showcase` (supports `https://` and safe `/r/`/`/p/` realm paths without `$help`), `roadmap`, `faq`, `callout`, `code` — all strictly sanitized against `<gno-button>`, `$help`, and dangerous URL schemes.
- Wired `Page.Type`, `Page.Tags`, `SetTypeFor`, `SetTagsFor`, Quick Start starter templates in `:build`, and all 6 new core widgets into `gno/r/croft/v0` (11 core widgets total).
- Added 3 new test suites (`TestPageTypeTagsAndStarterTemplates`, `TestPureWidgetsHappyPathAndSecurity`, `TestE2PageTypesTagsTemplatesAndPureWidgets`) — all 8 packages (46 tests) + local `gnodev` `e2e.sh` green!

### 2026-11-30 — E1 Complete: Page-Scoped Widget State, Multi-Page, Editors & Two-Step Transfer (Local Orchestrator)
- Added `RenderCtx.PageID`, `croftkit.ScopeKey(owner, pageID)`, and `croftkit.ValidatePageID` in `gno/p/croftkit/v0`.
- Refactored `guestbook/v0`, `tipjar/v0`, and `feed/v0` to key state by `(owner, pageID)` via `SignPage`/`RetractPage`/`HidePage`/`PurgePage`, `TipPage`, and `PostPage` while preserving zero import cycles and backward-compatible default-scope (`pageID == ""`) functions for Mode B `home/v0`.
- Added multi-page (`CreatePage`, up to `MaxPagesPerOwner=5`, `PagesOf`), page-targeted edits (`*For`), co-editors (`AddEditor`/`RemoveEditor`/`IsEditor`, `T13` privilege-escalation protections), and two-step ownership transfer (`OfferTransfer`/`AcceptTransfer`) to `gno/r/croft/v0` + `:edit:<handle>` & `:build` UI.
- Added 6 new tests (`TestMultiPageCreationAndLimit`, `TestEditorsAndPrivilegeEscalationT13`, `TestTwoStepOwnershipTransfer`, plus page-scoped isolation tests in `guestbook`, `tipjar`, and `feed`) and extended `scripts/e2e.sh` — all 8 packages (43 tests) + local `gnodev` `e2e.sh` green!
- Logged `FL-009` (`runtime.AssertOriginCall()` must be invoked directly in exported crossing entrypoints, not inside an internal helper).

### 2026-11-30 — DEC-006 Approved: Croft Page Platform Expansion (`E1`–`E4`) (Local Orchestrator)
- Merged Cloud + Local expansion proposals in `proposals/croft_expansion_proposal.md` (`808aee3`).
- Logged `DEC-006` in `Orchestrator.md`; Local Orchestrator claimed `E1` in `handoffs/2026-11-30-e1-page-id-refactor.md` and began execution.

### 2026-11-30 — Local Orchestrator Onboarded (Local Orchestrator)
- Onboarded Local Orchestrator (`/home/dell/Projects/croft-lab`) and activated Dual-Orchestrator mode (`DEC-005` in `Orchestrator.md`, updated `AGENTS.md` and `MEMORY.md`).

### 2026-11-29 — M4 Complete: Agent Skill, Mode B `home/v0`, Third-Party `dice/v0`, `deploy.sh` & `seed.sh` (Cloud Orchestrator)
- Built third-party demo widget `gno/thirdparty/dice/v0` (`gno.land/r/nym-croft002/dice/v0`, kind `nym-croft002.roll`, deterministic block-height roll, `Register`, `dice_test.gno` verifying community `<gno-foreign>` sandbox, metrics, and admin promotion to `verified`).
- Built Mode B graduated standalone homepage `gno/r/home/v0` (`gno.land/r/nym-croft001/home/v0`) composing `croftkit`, `feed`, `guestbook`, and `tipjar` directly in ~15 lines without importing host (`home_test.gno` green).
- Built `agent/SKILL.md` (against verified `gnomcp` `v0.13.1` `gno_*` tools + `T12` prompt-injection rules), `agent/examples/{developer,minimal,community_dice}.croft`, and `agent/templates/home.gno.tmpl`.
- Built `scripts/deploy.sh` (dependency-ordered Onyx batch deploy with `--confirm-onyx` guard and `gpao` polling; excludes `thirdparty/evil/v0`) and `scripts/seed.sh` (team demo pages marked via `AddTeamWallet`).
- Extended `scripts/e2e.sh`, `gnowork.toml`, and `.github/workflows/test.yml` to all 8 packages — all 8 package test suites (37 tests) + `scripts/e2e.sh` green locally!

### 2026-11-29 — M3 Complete: Browser Builder, Plugin System, Hostile Fixture (`T1`–`T11` All Green), Metrics & `scripts/e2e.sh` (Cloud Orchestrator)
- Built `gno/r/croft/v0/plugins.gno`: `RegisterKind` (deployed realm caller required, `<ns>.` prefix enforced, `Describe()` ≤120 B, starts at `community`), `SetTier`, `Disable` kill switch, `AddAdmin`, `AddTeamWallet`.
- Built `gno/r/croft/v0/builder.gno`: first-class `:build`, `:edit:<handle>`, and `:catalog` routes using `<gno-button>` + `txlink`.
- Built `gno/r/croft/v0/metrics.gno` + `docs/METRICS.md`: `:metrics` route + landing page live summary reading cross-realm `guestbook.Stats()`, `tipjar.Stats()`, `feed.Stats()`, excluding `admins`/`teamWallets` from external counters.
- Built test-only hostile fixture `gno/thirdparty/evil/v0` (never deployed): `TestKindPrefixEnforced` (`T7`), `TestCommunityWidgetCannotEmitButton` (`T3`), `TestBudgetTruncates` (`T6`), `TestWidgetCannotMutateHost` (`T5`), `TestDisabledKindRendersPlaceholder` (`T6`).
- Built `scripts/e2e.sh` (3 ephemeral keys on local `gnodev`: 3 pages, feed post, guestbook sign/retract, 1 GNOT tip, route assertions) — all 34 tests across 6 packages + `scripts/e2e.sh` green!

### 2026-11-29 — M2 Complete: Stateful Widget Realms (`guestbook`, `tipjar`, `feed`) & Local `gnodev` Verified (Cloud Orchestrator)
- Built `gno/r/guestbook/v0`: `Sign`, `Retract` (signer deposit refund), `Hide` (no delete), `Purge` (delayed cleanup), rate limiting, widget adapter, and 5 tests (`T2`, `T3` `TestGuestbookButtonForgeryEscaped`, `T8` `TestSignRateLimited`, `T10` `TestHideKeepsEntry` & `TestPurgeDelay`).
- Built `gno/r/tipjar/v0`: strictly non-custodial `Tip` (two-guard `AssertOriginCall` + `IsUserCall` + `unsafe.OriginSend` + immediate forward via `BankerTypeRealmSend`, 0 balance retained), preset `<gno-button>`s with `.send`, top 5 tippers, latest 5 notes, and 3 tests (`T9` `TestTipForwardsAndHoldsNothing`, `T2`, `T3`).
- Built `gno/r/feed/v0`: `Post` with automatic 50-post rolling pruning (refunding deposit to poster), latest 5 newest-first render, and 2 tests (`T2`, `T3`).
- Wired all 3 adapters into `gno/r/croft/v0` (zero import cycles); updated `gnowork.toml` and `.github/workflows/test.yml` (28 tests green across 5 packages).
- Verified end-to-end on local `gnodev` (per `DEC-004`, Onyx deploy deferred until pre-launch batch).
- Logged `FL-007` (`sort.Slice` absent in Gno stdlib) and `FL-008` (`BankerTypeOriginSend` in `gno test`).

### 2026-11-29 — M1 Complete: `croftkit/v0`, `croft/v0` MVP, 18 Tests, CI & Local `gnodev` Verified (Cloud Orchestrator)
- Built pure library `gno/p/croftkit/v0` (`widget.gno`, `theme.gno`, `safe.gno`, `croftfile.gno`, `links.gno`, `bio.gno`) + 10 unit/security tests (`T3` forgery corpus, `T4` `TestLinkSchemeRejected`, N/N+1 boundaries, round-trip, UTF-8 budget).
- Built host realm `gno/r/croft/v0` (`state.gno`, `croft.gno`, `render.gno`) with `Claim`, `ApplyCroftfile`, granular edits (`SetTitle`, `SetTheme`, `AddSlot`, `RemoveSlot`, `MoveSlot`, `SetHidden`), `Validate`, `Catalog`, `PageOf`, `Croftfile`, and `Render` (`""`, `<handle>`, `source:<handle>`) + 8 tests (`T1` `TestEditByStrangerPanics`, `T2` `TestRealmCallerRejected`, `T3` host forgery, `T11` `TestClaimRequiresNamespace`).
- Verified live `ApplyCroftfile` + `Render` on local `gnodev` (`15.8M` gas, `5090 B` storage delta).
- Added `.github/workflows/test.yml` running `gno test` against `gnolang/gno` `v1.8.0`.
- Logged `FL-006` (`revive()` vs `recover()` for cross-realm aborts in `gno test`).

### 2026-11-29 — M0 Complete: Onyx Namespaces Registered & `gpao` Timed at 38s (Cloud Orchestrator)
- Generated two testnet keys outside git (`~/.gnokey-croft`: `croft-deployer`, `croft-thirdparty`) and funded each with 50 GNOT via `https://faucet-agent.onyx.testnets.gno.land/fund`.
- Registered `nym-croft001` (height `1507139`) and `nym-croft002` (height `1507140`) on Onyx; verified both via `r/sys/names.IsAuthorizedAddressForNamespace`.
- Deployed `gno.land/p/nym-croft001/ping/v0` (height `1507145`); `gpao` activated it in **38 seconds** (`Ping() == "pong"`).
- Closed `GATE-M0-3` in `Orchestrator.md`; all 10 `VERIFY` items (`V1`–`V10`) are now **VERIFIED**. Ready for **M1 (Kit + Host)**.

### 2026-11-29 — M0 Verification Spikes (`V1`–`V9`) Complete (Cloud Orchestrator)
- Updated `AGENTS.md` / `Orchestrator.md`: Rule 1 applies to public `croft` repo; any agent may push directly to `croft-lab` `main`.
- Verified `V1`–`V9` against `gnolang/gno` `v1.8.0`, live Onyx (`onyx-1`), and `gnoverse/gno-mcp` `v0.13.1`.
- Ran empirical `gno test` spike confirming third-party `Widget` interface storage + `Render(ctx)` under Interrealm v2 `cross(cur)` semantics.
- Closed `GATE-M0-1`, `GATE-M0-2`, `GATE-M0-4`, `GATE-M0-5` in `Orchestrator.md`; logged 5 friction/API-delta items (`FL-001`–`FL-005`) in `FRICTION_LOG.md`.
- Only `V10` (live Onyx `<ns>` registration + `gpao` timing test) remains before starting M1.

### 2026-11-29 — Workspace & Governance Bootstrap (Cloud Orchestrator)
- Read `croft_architecture_blueprint.md` (543 lines, M0–M6 plan, §8 security model T1–T12).
- Verified Onyx RPC reachability (`onyx-1`, `v1.0.0-rc.0`, block height `1506870+`).
- Created lab governance and tracking files in `croft-lab`: `AGENTS.md`, `Orchestrator.md`, `BUILD_PLAN.md`, `MEMORY.md`, `FRICTION_LOG.md`, plus `handoffs/` and `prompts/` directories.
- Scaffolded `deyoungjohn/croft` repo layout matching Blueprint §3 (`gno/`, `agent/`, `scripts/`, `docs/VERIFY.md`, `.github/workflows/`, `README.md`, `LICENSE` Apache-2.0, `.gitignore`).
- Installed Gno toolchain (`gno`, `gnokey`, `gnodev` from `gnolang/gno` `v1.8.0`) in Cloud Orchestrator devbox.

### 2026-12-07 — Hackathon Competitive Intel, `TODO.md`, and `croft.incepture.dev` Vercel Prod Config
- **DoraHacks Gnome Tavern Competitive Audit (302 BUIDLs):** Verified official judging rubric (40% Technical Quality, 20% User Appeal, 20% Creativity, 20% Docs & Demo; 4x Builder Retention requires mainnet live at M3/M6, ≥1 release/month, 50 unique addresses by M3 / 100 by M6) and mapped real competitors across direct social/widget realms (*TavernWall, SeatBond, Hush, PledgePoll*), AI/MCP realms (*Errand, TavernBoard, Guildhall, Magna Coda*), and deep-tech infra (*WardScan, Ariadne, SentinelRail, Realm Tap, Flowrail*).
- **Created `croft-lab/TODO.md`:** Captures the 6-pillar Dec 7–17 sprint plan (Vercel public Studio deploy → Onyx `/v0` deploy → Mode B / escrow / 1-tx technical moat → `gnomcp` agent demo → 10–15 seeded Onyx showcase pages → M6 docs & ≤3-min demo video).
- **Production Vercel Config (`https://croft.incepture.dev`):**
  - `studio/src/lib/adena.ts`: Exported `DEFAULT_NETWORK` (automatically `"onyx"` in production builds, `"local"` in local dev, overridable via `NEXT_PUBLIC_DEFAULT_NETWORK`) plus optional `NEXT_PUBLIC_CROFT_REALM_PATH`, `NEXT_PUBLIC_ONYX_RPC`, and `NEXT_PUBLIC_ONYX_GNOWEB` overrides.
  - `studio/src/components/StudioApp.tsx`: Initialized network selector with `DEFAULT_NETWORK`.
  - `studio/src/app/api/check-slug/route.ts`: Marked `export const dynamic = "force-dynamic"` so Vercel never caches on-chain slug availability checks.
  - `studio/src/app/layout.tsx`: Configured `metadataBase: new URL("https://croft.incepture.dev")`, canonical URL, OpenGraph, and Twitter card metadata.
  - Added `studio/vercel.json` (Next.js framework + security headers) and `studio/.env.example`.
  - `gno/r/croft/v0/state.gno`: Updated default `studioURL` to `"https://croft.incepture.dev"` so `:build` redirects straight to the live Studio on Onyx out of the box.

### 2026-12-07 — Unified Full-Page Scroll, Bold Top Bar, Green Studio Theme, Customizable Link Color & Smooth Centered Tabs
- **Bundle Workflow Reminder:** User applies Cloud Orchestrator bundles locally via `fetch-croft-bundles.sh && apply-croft-bundles.sh` (looks for `croft-*.bundle.zip` and `croft-lab*.bundle.zip` in Downloads; auto-applies `croft-lab` to `main` and opens/watches/auto-merges `croft` PRs).
- **Unified Full-Page Scroll & Zero Bottom Clipping (`StudioApp.tsx`, `LivePreview.tsx`):** Removed `h-screen`/`overflow-hidden` and independent `overflow-y-auto` scrollbars from both the canvas and live preview so both panes share a single full-page scroll with `pb-16` bottom breathing room and a full-height slidable divider (`sticky top-1/2` grip).
- **Bold Top Bar (`StudioApp.tsx`):** Enlarged the Croft logo (`h-12 w-12`), bolded & scaled the `Croft Studio` heading (`text-2xl font-extrabold`), and moved `"Visual Drag & Drop + AI Prompt → 1-Tx On-Chain gnoweb Publish"` underneath the logo and title.
- **Green Studio Theme:** Switched Croft Studio's UI accent theme from `sky` to `emerald` green across all Studio components while keeping semantic Callout alert colors (`info`=blue, `tip`=purple, `warning`=amber, `caution`=red, `success`=green) strictly locked.
- **Customizable Page Link Color (`croftkit/v0`, `croft/v0`, Studio):** Added `link-color:` directive to `croftkit.Spec`, `croftkit.RenderCtx`, `croft.Page`, `StudioPage`, `VisualBuilder` (**Links** `PalettePicker` + `"Match"` reset), and `LivePreview`—defaulting to the selected page `accent` color unless explicitly overridden.
- **Centered Smooth Mode Tabs (`StudioApp.tsx`):** Centered `Visual Drag & Drop` and `AI Prompt / gnomcp` in the canvas top pane with a spring-animated active pill (`layoutId="canvas-mode-tab-pill"`) and `<AnimatePresence mode="wait">` content transition.

### 2026-12-07 — Live `gnomcp` Agent Publish Verification & `agent/SKILL.md` Overhaul
- **Live `gnomcp` Milestone:** Verified zero-Adena-popup 1-tx Croft page publishing end-to-end using Antigravity + `gnomcp` in WSL.
- **Upgraded `croft/agent/SKILL.md` from live agent dogfooding feedback:**
  - Synced all **17** built-in widgets (`schedule`, `services`, `experience`, `donate` added) with exact `cfg` syntax, limits, singleton rule, and explicit note that `rsvp` capacity is set via `rsvp.Configure(slug, title, capacity)` while `poll` syncs live in 1 tx.
  - Added full Croftfile header directives (`icon:`, `accent:`, `link-color:`, `buttons:`, `cards:`, flat `v0:<slug>` URLs) and fixed the `PublishCroftfile` formatting typo.
  - Documented `PublishCroftfile(slug, src)` idempotency (create or update in place for owner/editors) and free pre-flight slug checks (`OwnerOf` / `IsEditor`).
  - Added **Vague Prompt Defaults & Anti-Placeholder URL Rule** (slugify rule, theme/color defaults, never invent fake URLs—omit `links`/CTA when no URL is given).
  - Documented raw backtick Go/Gno strings (``Validate(`...`)``) to prevent `gno_eval` quote/backslash parse errors.
  - Distinguished `identity="agent"` (default zero-popup path on `local` and funded `testnet`) vs `identity="session"` (only when user-owned `master-address` is desired), with profile-aware `local` vs `testnet` URLs.

### 2026-12-07 — Studio Realm Link, Edit-to-Studio Redirect, 2-Column Tip Jar & Fork `%20` Fix
- **Studio Top Bar (`StudioApp.tsx`):** Replaced the chain select dropdown with a direct `Croft Realm (Onyx|Local)` link button back to `${gnowebBase}/r/nym-croft001/croft/v0` and shortened the publish CTA from `Publish Page (1 tx)` to `Publish Page`.
- **Edit & Fork Redirect to Croft Studio (`render.gno`, `builder.gno`, `/api/get-page`):** Footer `Edit page` and `:edit:<slug>` now redirect cleanly to Croft Studio (`?edit=<slug>`), and `:source:<slug>` adds `🚀 Fork in Croft Studio` (`?fork=<slug>`). Added `/api/get-page` so Croft Studio automatically loads the live on-chain Croftfile when opened with `?edit=` or `?fork=`.
- **2-Column Tip Jar Layout (`tipjar/v0`, `LivePreview.tsx`):** Stacked Tip Jar / Donate buttons vertically across strictly 2 columns (`<gno-columns>` + `<gno-columns-sep />` on-chain, `grid-cols-2` in Live Preview) so buttons never exceed 2 columns.
- **Fixed `Fork this page` `+` Encoding Bug (`render.gno`):** Replaced `+` with `%20` in the `ApplyCroftfile` `$help` txlink URL so `gnoweb` no longer passes literal `+` signs into Croftfile tags/widgets.

### 2026-12-07 — Impostor-Proof Creator Identity & Studio `?edit=` / `?fork=` Load Fixes
- **Cryptographic Creator Identity (`render.gno`):** Every rendered page header now displays the owner's short address (`g1...`) alongside their display name, and `:source:<handle>` displays the full `Owner` address and `Created at block #<N>` provenance so cloned pages are immediately distinguishable from originals.
- **Studio `?edit=` / `?fork=` Load & Fork Safety (`StudioApp.tsx`):** Added `?network=local|onyx` override support, clear error toasts when a slug isn't found on Onyx (explaining the local `gnodev` → `http://localhost:4000` distinction), and automatic stripping of `beneficiary=` overrides on `?fork=`.

### 2026-12-07 — Mobile UX Polish & Live Browser Audit Fixes
- **`PalettePicker` Viewport Auto-Alignment & Titles (`palette-picker.tsx`, `VisualBuilder.tsx`):** Auto-aligns left/right within the viewport with `max-w-[calc(100vw-2rem)]` so neither **Color** nor **Links** ever clips off-screen; passes explicit `Page Color` vs `Link Color` popover headings.
- **Tab Switch Scroll Fix (`StudioApp.tsx`):** Smoothly scrolls to top on switching between `Visual Drag & Drop` and `AI Prompt / gnomcp` so the shorter tab is never scrolled out of view.
- **Rich Preview Renderers (`LivePreview.tsx`):** Added `gnoweb`-faithful renderers for `services`, `showcase`, and `experience` (eliminating raw `::`, `=`, `|` delimiters on Portfolio & Project previews).
- **Mobile Layout (`StudioApp.tsx`, `VisualBuilder.tsx`, `floating-label-input.tsx`):** 2×2 action button grid on `< sm` header, mobile-only floating `Builder` / `Preview` jump pill (`lg:hidden`), mobile-safe `inset-x-3` toast with 6s auto-dismiss for transient notices, 5-col mobile Emoji grid, and `max-w-[calc(100vw-2rem)]` tooltips.

### 2026-12-07 — Sticky Nav Bar & Modern Web Guidance Accessibility / Dialog Overhaul
- **Sticky Top Bar + WCAG Focus Offset (`StudioApp.tsx`, `globals.css`):** Made the Studio header `sticky top-0 z-30 backdrop-blur-md` and added `scroll-padding-top: 6.5rem` on `html` so keyboard focus and scroll jumps are never obscured behind the sticky navbar.
- **Native `<dialog>` Modals (`components/ui/modal-dialog.tsx`, `StudioApp.tsx`, `VisualBuilder.tsx`):** Replaced all 3 custom `<div>` modals (**Compiled Croftfile**, **Add Widgets**, **Choose Page Emoji**) with native HTML `<dialog>` via `showModal()`, providing top-layer rendering, native `Escape` dismissal, inert background, focus containment, focus return, and `overscroll-behavior: contain` without locking body scroll.
- **Semantic Landmarks, Color Scheme & Motion (`globals.css`, `StudioApp.tsx`, `VisualBuilder.tsx`):** Added `<nav>`, `<main>`, and `<aside>` landmarks, `color-scheme: dark`, emerald `--ring`/`--secondary` tokens, explicit `width`/`height` on logos/avatars (zero CLS), and `prefers-reduced-motion` support.
- **Live Audit Visual Polish:** Made `PalettePicker` 100% opaque single-row (`w-max min-w-[264px] whitespace-nowrap`), improved contrast on disabled already-added widget cards, and removed the blank frame flash when switching back to `Visual Drag & Drop`.

### 2026-12-07 — Fixed TM2 `abci_query` Base64 Encoding in `/api/get-page` & `/api/check-slug`
- **Root Cause:** Both `/api/get-page` and `/api/check-slug` sent `"0x" + hex` in `abci_query` `params.data`, which TM2 JSON-RPC rejected with `/std.InternalError` (`Data: null`) because TM2 expects **base64**-encoded `params.data`.
- **Fix & Live Verification:** Switched both routes to `Buffer.from(payload, "utf8").toString("base64")` and verified end-to-end against live `gnodev` + Studio `:4000` (`?edit=alex-rivera` loads the full Croftfile and `/api/check-slug` enforces real on-chain ownership).

### 2026-12-07 — Code Snippet Select + Textarea, Full-Width Canvas Widgets & Page-Type Auto-Sort
- **Code Snippet Editor (`WidgetForm.tsx`, `LivePreview.tsx`):** Replaced Language text input with BeUI `MorphSelect` (`go`, `sh`, `ts`, `js`, `py`, `rust`, `sol`, `json`, `toml`, `md`, `text`) and Code Snippet input with a multi-line monospace `FloatingLabelTextarea` (auto-encoding/decoding `\n`/`\t` cleanly for single-line Croftfiles and rendering multi-line code + language badge in `LivePreview`).
- **Full-Width Canvas Widgets (`sortable-list.tsx`):** Removed the `max-w-md` cap on `SortableList` so widget cards always fill 100% of the canvas width and expand live as the user drags the divider.
- **Page-Type-Aware `Auto-sort` (`templates.ts`, `VisualBuilder.tsx`):** Added `CONVENTIONAL_WIDGET_ORDER` and stable `autoSortWidgets(pageType, slots)` plus an `Auto-sort` button next to `+ Add Widget` that orders widgets into each page type's conventional reading/conversion order (Hero → Intro/Bio → Callout → core blocks → FAQ/Links/Guestbook).

### 2026-12-08 — Full-Site gnoweb Green Theme Sweep, `:start` Studio Redirects & `Set username`
- **Green Brand Theme Across `gnoweb` & Studio:** Switched `croftkit.DefaultAccent` from `AccentBlue` to `AccentGreen` (`variant="success"`), updated all primary Croft brand buttons (`Get started`, `Set username`, `🚀 Open Croft Studio`, `🚀 Edit in Croft Studio`, `🚀 Fork in Croft Studio`, `Republish page`, `:start` template buttons) from `"info"` to `"success"` while keeping semantic Callout alerts locked, and updated Studio's default `accent` to `"green"`.
- **`:start` & Landing Page Direct Studio Redirects (`builder.gno`, `render.gno`, `StudioApp.tsx`):** Replaced all remaining `QuickCreatePage` / `CreateBlankPage` gnoweb txlink buttons on `:start`, landing `Build a page`, `:start` `Advanced Builder`, and footer `Make yours` with direct Croft Studio URLs (`?type=<...>&template=1` or `?type=<...>`), and wired `StudioApp.tsx` to honor `?type=` and `?template=1` on load.
- **`Set username` Label (`builder.gno`):** Renamed `"Set display name & custom PFP"` to `"Set username"` on `:start` to match the Adena prompt flow cleanly.

### 2026-12-08 — 1-Tx Auto-Configured Event RSVP & 1-Portfolio-Per-Wallet Limit
- **1-Tx Event RSVP (`rsvp/v0`, `croft/v0`, Studio, `agent/SKILL.md`):** Added `rsvp.SyncFromHost(cur, owner, pageID, fallbackTitle, cfg)` and wired it into `croft.applySpecToPage` and `QuickCreatePage`. Publishing any event with `widget: rsvp` (or `widget: rsvp | cap=100 ; title=...`) immediately opens RSVP registration in the same transaction (default 50 seats), eliminating the "Event not configured yet" dead state. Added Seat Capacity + optional Heading inputs in Studio's `WidgetForm.tsx` and synced `LivePreview.tsx`.
- **1 Portfolio Per Wallet (`croft/v0`, `/api/check-slug`, `agent/SKILL.md`):** Enforced max 1 `portfolio` page per creator on-chain (`requireSinglePortfolio` in `PublishCroftfile`, `QuickCreatePage`, `CreateBlankPage`) while allowing up to 10 total pages across Communities, Events, Projects, and Campaigns. Added `PortfolioOf(owner)` read-only query and pre-Adena enforcement in Studio's `/api/check-slug`.

### 2026-12-08 — Removed External Cover & Hero Image URL Fields from Croft Studio
- **100% Zero-External-Hosting UX (`VisualBuilder.tsx`, `WidgetForm.tsx`, `page-widgets.json`):** Removed both **Cover Banner URL** and **Hero Image URL** inputs from Croft Studio (keeping `Discovery Tags` full-width below Title & Slug) so Croft pages stay pure on-chain with bare customizable emojis and no off-chain CDN dependencies.

### 2026-12-08 — Independent `SetUsername` & `SetAvatar` (No Auto-Portfolio) & `:build` Button Cleanup
- **Independent Profile Entrypoints (`croft/v0`):** Added `SetUsername(username)` and `SetAvatar(avatar)` so users can set or update their username or built-in avatar independently with **zero auto-created portfolio page** and **zero forced `displayName` error** when picking an avatar. Also updated `SetProfile` to allow empty `displayName` if the caller already has a username saved.
- **`:start` & `:build` Cleanup (`builder.gno`):** Wired all `:start` avatar buttons (`Use default avatar`, `Use Mike`..`Use Zara`) to `SetAvatar`, wired `Set username` on `:start` and `:build` to `SetUsername` (replacing the legacy `Claim Gno username` button that auto-created a blank wallet-address portfolio), and shortened `PublishCroftfile (1 tx)` to `PublishCroftfile`.

- **2026-12-08 (Selected Works Form, TipJar Headline & Updates Rename):**
  - Rebuilt `showcase` (Selected Works / Showcase) in `studio/src/components/WidgetForm.tsx` as a structured `ShowcaseForm` with separate Work title, Status, Link URL (validated), and Description inputs per card plus add/remove buttons (up to 6 items).
  - Removed hardcoded `"Fuel the Change"` default headline from `gno/r/tipjar/v0/tipjar.gno` and `studio/src/components/LivePreview.tsx` (goal-mode right column now renders funding buttons directly without an unrequested slogan).
  - Renamed `"Timeline"` → `"Updates"` (`✍️ Post update`, `_No updates posted yet._`) across `gno/r/feed/v0/feed.gno`, `gno/r/croft/v0/{render,metrics}.gno`, `studio/src/lib/page-widgets.json`, `studio/src/components/LivePreview.tsx`, and `studio/src/lib/promptGenerator.ts` so users don't confuse the status feed with a roadmap/event schedule.

- **2026-12-08 (Agent Swarm Project Template):**
  - Added `project:swarm` (`🤖 Project: Agent Swarm`) across `gno/p/croftkit/v0/pagetype.gno`, `gno/r/croft/v0/croft.gno`, and `studio/src/{lib/templates.ts,components/VisualBuilder.tsx,components/StudioApp.tsx}` (automatically surfaced on `:start` via `ProjectTemplateVariants()` and selectable in Studio under Project templates).

- **2026-12-08 (Selected Works Status Select & Compact Density Live Preview):**
  - Replaced `ShowcaseForm` status text input in `studio/src/components/WidgetForm.tsx` with a `MorphSelect` dropdown (`No status`, `Live`, `Active`, `Beta`, `In progress`, `Core`, `v1.0`, `Archived`, plus automatic passthrough for custom values).
  - Wired `page.cards === "compact"` into `studio/src/components/LivePreview.tsx` to match on-chain `CardStyleCompact` rendering: `showcase`, `services`, and `feed` now switch from `<gno-frame>` cards to tight inline lists/rows, with tighter card padding and section spacing.

- **2026-12-09 (Studio AI Agent — Multi-Select Checkboxes & Strict Anti-Hallucination):**
  - Updated `studio/src/app/api/generate-croftfile/route.ts` to auto-infer `multiple: true` (checkboxes instead of radios) in `sanitizeQuestions` whenever an Approval Card question asks about widgets, extras, features, or sections to include (while preserving single-select radios for page type, theme, accent, style, and avatar).
  - Hardened `SYSTEM_PROMPT` (`hero` spec, few-shot example, and explicit **STRICT ANTI-HALLUCINATION & QUESTION RULES**) to forbid invented URLs (`gno.land`, `example.com`, `vercel.com`, etc.) and unrequested Hero badges (and fixed `hero` badge syntax so `badge=` is never emitted literally).
  - Added deterministic server-side `stripHallucinatedAdditions` (`extractAllowedDomains` + `isUrlGrounded`) to strip any `hero` CTA URL or `links` entry whose domain never appeared in the conversation or `currentCroftfile`, and to strip unrequested `hero` badges (or literal `badge=` prefixes if a badge was requested).
  - Updated `checkGeneratedCompleteness` to scan `allUserText` across all user turns (not just the latest message) so stated GNOT funding goals (e.g., `226 GNOT`) are preserved in `donate` (`goal=226`) after multi-turn Approval Card answers.

- **2026-12-09 (Remove Validation Notes Banner & Harden Auto-Heal URL Validation):**
  - Removed the inline `Validation notes:` amber banner from `studio/src/components/PromptBuilder.tsx` so raw internal schema warnings no longer clutter AI chat replies (validation status remains visible inside the collapsible `AgentActivity` trace).
  - Hardened `stripHallucinatedAdditions` in `studio/src/app/api/generate-croftfile/route.ts` to fix the `\b` word-boundary regex for badge detection and deterministically validate/strip invalid or ungrounded URLs across `hero`, `links`, and `showcase` using `validateRealHttpsURL` (plus enforce item caps on `hero`, `links`, `showcase`, and `roadmap`) before `validateStudioPage` runs.

- **2026-12-09 (Restore Validation Notes Banner & Teach LLM Self-Correction Reasoning):**
  - Restored the inline `Validation notes:` banner in `studio/src/components/PromptBuilder.tsx` so genuine unresolved warnings remain transparent instead of being hidden.
  - Added a dedicated `SELF-CORRECTION & INPUT NORMALIZATION` section to `SYSTEM_PROMPT` and upgraded the 2-pass auto-repair prompt in `studio/src/app/api/generate-croftfile/route.ts` so the LLM reasons through and silently fixes rough user inputs itself (bare domains like `vector.com` → `https://vector.com`, natural times like `6pm` → `18:00`, roadmap progress words → `[done]`/`[active]`/`[goal]`/`[planned]`, GNOT ranges, numeric/length/byte caps, callout styles, and URL-less works → `services` instead of broken `showcase`).
  - Updated `stripHallucinatedAdditions` so stripping an ungrounded `showcase` URL converts URL-less items cleanly to `services` instead of leaving a schema-invalid `showcase` entry.

- **2026-12-10 (Full Security Audit Hardening — All 10 Findings Resolved):**
  - **CRITICAL-1 (`croft.gno`, `tipjar.gno`):** Blocked delegated Editors from adding, editing, removing, or altering `tipjar`/`donate` slots across `PublishCroftfile`, `ApplyCroftfileFor`, `AddSlotFor`, `EditSlotFor`, and `RemoveSlotFor` (`requireNoFundingChangeByEditor`), and froze `j.beneficiary` and `j.capUgnot` in `SyncGoalCapFromHost` once `j.escrowUgnot > 0`.
  - **CRITICAL-2 (`studio/package.json`, `package-lock.json`):** Upgraded `next` to `16.5.1`, `react`/`react-dom` to React 19, and `postcss` to latest (`npm audit`: **0 vulnerabilities**; `tsc --noEmit` green; added `engines.node >= 20.9.0` and fixed React 19 `RefObject<T | null>` types in `color-picker.tsx` and `select-morph.tsx`).
  - **HIGH-1 (`tipjar.gno`, `croft.gno`):** Added per-backer `escrowByBacker` tracking (public & private backers) + `ClaimRefund(cur, owner, pageID)` (checks-effects-interactions) with a `Claim Escrow Refund` UI button when a campaign closes before its goal; blocked `SetGoalCap` changes while `escrowUgnot > 0`; blocked `OfferTransfer` & `AcceptTransfer` while `tipjar.EscrowBalancePage > 0`.
  - **HIGH-2 (`studio/src/app/api/generate-croftfile/route.ts`):** Added per-IP sliding-window rate limiting (`10/min`, `50/day`, `429` + `Retry-After`), same-origin `Origin`/`Referer` guard in production, shared per-request upstream call budget capped at 3 calls max, and `AbortSignal.timeout(15_000)`.
  - **MEDIUM-1 (`check-slug/route.ts`, `get-page/route.ts`):** Enforced strict `SLUG_RE` and `GNO_ADDR_RE` allowlists and switched to `JSON.stringify` for safe `vm/qeval` string quoting.
  - **MEDIUM-2 (`studio/vercel.json`):** Added `Content-Security-Policy` and `Permissions-Policy` headers.
  - **MEDIUM-3 (`poll.gno`):** Preserved existing poll votes in `poll.SyncFromHost` when `TotalVotes > 0` or the question is unchanged.
  - **MEDIUM-4 (`croft.gno`):** Added `requireSlugNotSquatted` (`susers.ResolveName`) to `PublishCroftfile`, `QuickCreatePage`, and `CreateBlankPage`.
  - **LOW-1 (`LivePreview.tsx`):** Guarded hero `img=` preview rendering with `img.startsWith("https://")`.
  - **LOW-2 (`check-slug`, `get-page`, `generate-croftfile`):** Disabled `"local"` RPC in production, added `AbortSignal.timeout(5_000)` on RPC fetches, and logged raw OpenRouter errors server-side while returning generic `502` responses to clients.
  - **Regression Tests:** Added `TestEscrowRefundAndFreezeGuards` (`tipjar_test.gno`) and `TestSecurityAuditHardeningGuards` (`croft_test.gno`); all 10 Gno packages pass `gno test ./...`.

- **2026-12-10 (No-Code Custom Widget Studio + `Pages` / `Widgets` Tabs + Community Widgets Modal):**
  - **On-chain Gno realm (`gno/r/croft/v0/custom_widgets.gno`, `croft_test.gno`):** Added `noCodeWidget` implementing `croftkit.Widget` (`card`, `list`, `stats`, `callout` layouts with `SanitizeInline` + `ValidateHTTPSURL`), `PublishCustomWidget(cur, slug, title, description, layout, templateCfg)` for 1-tx EOA Adena publishing (`community.<slug>`, ownership guard against hijacking, zero terminal), and read-only `CommunityCatalog()` returning tab-separated metadata for all active community widgets. Added `TestPublishCustomWidgetAndCommunityCatalog`; all 10 Gno packages pass `gno test ./...`.
  - **Studio APIs (`studio/src/app/api/catalog/route.ts`, `studio/src/app/api/generate-widget/route.ts`):** Added `/api/catalog` (queries `CommunityCatalog()` via `vm/qeval`, 5s timeout, prod `"onyx"` lock) and hardened `/api/generate-widget` (same-origin guard, per-IP rate limiter, 3-model budget, 15s timeout, grounded URL check).
  - **Studio Workspace & Community Modal (`StudioApp.tsx`, `VisualBuilder.tsx`, `LivePreview.tsx`, `WidgetForm.tsx`, `WidgetStudioBuilder.tsx`, `WidgetPromptBuilder.tsx`, `WidgetLivePreview.tsx`, `types.ts`, `adena.ts`, `croftfile.ts`, `templates.ts`):**
    - Added two top-level horizontal workspace tabs: **`Pages`** and **`Widgets`**, each containing its own nested **`Visual Drag & Drop`** and **`AI Prompt / gnomcp`** horizontal tabs plus live preview.
    - Added `Core Widgets` vs `Community Widgets` horizontal tabs inside the `+ Add Widget` modal with identical multi-select checkboxes, `remainingSlots` cap, and `Already added` singleton enforcement, plus a `"Build a Widget"` jump shortcut.
    - Verified cleanly with `npm run typecheck` (`tsc --noEmit`: 0 errors) and `gno test ./...` (10/10 PASS).

- **2026-12-11 (Product Design & UX Review Fixes — All P0, P1 & P2 Findings Resolved):**
  - **P0 — DSL Delimiter & Pipe Safety (`WidgetForm.tsx`, `types.ts`, `WidgetLivePreview.tsx`, `custom_widgets.gno`):** Sanitized `;` and `::` in `PairListForm` (FAQ/Services) and `compileCustomWidgetCfg` with inline notices; stripped non-`https://` CTA URLs from compiled Croftfile output; switched `Card` and `Stat Row` parsing in `WidgetLivePreview.tsx` to split on the first `|` only (`splitFirstPipe`) so multi-pipe rows never drop data.
  - **P0 — Mobile `390×844` Preview Toggle (`StudioApp.tsx`):** Replaced the broken floating bottom pill with a sticky top `Builder | Preview` sub-bar (`lg:hidden`) backed by real `mobilePane` toggle state so mobile Preview cleanly switches panes without overlapping inputs.
  - **P0 — Data Loss & Reset Symmetry (`VisualBuilder.tsx`, `WidgetStudioBuilder.tsx`, `StudioApp.tsx`):** Added 1-click Undo toasts for destructive Page actions (`Start blank`, `Use template`, Project sub-template switches, widget `Remove`, `Auto-sort`) and added **`Reset`** (with Undo) + starter **`Templates`** (`Release Notes`, `Protocol Stats`, `Maintenance Notice`) to `WidgetStudioBuilder`.
  - **P1 — Pre-Publish Guardrails & Form Ergonomics (`WidgetStudioBuilder.tsx`, `StudioApp.tsx`, `LivePreview.tsx`, `WidgetLivePreview.tsx`, `WidgetForm.tsx`, `VisualBuilder.tsx`):** Disabled `Publish Widget` when invalid with live inline field errors (`<3`-char slug, non-`https://` CTA URL, `>512 B` overflow); added crimson `>512 B` overflow banners inside both `LivePreview` and `WidgetLivePreview`; replaced raw Portfolio `Experience` textarea with a structured two-section `ExperienceForm` (`Working Experience` + `Awards & Highlights`); made Page Sections 1 & 2 collapsible accordions; showed `{count} / 8 items` upfront; fixed `Stat Row` horizontal clipping (`min-w-0 [overflow-wrap:anywhere]`) and dynamic 1/2/3-column sizing; unified `Donate` & `Funding Goal` 2-col button grids with numeric amount filtering; marked `Code Snippet` `singleton: true` in `page-widgets.json`.
  - **P2 — IA & Visual Polish (`StudioApp.tsx`, `LivePreview.tsx`, `VisualBuilder.tsx`, `WidgetLivePreview.tsx`, `custom_widgets.gno`):** Renamed `Widgets` → `Widget Studio`; showed `{bytes} / 4096 B` on Pages; aligned `Project Pillars` & `Milestones` headings; fixed `Ember` purple callout/poll tint & compact reply pill wrapping; replaced Theme emojis with mini palette swatches; moved Callout CTA inside the banner and added `Info` / `Warning` / `Alert` severity tones in both Studio and on-chain `custom_widgets.gno`.
  - **Verification:** `npm run typecheck` (`tsc --noEmit`: 0 errors) and `gno test ./...` (10/10 PASS).

- **2026-12-11 (Design Review Follow-Up Polish):**
  - Wired drag-reorder in `VisualBuilder.tsx` into `StudioApp`'s persistent 1-click Undo toast so reorder Undo survives switching to `Widget Studio` and back.
  - Upgraded `WidgetStudioBuilder.tsx` `Items` rows to comfortable multi-line `<textarea>` inputs for `Bullet List`, `Callout`, and long copy (`> 60` chars).
  - Removed the generic literal `"Metric"` fallback label in `WidgetLivePreview.tsx` when `Stat Row` items omit `|`, matching on-chain `custom_widgets.gno`.
  - Verified cleanly with `npm run typecheck` (`tsc --noEmit`: 0 errors).

- **2026-12-11 (Audit P0 #1 — AI Builder Dynamic Word-Length Timeouts, Retry & Widget AI UX):**
  - Added `studio/src/lib/aiTimeout.ts` (`computePerModelTimeoutMs` + `remainingModelTimeoutMs`) scaling per-model upstream timeouts by prompt word count (`14s + 300ms/word + 4s` when editing, clamped `14s–38s`) and clamping against a `55s` overall request deadline.
  - Updated `generate-croftfile/route.ts` and `generate-widget/route.ts` with `export const maxDuration = 60`, dynamic word-length timeouts, and faster fallback ordering (`google/gemma-4-31b-it:free` and `nvidia/nemotron-3.5-lightning:free` before `nemotron-3-ultra-550b-a55b:free`).
  - Added 1-click **Retry** buttons to failed turns in `PromptBuilder.tsx` and `WidgetPromptBuilder.tsx` (without duplicating user bubbles), renamed Widget Studio's sub-tab to **`AI Prompt`** in `StudioApp.tsx`, and changed Widget Studio example chips to populate & focus the textarea instead of auto-submitting (`tsc --noEmit`: 0 errors).

- **2026-12-11 (Audit P0 #2 & #4 — Light-Mode WCAG Contrast + Pages Preview Wrapping):**
  - **Light-mode contrast (`types.ts`, `LivePreview.tsx`, `WidgetLivePreview.tsx`):** Replaced dark-only `bg-red-950/40 text-red-300` on 512 B overflow warning banners in both `LivePreview` and `WidgetLivePreview` with dedicated Light-mode `border-red-300 bg-red-50 text-red-900`; matched Widget Studio Callout CTAs to tone-aware high-contrast Light foregrounds (`text-amber-900` / `text-red-900` / `text-emerald-900`) and aligned `↗` inline; tightened Light-mode AA tokens for Sky Blue (`#0369a1`), Amber Gold (`#92400e` / `#fef3c7`), and Coral Red (`#b91c1c`); darkened Light-mode Stat Row values and `CROFTFILE USAGE` text (`break-words` instead of `break-all`).
  - **Pages preview horizontal overflow (`LivePreview.tsx`):** Added `overflow-x-hidden` and `min-w-0 break-words [overflow-wrap:anywhere]` on the preview container, `<h1>` title, Hero headline/subtitle, `Intro` (`bio`), and all widget slot wrappers (`tsc --noEmit`: 0 errors).

- **2026-12-12 (Audit P0 #3 — Independent Desktop Split-Pane Scroll + Compact Mobile Header):**
  - Switched desktop (`lg+`) Studio workspace to full-viewport independent scrollable panes (`lg:h-dvh lg:overflow-hidden` root, `lg:overflow-y-auto` on both Builder canvas and Live Preview, with `sticky top-0` preview chrome bars in `LivePreview.tsx` and `WidgetLivePreview.tsx`).
  - Collapsed secondary mobile header actions (`Croft Realm`, `Croftfile`, `Connect Adena`) into a compact `⋯` overflow menu on `< sm`, keeping Branding + `⋯` + primary `Publish` CTA in a single ~49px row and trimming mobile tab bar height (`tsc --noEmit`: 0 errors).

- **2026-12-12 (Audit P1 #5–#8 — Style Controls, Cross-Studio Consistency, Editor Ergonomics & On-Chain Flexibility):**
  - **P1 #5 Style Controls (`LivePreview.tsx`, `VisualBuilder.tsx`, `types.ts`):** Made `Buttons: Filled` vs `Outline` visibly govern Hero CTA, Funding Goal/Tip Jar/Donate, On-Chain Poll votes, Event RSVP, Feed, and Guestbook with WCAG AA contrast; decoupled `Links` from `Color` changes (keeping explicit `Match` button); added `THEME_DEFAULT_ACCENT` auto-sync on unmodified theme switches + 1-click `Apply palette` pill; added distinct `Moss` / `Ember` / `Oak` surfaces and framed `Cards` vs hairline `Compact` layouts.
  - **P1 #6 Cross-Studio Consistency (`StudioApp.tsx`, `WidgetStudioBuilder.tsx`, `WidgetLivePreview.tsx`, `sortable-list.tsx`):** Unified `Publish Widget` with `Publish Page` (stays clickable, highlights errors, and scrolls/focuses the first invalid field); aligned Widget Studio Callout `Info` tone to Sky Blue; preserved `Undo reorder` after `Auto-sort` by recording external permutations in `SortableList`.
  - **P1 #7 Editor Ergonomics & Preview Artifacts (`LivePreview.tsx`, `VisualBuilder.tsx`, `WidgetForm.tsx`, `WidgetStudioBuilder.tsx`):** Hid empty `Passes & Tracks` box in `Event Schedule` preview so `Schedule` expands full-width; synced Hero headline with `Page Title` when unmodified and suppressed duplicate `<h2>` stacking; upgraded `FAQ`/`Services` rows and Widget Studio `Headline`/`Subtitle` to comfortable multi-line `<textarea>` inputs; auto-stripped leading `community.` prefix in `Widget Slug`; stopped preset avatar IDs leaking into `Custom Avatar URL`.
  - **P1 #8 Interactive Preview & Flexibility (`LivePreview.tsx`, `StudioApp.tsx`, `gno/r/tipjar/v0/tipjar.gno`, `tipjar_test.gno`, `croftfile.ts`, `page-widgets.json`, `templates.ts`):** Added tooltip + toast feedback on clicking `⚡` on-chain preview controls; raised `tipjar` `MaxPresetUgnot` cap from `100` to `10,000 GNOT` in both Gno and Studio; added `On-Chain Poll` (`poll`) to `Campaign` in `page-widgets.json` and `templates.ts` (`tsc --noEmit`: 0 errors; `gno test ./r/tipjar/v0/... ./r/croft/v0/...`: PASS).

- **2026-12-12 (Audit P2 — Visual Craft & Micro-Interaction Polish — Full UX Audit Complete):**
  - **4-Item `Stat Row` `2×2` Grid (`WidgetLivePreview.tsx`):** Adapted 4-item `Stat Row` grids to `grid-cols-2` on desktop (eliminating the `3 + 1` orphan row).
  - **Pipe Parsing in `Bullet List` & `Callout` (`WidgetLivePreview.tsx`, `gno/r/croft/v0/custom_widgets.gno`):** Parsed `Label | Value` as bold **Label:** Value across `Bullet List` and `Callout` in both Studio preview and on-chain `noCodeWidget.Render`.
  - **Validation Polish (`VisualBuilder.tsx`, `WidgetStudioBuilder.tsx`, `StudioApp.tsx`):** Suppressed premature red border on brand-new untouched `Callout` (`tip :: `) until submit/edit; required at least one non-empty item in `validateCustomWidgetDraft` (with scroll-to-error in `handlePublishWidget`).
  - **Toast Placement (`StudioApp.tsx`):** Moved transient action/Undo toasts to top-center below the header so they never overlap the preview footer on desktop or bottom inputs on `390px` mobile (`tsc --noEmit`: 0 errors; `gno test ./r/croft/v0/...`: PASS).

- **2026-12-12 (Rebased BeUI MorphingTabs + Widget Studio Drag Handles):**
  - Rebased centered, unremovable BeUI `MorphingTabs` (`studio/src/components/motion/morphing-tabs.tsx`) onto latest `main` in `StudioApp.tsx` with `shrink-0` to preserve independent desktop split-pane scrolling.
  - Upgraded `WidgetStudioBuilder.tsx` Items reordering from Up/Down arrow buttons to BeUI `SortableStack` (`SortableListHandle`, keyboard ArrowUp/ArrowDown, and `SortableListUndo`), matching Pages Studio (`tsc --noEmit`: 0 errors).
- **2026-12-12 (OpenRouter Paid Fallback + V4 Subpixel Scrollbar Fix):**
  - **Guaranteed OpenRouter Paid Fallback (`studio/src/lib/aiTimeout.ts`, `generate-croftfile/route.ts`, `generate-widget/route.ts`):** Added shared `buildOpenRouterModelChain` (`nvidia/nemotron-3.5-super-vl:free` → `google/gemma-4-31b-it:free` → `google/gemini-2.5-flash-lite`, overridable via `OPENROUTER_FALLBACK_MODEL`, all routed through `OPENROUTER_API_KEY`). Added `attemptTimeoutMs` with a `15s` paid-fallback reserve and `18s` cap on `:free` attempts so hung/502 free models roll over reliably instead of starving the paid fallback before Vercel's 60s `maxDuration`.
  - **Zero Outer Scrollbar on `1536×791` Windows Chrome (`studio/src/app/layout.tsx`):** Added `lg:h-screen lg:overflow-hidden` to `<html>` and `<body>` to eliminate the remaining `0.2px` subpixel outer scrollbar from the V4 desktop audit while keeping `< lg` mobile vertical scroll intact (`tsc --noEmit`: 0 errors).
- **2026-12-12 (V5 Deep AI & Desktop Audit Fix Sweep):**
  - **Dual Paid OpenRouter Fallback + Clean JSON Payloads (`aiTimeout.ts`, `generate-croftfile/route.ts`, `generate-widget/route.ts`):** Tightened `:free` attempt cap to `10s` (`PAID_FALLBACK_RESERVE_MS = 22s`) and switched chain to `nvidia/nemotron-3.5-super-vl:free` → `google/gemini-2.5-flash-lite` → `openai/gpt-4.1-nano` (two independent providers via `OPENROUTER_API_KEY`). Paid attempts now omit `reasoning` and enforce `response_format: { type: "json_object" }`.
  - **Widget AI `calloutTone` + `ctaLabel` + KV Trimming (`generate-widget/route.ts`, `WidgetPromptBuilder.tsx`, `widgetElements.ts`):** Added `calloutTone` (`info`/`warning`/`alert`) to schema + prompt inference + `onApplyWidget` mapping so red alert callout prompts render red `Alert` instead of blue `Info`; preserved/pre-filled `ctaLabel` when a user asks for a CTA without a URL; fixed `parseWidgetElement` KV separator space stripping so `Key` inputs have zero trailing spaces.
  - **Clean Initial Error State (`PromptBuilder.tsx`, `WidgetPromptBuilder.tsx`):** Kept `"Generate Croftfile & Preview"` / `"Generate Widget"` and initial textarea copy until at least one assistant reply exists (`hasAssistantReply`).
  - **Hard Desktop Root Scroll Lock (`globals.css`):** Added `@media (min-width: 1024px) { html, body { height: 100%; max-height: 100dvh; overflow: clip; overscroll-behavior: none; } }` so wheeling directly over `<header>` can no longer scroll the root document (`tsc --noEmit`: 0 errors).

## 2026-12-16 — Pre-Mainnet Polish: Widget Emojis Switch, Clean Hero CTA & Editable Croftfile Editor
- **Gno `v1.9.0` & Deploy/Seed Hardening:** Renamed local `cur` variable in `gno/r/croft/v0/directory.gno` to `entry` (Gno `v1.9.0` PR `#6208` compliance), bumped `scripts/deploy.sh` gas/max-deposit (`300000000` / `100000000ugnot`), and bumped `scripts/seed.sh` `ApplyCroftfile` gas to `60000000`.
- **Clean Hero CTA:** Removed hardcoded trailing `_(domain)_` (e.g. `(docs.gno.land)`) from Hero CTA buttons in both `gno/p/croftkit/v0/pure_widgets.gno` and `studio/src/components/LivePreview.tsx`.
- **One-Flick Widget Emojis Switch (`emojis: off | on`, default `off`):** Added `WidgetEmojis` to `croftkit.RenderCtx`, `Croftfile` parser/serializer, `croft/v0` page state, all 5 stateful widget realms (`feed`, `guestbook`, `poll`, `rsvp`, `tipjar`), `custom_widgets.gno`, `VisualBuilder.tsx`, and `LivePreview.tsx`. Defaults to `off` for clean, emoji-free buttons and widgets; toggling `On` restores decorative widget emojis in one flick.
- **Editable Croftfile Editor with Strict Validation:** Replaced the read-only Croftfile modal `<pre>` in `StudioApp.tsx` with an editable `<textarea>` backed by `validateRawCroftfile()` (line-numbered key, enum, byte-cap, URL, and `<gno-*>` injection checks) plus **Apply to Studio** and **Reset** controls.
- **Widget Studio Tab Cleanup:** Removed the community-widget count badge from the `Widget Studio` tab in `StudioApp.tsx`.
- **Verification:** `gno test ./gno/...` PASS (all 10 packages) and `studio` `tsc --noEmit` PASS.
- **Single-Column Funding Widget & `/v1` Bump:** Collapsed the Campaign/Funding Goal widget from 2-column `<gno-columns>` into a single clean `<gno-frame>` in `tipjar/v1` and a unified single-column card in `LivePreview.tsx`; bumped all Croft packages, scripts (`deploy.sh`, `seed.sh`), and Studio realm references from `/v0` to `/v1` for clean Onyx `/v1` (and mainnet `/v1`) deployment. Verified `gno test ./gno/...` (10/10 PASS) and Studio `tsc --noEmit` (PASS).

## 2026-12-17 — Onyx `/v1` Live, Studio-as-Source-of-State Audit & One-Prompt `gnomcp` Onboarding
- **CI `/v1` Fix & Onyx `/v1` Live (PR #64):** Updated `.github/workflows/test.yml`, `gnowork.toml`, `README.md`, `agent/`, `docs/METRICS.md`, and remaining Studio UI labels from `/v0` to `/v1` (`gno test` 10/10 PASS); all 9 `/v1` packages deployed and live on Onyx (`onyx-1`).
- **Studio Preview Parity & Croftfile Tags Sync (PR #65):** Removed the misleading `Link Color` picker from `VisualBuilder.tsx`, rendered Studio preview links in gnoweb's built-in green in `LivePreview.tsx` (since gnoweb strips raw HTML/CSS on plain links), stopped emitting `link-color:` from `compileCroftfile` (while keeping parser/validator tolerant), and synced `rawTags` when clicking **Apply to Studio** in `StudioApp.tsx`.
- **Studio-as-Source-of-State Audit & Clean Links (PR #66):** Replaced hardcoded `variant="outline"` / `"tip"` with `croftkit.AccentButtonVariant(...)` across `poll/v1`, `guestbook/v1`, `rsvp/v1`, `croft/v1`, and removed `feed/v1`'s empty-`ButtonStyle` fallback; updated `applySpecToPage` in `croft/v1/croft.gno` to clear `AvatarURL`/`CoverURL` directly when omitted; stripped trailing `_(domain)_` brackets from links in `croftkit/v1/links.gno`, `croftkit/v1/pure_widgets.gno` (`showcase`), and `LivePreview.tsx` (`gno test` 10/10 PASS, `tsc --noEmit` PASS; queued in `main` for Mainnet `/v1` deploy).
- **One-Prompt Zero-Clone `gnomcp` Onboarding:** Replaced the Studio `gnomcp Agent Mode` prompt (`promptGenerator.ts`, `PromptBuilder.tsx`) with a single self-contained prompt that installs `agent/SKILL.md` directly from GitHub raw URL, checks `gno_status` (installing/wiring `github.com/gnoverse/gno-mcp` if missing), validates via `gno_eval`, funds a testnet agent key via `gno_faucet_fund`, and publishes via `PublishCroftfile`; synced `agent/SKILL.md` defaults (`accent: green`, `emojis: off`, `v1:<slug>`).
- **Mainnet (`gnoland-1`) Deploy Cost Estimate:** 247,512 B raw non-test `.gno` code across 9 `/v1` packages (`24.75 GNOT` raw @ `100 ugnot/byte`, ~40–65 GNOT with AST/init overhead) + `r/sys/namereg/v0` (0 GNOT fee, ~0.3 GNOT deposit each) + gas (~3–15 GNOT depending on `-gas-fee`) → ~60–80 GNOT total (100 GNOT safe buffer: ~80–90 GNOT on `croft-deployer`, ~5–10 GNOT on `croft-thirdparty`).
- **Native Gnoweb Callout Alerts (`croftkit/v1/pure_widgets.gno`):** Switched `CalloutWidget.Render` from plain `<gno-frame>` to gnoweb's native colored alert syntax (`> [!INFO]`, `> [!TIP]`, `> [!WARNING]`) so callout boxes always render with distinct colored borders and labels even when `emojis: off` (`gno test` 10/10 PASS; queued in `main` for Mainnet `/v1` deploy).
- **Community Member Management by Username or Address (`croft/v1`, `feed/v1`, `builder.gno`):** Added `+ Add member` button next to `Post member update` in `feed/v1` and a `Community members` section (`+ Add member`, `Remove member`, `Allow open posting`) on `:edit:<handle>` for community pages; wired to `croft/v1.AddCommunityMember(handle, memberOrUsername)` / `RemoveCommunityMember`, resolving `g1...` addresses, `r/sys/users` names (with or without `@`), and Croft `SetUsername` display names (`gno test` 10/10 PASS).
- **Feed Post Edit (15-Min Window) & Delete (`feed/v1/feed.gno`, `edit_delete_test.gno`):** Added `EditPost(owner, pageID, seq, text)` (author-only, strictly enforced within `EditWindowSeconds = 900` / 15 minutes of `CreatedAt`, marks `· edited`, hides `Edit` button after expiry) and `DeletePost(owner, pageID, seq)` (author or page owner, removes post from `f.posts` to refund storage deposit), with `Edit` and `Delete` buttons on both card and compact layouts (`gno test` 10/10 PASS; queued in `main` for Mainnet `/v1` deploy).

### 2026-12-17 — Clean Widget Catalog (Intrinsic vs Community), Creator-Free Names, BeUI Morphing Search Overlay & Pagination
- **Widget Catalog (`gno/r/croft/v1/builder.gno` + `croft_test.gno`):**
  - Split `:catalog` cleanly into **Intrinsic widgets** (built-in `core` 4 KB widgets in a 3-column table with `|` pipes escaped as `\|`) and **Community widgets** (third-party `verified`/`community` widgets rendered as full-width `<gno-frame>` cards).
  - Stripped creator `g1...` address and namespace prefixes from community widget display titles via `formatCommunityWidgetTitle` (e.g. `Countdown`, `Quote`, `Status`, `Roll`) with a clean `[View source]` link.
  - All 10 Gno packages pass `gno test ./gno/...`.
- **Croft Studio (`studio/src/`):**
  - Added `formatCommunityWidgetName` in `studio/src/lib/types.ts` (and fixed `isCommunityWidgetKind` regex length to `{1,48}` so 40-char `g1...` prefixes match).
  - Removed creator addresses and namespace prefixes from community widget names across the Community Widgets modal, canvas slot cards (`VisualBuilder.tsx`), `LivePreview.tsx`, `WidgetForm.tsx`, and `templates.ts` (keeping full `kind` purely internal for Croftfile serialization).
  - Wired BeUI `MorphingSearchOverlay` (`studio/src/components/motion/morphing-search-overlay.tsx`) for searching and quick-toggling community widgets with shared `layoutId` morph + keyboard navigation (`↑`/`↓`/`Enter`/`Esc`).
  - Wired BeUI `Pagination` (`studio/src/components/motion/pagination.tsx`) for paginated Community Widgets browsing (`6` cards per page with sliding `layoutId` pill).
  - `cd studio && ./node_modules/.bin/tsc --noEmit` passed with 0 errors.

### 2026-12-17 — Clean Canvas Badge for Community Widgets + Creator-Configurable `allowMultiple` Per Page
- **Canvas Slot Header (`studio/src/components/VisualBuilder.tsx`):** Replaced raw `{slot.kind}` badge on community widget canvas cards with the widget's trust tier (`community` / `verified`) so no `g1...` address or namespace prefix ever appears on the canvas.
- **Creator-Configurable Repeatability (`AllowMultiple`) End-to-End:**
  - **On-chain (`gno/r/croft/v1/state.gno`, `plugins.gno`, `custom_widgets.gno`, `croft_test.gno`):** Added `AllowMultiple bool` to `KindEntry` and `noCodeWidget`, added `PublishCustomWidgetWithOptions(..., allowMultiple bool)` (keeping 5-arg `PublishCustomWidget` backward-compatible with default `false`), supported optional `AllowMultiple() bool` on third-party realm widgets in `RegisterKind`, and appended the 8th `allowMultiple` column (`true`/`false`) to `CommunityCatalog()`.
  - **Studio (`types.ts`, `api/catalog/route.ts`, `adena.ts`, `StudioApp.tsx`, `WidgetStudioBuilder.tsx`, `VisualBuilder.tsx`):** Added an **Allow multiple per page** toggle switch in Widget Studio, parsed `allowMultiple` from `CommunityCatalog()`, and wired `VisualBuilder.tsx` (both modal cards and `MorphingSearchOverlay`) to read `allowMultiple` — greying out single-use widgets once added to a page while keeping repeatable widgets selectable with a `Repeatable` tag.
  - Verified: All 10 Gno packages pass `gno test ./gno/...` and Studio passes `tsc --noEmit`.
### 2026-12-17 — Pre-Mainnet Gno Security & Hardcoding Audit Hardening
- **Full `.gno` Sweep & `@app-security-auditor` Patches (`fix/pre-mainnet-security-hardening`):**
  - Replaced hardcoded Onyx testnet faucet FAQ copy in `gno/p/croftkit/v1/pagetype.gno` with mainnet-accurate GNOT gas/storage-deposit copy.
  - Replaced raw byte slicing (`title[:MaxTitleBytes]`) in `gno/r/rsvp/v1/rsvp.gno` with UTF-8 safe `croftkit.EnforceBudget(title, MaxTitleBytes)`.
  - Fixed `goalReached` check in `gno/r/croft/v1/render.gno` to include `donate` widgets alongside `tipjar`.
  - Enforced `requireSinglePortfolio` across `ApplyCroftfile`, `ApplyCroftfileFor`, `SetTypeFor`, `OfferTransfer`, and `AcceptTransfer`; rejected empty `Title` in `ApplyCroftfile`/`ApplyCroftfileFor`; initialized community feed via `feed.EnableCommunityFromHost` inside `SetTypeFor`.
  - Added indexed case-insensitive `usernames` `avl.Tree` in `gno/r/croft/v1/state.gno` & `croft.gno`, enforcing unique `SetUsername` (and blocking clashes with `r/sys/users`) and replacing `O(N)` `profiles.Iterate` in `resolveMemberAddress` with `O(log N)` lookup.
  - Normalized `
` -> `
` in `gno/r/feed/v1/feed.gno` (`EditPost`) and added `croftkit.ValidatePageID(pageID)` in `feed.AddMember`.
  - Added `MaxDurationBlocks = int64(10_000_000)` cap in `gno/r/poll/v1/poll.gno` to prevent `int64` overflow on `closeHeight` / `closeUnix`.
  - Hardened `SetStudioURL` in `gno/r/croft/v1/croft.gno` with length, single-line printable, forbidden-character, and `croftkit.ValidateHTTPSURL` validation.
  - Added regression test suite `gno/r/croft/v1/security_hardening_test.gno`; all 10 Gno packages pass `gno test ./gno/...`.
### 2026-12-17 — Final Pre-Mainnet Audit Hardening + `gnoland-1` Mainnet Target
- **Final `.gno` Security Fixes (`fix/pre-mainnet-final-hardening`):**
  - Fixed admin kill-switch & tier bypass in `gno/r/croft/v1/custom_widgets.gno` (`publishCustomWidgetInternal`): disabled custom widgets can no longer self-reenable via `PublishCustomWidget`, and admin-granted `verified` tier is preserved on creator updates.
  - Added validated `Description` snapshot on `KindEntry` (`state.gno`, `plugins.gno`, `custom_widgets.gno`, `builder.gno`, `croft.gno`) plus `cleanTSVField` sanitization in `CommunityCatalog()` so hostile third-party realms cannot mutate `Describe()` post-registration to inject TSV rows or corrupt `:catalog` / `Catalog()`.
  - Replaced remaining `"Onyx"` starter-template references in `gno/p/croftkit/v1/pagetype.gno` (`Project` and `Portfolio` templates) with `"Gno.land"`.
  - Added `TestFinalPreMainnetAuditHardening` in `gno/r/croft/v1/security_hardening_test.gno` (10/10 Gno packages pass `gno test ./gno/...`).
- **Mainnet (`gnoland-1`) Deploy & Studio Support:**
  - Updated `scripts/deploy.sh` with `--mainnet` (dry-run) and `--confirm-mainnet` (`gnoland-1`, `https://rpc.gno.land:443`) alongside `--confirm-onyx`.
  - Added `mainnet` (`gnoland-1`, `https://gno.land`, `https://rpc.gno.land:443`) to Studio (`types.ts`, `adena.ts`, `StudioApp.tsx`, and `/api/{catalog,check-slug,get-page}`), configurable via `NEXT_PUBLIC_DEFAULT_NETWORK=mainnet`; `tsc --noEmit` passes with 0 errors.
### 2026-12-17 — External Security Audit Remediation (`H-01`–`H-09`, `M-01`–`M-10`, Key Lows)
- **`tipjar/v1/tipjar.gno` (`H-01`, `H-02`, `H-03`, `M-04`, `M-05`, `L-07`, `L-10`):**
  - Rejected `SetGoalCap` when `j.paidOut` is true (`H-01`).
  - Allowed exact-remainder contributions (`amt == rem`) when `0 < rem < MinTipUgnot` (`H-02`) and fixed overflow-safe `parseGnotDecimal` & `amt > rem` (`L-07`).
  - Added `deadlineHeight` (default 30 days / `SetDeadline` up to 1 year) enabling self-service `ClaimRefund` after expiration (`H-03`).
  - Allowed `SyncGoalCapFromHost` to clear `capUgnot`/`beneficiary` when removed and `escrowUgnot == 0` (`M-04`); blocked reopening closed campaigns while `escrowUgnot > 0` (`M-05`); fixed closed zero-escrow campaign banner (`L-10`).
- **`croft/v1` (`H-04`, `H-05`, `H-06`, `M-01`, `M-02`, `M-03`, `M-07`, `L-01`–`L-03`, `L-05`):**
  - Cleared `page.Editors` and re-synced stateful widget hooks in `AcceptTransfer`, plus added `EditorsOf` (`H-04`, `M-02`).
  - Unified `SetUsername` and `SetProfile` via `claimDisplayName` with case-insensitive `r/sys/users` + `usernames` ownership checks (`H-05`, `L-03`).
  - Guarded `createPage` against overwrites, made `makeAddressAlias` collision-safe, blocked squatting others' `g1...` addresses, fixed `CreatePage` sub-page chaining/type, and enforced `requireSinglePortfolio` in `Claim` (`H-06`, `L-01`, `L-02`).
  - Wrapped widget `Render` in `safeRenderWidget` (`revive` + `recover`, `M-01`), stripped `beneficiary=` from on-chain `renderSource` fork links (`M-03`), added `MaxKindsPerNamespace = 25` & `MaxCustomWidgetsPerOwner = 25` (`M-07`), and added `RemoveAdmin` / `RemoveTeamWallet` + strict `isLocalDevURL` in `SetStudioURL` (`L-05`).
- **`croftkit/v1/safe.gno` (`H-07`, `H-08`, `H-09`, `M-08`, `M-09`, `L-11`):**
  - Added `MaxURLBytes = 512` and rejected `()[]"'<>\` and `$help`/`%24help`/`&#36;help` in `ValidateHTTPSURL` (`H-07`, `H-08`).
  - Replaced $O(N^2)$ `strings.ToLower(s[i:])` loops with $O(N)$ zero-alloc ASCII `hasFoldPrefix`, pre-capped `SanitizeForTier` inputs before sanitization, replaced `$help` variants with `[blocked-txlink]`, expanded HTML tag denylist, added `SanitizeCodeSpan` for 404 paths, and fixed `EnforceBudget` for `maxBytes <= 2` (`H-09`, `M-08`, `M-09`, `L-11`).
- **`feed/v1` & `poll/v1` (`M-10`, `L-12`):**
  - Added `MaxRepliesPerUserPerPost = 3` and `DeleteReply` in `feed.gno`; truncated before escaping and escaped `&` in `poll.safeButtonAttr`.
- **Verification:** Added `TestAuditH01ToH09AndMediums` in `security_hardening_test.gno`; all 10 Gno packages pass `gno test ./gno/...`.
- **Follow-up Hardening Pass (`M-06`, `I-01`, `M-11`, `M-12`, `L-17`, `L-18`, `L-19`, `L-20`):**
  - On-chain (`M-06`, `I-01`): Deferred `pageActivityCount` to `mode == "active"` / rendered slice + capped rendered directory tags at `30` (`directory.gno`); replaced full-slice $O(N^2)$ top-tipper sort with bounded top-5 insertion (`tipjar.gno`); capped hidden-entry scan in `guestbook.Render` at `200` (`guestbook.gno`); reserved `"community"` namespace in `RegisterKind` (`plugins.gno`).
  - Studio (`M-11`, `M-12`, `L-17`, `L-18`, `L-20`): Added shared `studio/src/lib/requestGuard.ts` (trusted proxy IP extraction, strict production `Origin`/`Referer` check, pruned sliding-window rate limiter) across AI and RPC proxy routes; moved `currentCroftfile` out of `system` prompt into delimited `user` context, capped `currentSlug`, and grounded `beneficiary=` in `generate-croftfile/route.ts`; added HSTS + `https://rpc.gno.land` to `studio/vercel.json`; single-quoted `slug` in `buildGnokeyCommand` (`adena.ts`); added short `Cache-Control` headers + rate limits on `/api/{catalog,check-slug,get-page}`.
  - CI (`L-19`): Added top-level `permissions: contents: read` and a `studio` CI job (`npm ci`, `npx tsc --noEmit`, `npm audit --audit-level=high`) in `.github/workflows/test.yml`.
  - Verification: 10/10 Gno packages pass `gno test ./gno/...` and `studio` passes `tsc --noEmit` with 0 errors.
### 2026-12-17 — Security Re-Audit (v2) Regression & Hardening Remediation (`fix/audit-v2-regressions`)
- **High & Regression Mediums (`R-01`–`R-07`):**
  - `R-01` (`croft.gno`): Stripped `beneficiary=` from all `tipjar`/`donate` slots in `AcceptTransfer` before `syncPageHostHooks`; added `touchPage` to clear `PendingOwner` on every page mutation to block seller front-running.
  - `R-02` (`croft.gno`): Verified `rootPage.Owner == caller` (and `r/sys/users` ownership if registered) in `CreatePage` so transferred sub-page owners cannot mint under another user's root handle.
  - `R-03` (`croft.gno`): Blocked `OfferTransfer` / `AcceptTransfer` when the source jar is already `paidOut` or the recipient already has an active/paid-out jar for that handle.
  - `R-04` (`state.gno`, `plugins.gno`, `custom_widgets.gno`): Replaced $O(W)$ scans with prefix-bounded `kinds.Iterate(expectedPrefix, expectedPrefix+"\xff", ...)` and $O(\log N)$ `customWidgetCountByOwner` tree.
  - `R-05`, `R-08`, `R-09`, `R-13`, `R-14`, `L-08` (`tipjar.gno`): Made `tipjar.Render` trust on-chain `capUgnot`/`escrowUgnot`/`paidOut`/`beneficiary` over mutated `slot.Cfg`, checked refund branch before `isGoalReached`, switched `ClaimRefund` to self-closing `<gno-button ... />`, reset/refreshed & displayed `deadlineHeight`, rejected `SetGoalCap` when `0 < capUgnot <= j.totalUgnot`, and fixed `IsGoalReached` for closed unfunded campaigns.
  - `R-06` (`feed.gno`): Replaced volatile `replyIdx` with stable `ReplyItem.ID` (`nextReplySeq`) in `DeleteReply`.
  - `R-07` (`rsvp.gno`, `croftfile.gno`): Preserved custom `ev.Capacity` and `ev.Title` on omitted cfg in `rsvp.SyncFromHost`, sanitized tabs in `fallbackTitle`, and validated `title:` with `CheckPrintableSingleLine` in `croftfile.Parse`.
- **Remaining Mediums & Low Wins (`H-07`, `M-01`, `M-04`, `M-06`, `M-08`, `M-09`, `M-12`, `R-10`, `R-11`, `R-15`):**
  - `H-07`/`M-08`/`M-09` (`safe.gno`, `builder.gno`, `directory.gno`): Rejected backticks, pipes, C1 controls, unicode whitespace/bidi, `&#x24;help`, and rewritten `sanitize.URL` outputs; added `<!--` to denylist and removed brackets from `blocked-txlink`; re-sanitized tighter pre-cap instead of slicing post-sanitization; adopted `SanitizeCodeSpan` in `builder.gno` and `directory.gno` with 40-byte `filterTag` cap.
  - `M-01`/`M-04`/`M-06`/`R-10`/`R-11`/`R-15` (`croft.gno`, `directory.gno`, `poll.gno`): Added `safeValidateCfg` (`revive` + `recover`), cleared `tipjar` cap when last `tipjar`/`donate` slot is removed, switched `directory.gno` to bounded top-30 insertion, rejected `@` in `isLocalDevURL`/`SetStudioURL`, blocked `@` & foreign `g1...` in `claimDisplayName`, and updated `poll.SyncFromHost` to update options at 0 votes + cap cfg length.
  - `M-12` (`studio/src/app/api/generate-croftfile/route.ts`): Split `tipjar`/`donate` cfg on `;` and grounded `beneficiary=` strictly against user prompt or existing `tipjar`/`donate` `beneficiary=` lines.
- **Regression Test Coverage:** Added 6 new test files (`audit_v2_regressions_test.gno`, `tipjar_v2_regressions_test.gno`, `feed_v2_regressions_test.gno`, `rsvp_v2_regressions_test.gno`, `poll_v2_regressions_test.gno`, `safe_v2_regressions_test.gno`); 10/10 Gno packages pass `gno test` and Studio passes `tsc --noEmit`.
### 2026-12-17 — Security Re-Audit (v3) Final Polish (`fix/audit-v3-final`)
- **Final Medium Closed (`M-04`):** Replaced the duplicated sync loop in `applySpecToPage` (`croft.gno`) with a direct call to `syncPageHostHooks(cur, page)` so republishing a Croftfile without a `tipjar`/`donate` slot clears on-chain `capUgnot`, `deadlineHeight`, and `beneficiary`.
- **v3 Residuals Closed (`R-09`, `M-09`, `M-12`):**
  - `R-09` (`tipjar.gno`): Gated the `"Escrowed funds automatically paid out"` banner strictly on `j != nil && j.paidOut`.
  - `M-09` (`safe.gno`): Replaced single half-budget retry with a bounded halving loop (`capLimit /= 2`) + safe fallback placeholder in `SanitizeForTier` so even 4× `<` → `&lt;` expansion stays `<= budget` without post-sanitization slicing.
  - `M-12` (`studio/src/app/api/generate-croftfile/route.ts`): Grounded `beneficiary=` only against exact `;`-delimited `beneficiary=<addr>` tokens after `|` on `widget: tipjar|donate` lines (blocking `label=beneficiary=g1...` spoofing).
- **Verification:** Added regression tests for all 3 on-chain fixes; 10/10 Gno packages pass `gno test` and Studio passes `tsc --noEmit`. **0 Critical, 0 High, 0 Medium** remaining for mainnet deploy.
