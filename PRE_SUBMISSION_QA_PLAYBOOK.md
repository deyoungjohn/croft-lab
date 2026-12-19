# Pre-Submission Hackathon QA Playbook (Non-Security)

A distilled, evidence-backed guide to the exact QA measures, course-corrections, environment checks, and reusable prompts that sharpened **Croft** from a working MVP into a live, judge-ready Gno.land mainnet (`gnoland-1`) submission.

> **Scope:** Intentionally excludes security audits (handled by dedicated security skills). Focuses strictly on **product parity, UX/UI polish, AI reliability, onboarding ergonomics, deployment gatekeepers, environment hygiene, and cutoff discipline** — structured so you can convert it directly into a reusable pre-submission QA skill.

---

## 1. Source-of-State & Preview-to-Production Parity

Never let a frontend preview promise visuals, controls, or capabilities that the live backend/renderer does not actually honor.

### What we caught & fixed in Croft
- **Dead / lying controls removed:** Removed the Studio `Link Color` picker once we verified `gnoweb` strips custom CSS on plain Markdown links, and matched Studio preview links to `gnoweb`'s built-in green (`PR #65`).
- **Faithful preview surfaces:** Removed per-theme background tints (`moss`/`ember`/`oak`) from `LivePreview` so the preview matched `gnoweb`'s real neutral dark/light background (`PR #58`).
- **1-to-1 on-chain state sync ("Studio as source of state"):** Audited every realm (`poll`, `guestbook`, `rsvp`, `feed`, `croft`) and replaced hardcoded `variant="outline"` / `"tip"` fallbacks with `croftkit.AccentButtonVariant(...)`, wired `CardStyleCompact` identically in preview and on-chain, and ensured clearing `AvatarURL`/`CoverURL` in Studio actually cleared them on-chain (`PR #66`).
- **Renderer-truthful building blocks:** Restricted Widget Studio elements strictly to the 8 Markdown/GFM primitives `gnoweb` supports inside `<gno-foreign>` (no fake `<form>` or interactive checkboxes), and switched `CalloutWidget` to native `gnoweb` alert syntax (`> [!INFO]`, `> [!TIP]`, `> [!WARNING]`) so callouts stay colored even with emojis off (`PR #54`, `PR #68`).
- **Explicit data-sync round trips:** Synced derived UI state (`rawTags`) when applying raw edited `Croftfile` source back to Studio (`PR #65`), and verified `?edit=` / `?fork=` round-trips against live chain state.

### Reusable QA Rule
> For every setting, toggle, color, layout mode, or preview block in the UI, trace it end-to-end to the live rendered output. If the target runtime cannot render it, **delete the control** rather than faking it in the preview.

---

## 2. Real-Viewport, Multi-Device & Light/Dark Browser QA

`tsc --noEmit` and unit tests will never catch layout clipping, double scrollbars, or unreadable Light-mode contrast. Test on real laptop and mobile viewports in both color schemes.

### What we caught & fixed in Croft
- **Real laptop desktop audit (`1536×791` Windows Chrome):**
  - Eliminated sticky header occlusion (`84.8px` covering the preview toggle), adjacent Windows double scrollbars, and `0.2px` subpixel root scrollbars (`lg:h-screen lg:overflow-hidden` + `@media (min-width: 1024px) { html, body { overflow: clip; overscroll-behavior: none; } }`) (`PR #59`, `PR #60`, `PR #61`).
  - Tightened above-the-fold spacing on `791px` laptops so primary actions (`Add Widget`) sit visible without scrolling (`PR #59`).
  - Fixed split-pane slider handle clipping (`z-20`) and guaranteed native `<dialog>` centering (`fixed inset-0 m-auto`) (`PR #55`, `PR #58`).
- **Real mobile audit (`390×844`):**
  - Collapsed secondary header actions into a compact `⋯` overflow menu so branding + primary CTA fit in a single ~49px row (`PR #50`).
  - Replaced a broken floating bottom preview pill that overlapped inputs with a sticky top `Builder | Preview` sub-bar (`PR #48`/`#50`).
  - Moved transient toasts to top-center below the header so they never cover preview footers or mobile inputs (`PR #52`).
- **Light-mode WCAG AA contrast & overflow:**
  - Replaced dark-only error banners (`bg-red-950/40 text-red-300`) with Light-mode high-contrast equivalents (`bg-red-50 text-red-900`) and tightened Light-mode AA tokens for Sky/Amber/Coral (`PR #50`).
  - Added `overflow-x-hidden min-w-0 break-words [overflow-wrap:anywhere]` across preview titles, headlines, and widget wrappers so long unbroken strings/URLs never cause horizontal overflow (`PR #50`).
  - Adapted 4-item grids to `2×2` on desktop to avoid `3 + 1` orphan rows (`PR #52`).

### Reusable QA Rule
> Run a dedicated pass at `1536×791` (desktop) and `390×844` (mobile) in **both Dark and Light modes**. Check: (1) zero root/double scrollbars, (2) zero header/toast occlusion, (3) zero horizontal overflow on 80-char unbroken tokens, (4) AA contrast on every alert/badge/button.

---

## 3. Destructive-Action Safety, Pre-Flight Validation & Form Ergonomics

Judges test edge cases, click Reset/Delete accidentally, and paste messy inputs. Catch every constraint **before** the user hits their wallet or backend.

### What we caught & fixed in Croft
- **1-click Undo on every destructive action:** Added persistent Undo toasts (surviving tab switches) for `Start blank`, `Use template`, template switches, `Remove`, `Reset`, `Auto-sort`, and drag-reorder (`PR #51`, `PR #52`).
- **Pre-flight validation matching backend limits:**
  - Checked on-chain slug uniqueness *before* opening Adena (`api/check-slug`).
  - Enforced exact byte caps (`4096 B` page, `512 B` per slot/widget), singleton widget caps, empty-row checks, and `allowMultiple` flags upfront.
  - On invalid submit, kept the CTA clickable, revealed all inline errors, and auto-scrolled/focused the first invalid field — while suppressing premature red borders on untouched brand-new items (`PR #51`, `PR #52`, `PR #57`).
- **Structured forms & clean display hygiene:**
  - Replaced raw multi-field textareas with structured forms (`ShowcaseForm` with status dropdown, `ExperienceForm`, multi-line textareas for long copy) (`PR #46`, `PR #51`).
  - Stripped internal identifiers from user-facing UI: removed raw `g1...` creator addresses and namespace prefixes from community widget titles and canvas badges, stripped trailing `_(domain)_` noise from CTA/links, removed cluttering tab count badges, and defaulted decorative widget emojis to `off` with a 1-flick toggle (`PR #62`, `PR #66`, `PR #70`, `PR #71`).
  - Sanitized DSL delimiters (`;`, `::`, multi-pipe `|`) with inline notices so user text can never corrupt serialized payloads (`PR #48`, `PR #52`).

### Reusable QA Rule
> Every destructive click needs Undo; every backend/chain constraint needs client-side pre-flight validation with scroll-to-first-error; zero raw addresses, internal IDs, or parser delimiters should leak into visible UI.

---

## 4. AI / LLM Pipeline Reliability & Anti-Hallucination Guardrails

*(Apply whenever your hackathon app includes AI generation, chat, or agent flows.)*

### What we caught & fixed in Croft
- **Never depend on a single free model in a live demo:**
  - Built a multi-provider fallback chain (`:free` primary capped tightly at `10s` → two independent paid fallback providers with a reserved `22s` timeout budget before Vercel's `60s` `maxDuration`) (`PR #60`, `PR #61`).
  - Added dynamic word-length timeout scaling + 1-click **Retry** buttons on failed turns without duplicating user bubbles (`PR #49`).
- **Prevent broken JSON leaks:** Added `looksLikeBrokenJson` so truncated upstream responses automatically roll over to the next fallback model instead of dumping raw broken JSON into the chat UI (`PR #57`).
- **Deterministic anti-hallucination post-processing:**
  - Added server-side URL grounding (`stripHallucinatedAdditions`) to strip any generated CTA/link URL whose domain never appeared in the conversation, and auto-normalized bare domains (`example.com` → `https://example.com`) (`2026-12-09`).
  - Enforced multi-select checkboxes on "which widgets/features?" clarification cards and stripped yes/no phrasing from follow-up pills so clicking any pill executes immediately (`2026-12-09`).
  - Preserved initial CTA copy/state until at least one assistant reply succeeds (`PR #61`).

### Reusable QA Rule
> Always test AI endpoints under timeout, 502, and truncated-JSON failures. Reserve budget for a fast paid fallback, add 1-click Retry, and enforce deterministic server-side grounding on URLs, enums, and schema fields.

---

## 5. Zero-Friction "Judge-in-60-Seconds" Onboarding & Copy Hygiene

A judge will not clone a repo, configure 6 env vars, and read 10 pages of docs just to see your core flow work.

### What we caught & fixed in Croft
- **Decoupled first-run actions:** Separated `SetUsername` and `SetAvatar` from portfolio creation so trying profile setup doesn't force-create an unwanted blank page (`2026-12-08`).
- **One-prompt zero-clone agent onboarding:** Collapsed `gnomcp` setup into a single self-contained prompt that installs `SKILL.md` from raw GitHub URL, checks/wires MCP, validates via `gno_eval`, funds a key, and publishes in 1 tx (`PR #67`).
- **Clear, jargon-free labels:** Renamed ambiguous labels (`Timeline` → `Updates`, `Widgets` → `Widget Studio`), removed unrequested hardcoded copy (`"Fuel the Change"`), and split the catalog cleanly into Intrinsic vs. Community widgets with search + pagination (`PR #70`).
- **Everyday editability:** Added 15-minute `EditPost` + author/owner `DeletePost`, username-or-address community member buttons, and an editable validated `Croftfile` modal (`PR #62`, `PR #69`).

### Reusable QA Rule
> Time a cold-start user from landing page to first completed core action. Eliminate every mandatory detour, ambiguous label, and unnecessary setup step.

---

## 6. Full-Repo Hardcoding, Version Bump & Environment Sync Sweep

Hardcoded testnet strings, stale version paths, and cached build-time env vars are the #1 cause of embarrassing last-minute bugs.

### What we caught & fixed in Croft
- **Full-repo version sweep (`/v0` → `/v1`):** Swept not just contracts, but `.github/workflows/test.yml`, `gnowork.toml`, `scripts/deploy.sh`, `scripts/seed.sh`, `README.md`, `agent/SKILL.md`, `docs/METRICS.md`, and Studio UI labels (`PR #64`).
- **Hardcoded testnet copy sweep:** Caught Onyx testnet faucet instructions sitting inside on-chain FAQ templates (`pagetype.gno`) and replaced them with mainnet-accurate copy (`PR #72`).
- **Next.js build-time `NEXT_PUBLIC_*` trap (live mainnet lesson):** Flipping `NEXT_PUBLIC_DEFAULT_NETWORK=mainnet` in Vercel Project Settings did **not** change the live site because Next.js bakes `NEXT_PUBLIC_*` into client bundles at **build time**. Studio kept showing `Croft Realm (Onyx)` and `Published on Onyx Testnet!` even while Adena published to mainnet, until we triggered a fresh **Redeploy with "Use existing Build Cache" unchecked** and verified both live SSR HTML and `/api/catalog` via `curl`.

### Reusable QA Rule
> Before launch, `grep -rn -i` the entire repo for old version numbers (`/v0`), testnet names (`onyx`, `testnet`, `faucet`, `localhost`), and hardcoded URLs. After changing any frontend env var on Vercel/Netlify/Cloudflare, **always redeploy without build cache** and verify live HTML + API responses with `curl`.

---

## 7. Mainnet / Production Gatekeeper & Deployment Dry-Run Readiness

Testnet behavior rarely matches mainnet 1-to-1. Discover every mainnet gatekeeper, gas multiplier, and timelock **at least 24 hours before the deadline**.

### What we caught & fixed in Croft
- **Compiler / linter version skew:** Fixed Gno `v1.9.0` local `cur` variable shadowing ahead of mainnet deploy (`PR #62`).
- **Mainnet contract & gas differences:** Mainnet used `r/sys/namereg/v0` (not testnet's `r/gnoland/users/v1`) and needed `31–33M` gas (5M failed OOG). Estimating exact byte storage deposit (`100 ugnot/byte`) + gas buffer beforehand prevented mid-deploy funding stalls.
- **Mainnet timelock vs. serial deploy scripts:** Testnet `gpao` activated in ~38 seconds, but mainnet GPAS enforced a **1-hour timelock** per package. Serial `deploy.sh` timed out at 180s; we switched to **parallel tier-by-tier batching** (Tier 1 → 5 parallel Tier 2 → 2 parallel Tier 3), cutting total deploy time from 9+ hours to ~3 hours.
- **Mainnet-only static/manual review rules:** Mainnet GPAS parked `croft/v1` in `in review queue` because it forbids `recover()`/`revive()` inside loops — even though `gno test` and `gno lint` both passed cleanly. Checking GPAS live immediately after broadcast and pinging core maintainers early surfaced the exact rule in time to patch and redeploy cleanly to the same path.

### Reusable QA Rule
> Never assume testnet parity. Ahead of launch: (1) check target-chain compiler/gatekeeper rules, (2) map dependency tiers for parallel deployment if timelocks exist, (3) pre-calculate storage + gas budgets with 1.5×–2× margin, (4) verify live gatekeeper/explorer status immediately after every broadcast.

---

## 8. Regression-Test Discipline, Portal Verification & Cutoff Hygiene

### What we caught & fixed in Croft
- **Regression tests on every fix:** Every bug fix shipped with a targeted test (`gno test ./gno/...` 10/10 PASS + `gno lint` + `tsc --noEmit` 0 errors) so late-night polish never re-broke earlier fixes.
- **Exact hackathon portal rules:** Verified the verbatim DoraHacks requirement (*two mandatory mainnet lines at the very top of BUIDL Details before `01:00 UTC`*) rather than guessing which field to edit.
- **Post-deadline timestamp discipline:** After the `01:00 UTC` cutoff, we deliberately did **not** push post-deadline commits to GitHub, did **not** re-edit DoraHacks, and skipped deploying the optional post-deadline demo package (`dice/v1`) so on-chain and GitHub timestamps stayed completely clean. When the Gno core team explicitly asked us to remove loop-`revive()` and redeploy `croft/v1` to the same path, we committed locally and redeployed without touching GitHub.
- **Live HTTP 200 verification before pitching:** Verified every public URL (`croft.incepture.dev` showing `Mainnet`, `croft/v1`, `home/v1`, all 5 widget realms, and the first live mainnet page `small-acts`) returned **HTTP 200** before posting in Discord.

---

## 9. Reusable Prompt Library (Ready to Bundle into a QA Skill)

Drop these prompts into your pre-submission QA skill to run each pass systematically on any future hackathon project:

### Pass 1 — Source-of-State & Preview Parity
> "Audit every control, toggle, theme, color, and preview element in the frontend against what the live backend/on-chain renderer actually renders. List every mismatch, hardcoded override, or faked preview feature. Remove controls the target runtime cannot support and wire every remaining control 1-to-1 end-to-end."

### Pass 2 — Real-Device Multi-Viewport & Light/Dark Audit
> "Inspect the app at `1536×791` desktop and `390×844` mobile in both Dark and Light modes. Report and fix any double or subpixel scrollbars, sticky-header/toast occlusion, above-the-fold crowding, modal centering bugs, horizontal overflow on long unbroken strings, or Light-mode WCAG AA contrast failures."

### Pass 3 — Destructive Safety, Validation & UI Hygiene
> "Audit every form, modal, and destructive action (reset, clear, delete, template switch, reorder). Ensure: (1) every destructive action has 1-click Undo, (2) all backend/chain byte, slug, singleton, and delimiter limits are validated pre-flight with scroll-to-first-error, (3) zero raw addresses, internal IDs, or parser syntax leak into user-facing UI."

### Pass 4 — AI / LLM Demo Resilience (if applicable)
> "Stress-test every AI route for slow upstream models, 502s, truncated JSON, and hallucinated URLs/parameters. Enforce a multi-provider fallback chain with reserved timeout budget under serverless `maxDuration`, 1-click Retry without duplicate bubbles, and deterministic server-side grounding."

### Pass 5 — Hardcoding, Version Bump & Production Env Sweep
> "Run a full-repo sweep across contracts/backend, frontend, API routes, CI workflows, deploy/seed scripts, templates, and docs for stale version paths, testnet names, faucet references, localhost URLs, and build-time env vars (`NEXT_PUBLIC_*`). Verify live production HTML and API routes with `curl` after a no-cache redeploy."

### Pass 6 — Mainnet / Production Gatekeeper Dry Run
> "Verify all target-chain/platform deployment rules before broadcasting: compiler/linter version rules, static gatekeeper restrictions, timelocks (batch independent packages by dependency tier), exact storage/gas cost estimates, and post-broadcast live status checks."

### Pass 7 — Final T-1h Submission & Pitch Gate
> "Verify every URL in the hackathon submission portal and pitch message returns HTTP 200 live, matches the exact required portal format/placement, and respects post-deadline commit/deploy timestamp hygiene."
