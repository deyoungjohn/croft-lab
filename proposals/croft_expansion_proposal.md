# Croft Expansion Proposal: From "On-Chain Homepage" to "On-Chain Page Platform"

> **Status:** Merged Proposal (Cloud Orchestrator + Local Orchestrator, 2026-11-30) — ready for user sign-off (`DEC-006`) before starting `E1`.

**Positioning:** Croft is a zero-hosting, composable, untrusted-plugin **on-chain page platform** on Gno.land where anyone can publish a page for **anything**: themselves, a project, an event, a community/DAO, or a funding campaign. Every page is assembled from verifiable Gno widgets, indexed by search engines via `gnoweb`, authorable by browser, Croftfile, or AI agent (`gnomcp`), and lets visitors **act directly on the page** (sign, tip, fund, vote, RSVP) in one transaction.

> Today we have Linktree + guestbook + Ko-fi. The goal is **Carrd + Luma + Ko-fi + Snapshot-lite + an on-chain directory**, composable across Gno realms and secured by our untrusted-plugin model — without blowing up the package count.

> [!IMPORTANT]
> **Why timing matters more than any single feature:** Nothing is deployed to Onyx yet (`DEC-004`), so the `/v0` data model can still change cleanly. Once deployed, Gno packages are immutable. The one foundational change we must make **first** is **page-scoped identity** (supporting multiple pages per owner instead of 1 page per address). Doing this after deploy would force a `/v1` of every realm.

---

## 1. Platform Foundation (Do First — Unlocks Everything Else)

| Change | What It Means | Architectural Detail & Cost |
|---|---|---|
| **Pages, not just people** | `Page{ID, Type, Owner, Editors, Slug, Tags}`. One owner can create a primary page (`croft:alice`) plus named sub-pages (`croft:alice/hackathon`, `croft:alice/gnoswap-lite`), capped (e.g., 5 pages per address) to prevent spam. | Refactor `croft/v0` + widget realms before Onyx deploy. |
| **Page-scoped widget state (zero import cycles)** | Stateful widgets key state by `(owner address, pageID string)` (where `pageID == ""` is the default/Mode B standalone page and `pageID == slug` is a Croft page). | **Resolves multi-page + Mode B cleanly:** widgets still never import host, owner auth (`Hide`/`Purge`/`Post`/`Close`/`CheckIn`) and non-custodial `tipjar` forwarding to `owner` remain 100% self-contained and unspoofable, and Mode B `home/v0` works out of the box. |
| **Page types + 1-click templates** | Croftfile adds optional `type:` (`personal \| project \| event \| community \| campaign`) and `tags:` (≤5). `:build` offers 1-click **Starter Templates** pre-filling a Croftfile for each type, plus **"Fork this page"** on `:source:<slug>`. | Pure data in `croftkit/v0` + builder UI in `croft/v0`. |
| **Editors / co-owners** | Owner can add/remove editor addresses who can update content/slots but cannot transfer ownership, manage editors, or delete the page. Unlocks team & community pages. | Small, owner-gated in `croft/v0`. |
| **Two-step ownership transfer** | `OfferTransfer(cur, slug, newOwner)` → `AcceptTransfer(cur, slug)`. Safe handoff for project/event/community pages. | Small, owner-gated in `croft/v0`. |
| **Directory & discovery** | Upgrade landing page (`""`) + add `:dir`, `:dir/personal`, `:dir/project`, `:dir/event`, `:dir/community`, `:dir/campaign`, tag filters, "recently updated", and "most active" (ranked by external non-owner visitor transactions, excluding team wallets). | `croft/v0` render routes only. |
| **Visual polish in `gnoweb`** | Use `<gno-frame>` cards, crisp section dividers, progress bars, and structured tables across themes (`ember`, `oak`, `moss`) so pages look intentionally designed out of the box. | Pure rendering polish in `croftkit/v0` & `croft/v0`. |

---

## 2. Page Types People Can Create

| Page Type (`type:`) | Example Slug | Real-World Analogy | Core Widgets Used |
|---|---|---|---|
| **`personal`** (Personal / Portfolio / Resume) | `croft:alice`, `croft:bob/cv` | Read.cv / Linktree + Guestbook | `bio`, `showcase` (deployed realms/repos), `links`, `feed`, `guestbook`, `tipjar` |
| **`project`** (Project / Protocol Hub & Changelog) | `croft:alice/gnoswap-lite` | Product Hunt + Changelog + Docs Home | `hero`, `showcase`, `roadmap`, `feed` (changelog), `poll`, `tipjar`, `guestbook` (Q&A) |
| **`event`** (Event / Meetup / Workshop RSVP) | `croft:alice/gno-lagos-meetup` | Luma (on-chain) | `hero`, `roadmap` (schedule), **`rsvp`**, `faq`, `guestbook` (Q&A wall) |
| **`community`** (DAO / Working Group / Guild Hub) | `croft:alice/gnome-tavern` | Notion + Snapshot-lite | `hero`, `feed` (announcements), **`poll`**, `links` (DAO/realm links), `faq`, `guestbook` |
| **`campaign`** (Crowdfund / Grant / Micro-Bounty) | `croft:alice/translate-gno-docs` | Ko-fi / Kickstarter-lite | `hero`, **`tipjar` (goal mode)**, `roadmap` (milestones), `feed` (updates), `guestbook` |

> **Immediate Adoption Wedge:** `project` and `event` pages solve a real, immediate need inside `#gnome-tavern-hackathon` and the Gno Discord — every hackathon team can spin up a zero-hosting project hub, changelog, poll, or demo-day RSVP page on Onyx in under 90 seconds.

---

## 3. Widget Roadmap (Lean Package Count)

### Pure Widgets — Zero New Realms (Ship Inside `croftkit/v0`)
All owner-authored static blocks sanitized through the existing `SanitizeForTier` pipeline (no expansion of the security surface, zero extra `gpao` packages):
- **`hero`** — banner title, subtitle, and validated `https://` CTA links.
- **`showcase`** — structured project/realm cards (title, `https://` or Gno `$source` link, short description, status badge).
- **`roadmap`** — milestones / event schedule items with status (`done` / `active` / `planned`) or date/time labels.
- **`faq`** — clean Q&A accordion/list blocks.
- **`callout`** — `<gno-frame>` highlight box for announcements, warnings, or key info.
- **`code`** — fenced code/CLI snippet block (great for developer/project hubs).

### Stateful Widgets — Recurring Non-Owner Transactions (Builder Retention Prize)
| Widget | Package | Behavior & Security Invariants |
|---|---|---|
| **Poll** | `gno.land/r/<ns>/poll/v0` | Owner creates a question + 2–5 options + optional block-height deadline. **1 address = 1 vote** (no vote stuffing). Owner can close early. Renders Unicode bar charts + `<gno-button>` vote links. |
| **RSVP** | `gno.land/r/<ns>/rsvp/v0` | Event capacity cap + optional waitlist. 1-click RSVP; **`Cancel` refunds the attendee's storage deposit** (same fairness invariant as `guestbook.Retract`). Owner can mark check-ins. The "on-chain Luma" pitch. |
| **Funding Goal** | Extend `gno.land/r/<ns>/tipjar/v0` | Optional `goal=<GNOT>` and `label=<title>` config on `tipjar`. Renders progress bar (`42 / 100 GNOT · 42%`), top backers wall, and latest notes. **Strictly non-custodial:** 100% forwarded to `owner` in the same tx; zero balance retained, no escrow/refund risk. |

**Total package count:** **8 → 10** (+`poll/v0`, +`rsvp/v0`). Everything else lives inside existing packages.

---

## 4. Stretch Ideas (Only If Ahead of Schedule)

- **Agent-native one-prompt creation:** Extend `agent/SKILL.md` with templates for all 5 page types so an AI agent creates an event page + RSVP or a project hub + poll from a single sentence (*"Make me a meetup page for Friday, 40 seats, with Q&A"*). *(High demo impact — target in `E4`.)*
- **On-chain attendance badges / attestations:** Event owners award a badge (e.g., *"Attended Gno Lagos #3"*) to checked-in RSVP addresses, displayed on the attendee's personal page — creating a cross-page social graph.
- **DAO-owned pages:** Allowing a realm (DAO) to own a page directly conflicts with our `T2` invariant (user-only writes reject realm callers) and would require a separate audited authority path. **Deferred to post-hackathon `/v1`.**

---

## 5. Merged Schedule & Cut-Line (Deadline: 18 Dec 2026, 01:00 UTC)

```mermaid
flowchart LR
  E1["E1: Page-scoped ID + editors + transfer<br/>30 Nov – 3 Dec"] --> E2["E2: Page types, templates, pure widgets<br/>3 – 6 Dec"]
  E2 --> E3["E3: poll/v0 + rsvp/v0 + tipjar goal<br/>6 – 10 Dec"]
  E3 --> E4["E4: Directory, tags, SKILL.md, polish<br/>10 – 12 Dec"]
  E4 --> FR["Freeze /v0, security audit & M6 docs<br/>12 – 14 Dec"]
  FR --> DEP["Onyx batch deploy + onboarding + demo<br/>14 – 17 Dec"]
```

### Verification & Security Gate (Every Phase)
Each phase (`E1`–`E4`) ends with:
- `gno test ./gno/...` green across all packages.
- `scripts/e2e.sh` extended and passing on local `gnodev`.
- New security tests added to `docs/SECURITY.md`:
  - **T13:** Editor privilege escalation (editor cannot transfer ownership, add/remove editors, or hide/delete page).
  - **T14:** Poll vote stuffing & voting after close/deadline.
  - **T15:** RSVP over-capacity rejection, `Cancel` deposit refund fairness, and non-owner check-in rejection.
  - **T16:** `tipjar` goal-mode zero-custody invariant + malformed goal config rejection.
- Lab logs (`MEMORY.md`, `FRICTION_LOG.md`) updated.

### Dual-Orchestrator Division of Labor
- **Cloud Orchestrator (remote devbox):** Heavy Gno package refactors, test suites, `e2e.sh` CI runs, and Onyx deployment scripts (`deploy.sh` / `seed.sh`).
- **Local Orchestrator (local machine):** Architecture/spec alignment, local `gnodev` + Adena browser UX QA (<90s builder flow & visual `gnoweb` checks), M6 docs, demo video recording, and parallel feature/doc work via the handoff protocol.

> [!WARNING]
> **Scope discipline & cut-line:** Every feature competes with M6 polish (`README.md`, `ARCHITECTURE.md`, `SECURITY.md`, `DEMO.md`, demo video) and real-user onboarding on Onyx (targeting ~10–15+ genuine external pages & non-owner interactions for judging credibility and the Builder Retention Prize — quality over an arbitrary count, with team wallets strictly excluded). If we slip, cut from the bottom up: **attendance badges first → RSVP waitlist/check-in second → `code`/`faq` pure widgets third**. Keep **E1 (multi-page + editors + transfer), `poll/v0`, `rsvp/v0` core, `tipjar` goal mode, and 1-click templates**.
