# Croft Expansion Proposal: from "on-chain homepage" to "on-chain page platform"

**Positioning:** Croft becomes the place on Gno.land where you publish a page for **anything**: yourself, a project, an event, a community, or a fundraising campaign. Every page is built from widgets, and visitors can **act** on the page (sign, tip, vote, RSVP, fund) in one transaction.

> Today we have Linktree + guestbook + Ko-fi. The goal is Carrd + Luma + Ko-fi + Snapshot-lite + a directory, on-chain and composable, without blowing up the package count.

> [!IMPORTANT]
> **The timing matters more than any single feature.** Nothing is on Onyx yet (`DEC-004`), so the `/v0` data model can still change. Once deployed, it can't. The one change we have to decide **now** is **page identity**: today widget state is keyed by the **owner address**, which means one page per person. Every page type below needs state keyed by a **page ID** instead. Making this change after deploy would mean shipping a `/v1` of every realm.

---

## 1. Platform foundation (do first, needed for everything else)

| Change | What it means | Cost |
|---|---|---|
| **Pages, not people** | `Page{ID, Kind, Owner, Editors, Slug}`. One owner can have many pages: `croft:alice`, `croft:alice/hackathon`, `croft:gnome-tavern`. Widgets key state by `pageID`. | Schema refactor of `croft/v0` + 3 widget realms (before deploy) |
| **Page types + templates** | `type = personal / project / event / community / campaign`. `:build` offers one-click starter Croftfiles for each type. | Pure data in `croftkit` + builder UI |
| **Editors / co-owners** | Owner adds editor addresses who can change slots but can't transfer or delete the page. Team pages become possible. | Small, owner-gated |
| **Ownership transfer** | Two-step handoff (`OfferTransfer` → `AcceptTransfer`). | Small |
| **Directory & discovery** | `:dir`, `:dir/events`, `:dir/projects`, plus tags, "recently updated" and "most active" (ranked by external visitor transactions, with team wallets excluded). | `croft/v0` render only |

---

## 2. Page types people can create

| Page type | Example | Widgets it uses |
|---|---|---|
| **Personal / creator** (today) | `croft:alice` | bio, links, feed, guestbook, tipjar |
| **Project / launch page** | `croft:alice/gnoswap-lite` | hero, showcase, roadmap, changelog (feed), poll, tipjar |
| **Event / meetup / workshop** | `croft:gno-lagos-meetup` | hero, schedule, **RSVP**, FAQ, guestbook as Q&A wall |
| **Community / DAO / guild hub** | `croft:gnome-tavern` | announcements (feed), **poll**, member list, links to DAO realm, FAQ |
| **Campaign / grant / bounty** | `croft:fund-gno-docs-translation` | hero, **funding goal** (tipjar campaign mode), donor wall, roadmap, updates |
| **Portfolio / resume** | `croft:bob/cv` | bio, showcase, badges, links |
| **Changelog / micro-blog** | `croft:project/updates` | feed (longer posts), tags |

---

## 3. Widget roadmap (kept lean on packages)

### Pure widgets: no new realms, ship inside `croftkit/v0`
`hero` (banner + CTA buttons) · `faq` · `roadmap`/`schedule` (dated milestones with status) · `showcase` (project cards: title, link, status badge) · `callout` · `code` (snippet) · `badges`. These are owner-authored static content, sanitized with the existing `SanitizeForTier` path, so the security surface doesn't grow.

### Stateful widgets: these generate recurring visitor transactions (Builder Retention prize)
| Widget | Package | Behavior |
|---|---|---|
| **Poll** | `r/<ns>/poll/v0` | One address, one vote. Options are capped, polls can close, results render as markdown bars. Fits communities, projects, creators. |
| **RSVP** | `r/<ns>/rsvp/v0` | Capacity cap, waitlist, `Cancel` refunds the attendee's storage deposit (same fairness pattern as Retract), and the owner can mark check-ins. This is the "on-chain Luma" pitch. |
| **Funding goal** | extend `tipjar/v0` | `goal`, campaign title, progress bar, donor wall. **Still non-custodial**: funds are forwarded in the same transaction, so there is no escrow and no refund logic to get wrong. |

Package count: **8 → 10** (+poll, +rsvp). Everything else goes into packages we already have.

---

## 4. Stretch ideas (after the above, only if time allows)
- **Owner badges / attestations:** an owner awards a badge (for example "attended Gno Lagos #3") to RSVP'd addresses, and it shows on the attendee's personal page. This creates a network effect between pages.
- **Agent-native pages:** extend `agent/SKILL.md` so an AI agent can create an event page plus RSVP from a single prompt ("make me a meetup page for Friday, 40 seats"). This is a strong demo moment.
- **DAO-owned pages:** let a realm (DAO) own a page. ⚠️ This conflicts with our current invariant that user-only writes reject realm callers. It needs a separate, explicit, audited path. **I recommend deferring this.**

---

## 5. Proposed schedule (deadline 18 Dec 01:00 UTC, `/v0` freeze ~13 Dec)

```mermaid
flowchart LR
  A["E1: Page-ID refactor + editors + transfer<br/>30 Nov - 3 Dec"] --> B["E2: Page types, templates, pure widgets<br/>3 - 6 Dec"]
  B --> C["E3: poll + rsvp + tipjar goal<br/>6 - 10 Dec"]
  C --> D["E4: Directory, tags, agent skill update<br/>10 - 12 Dec"]
  D --> E["Freeze /v0, docs, security review<br/>12 - 14 Dec"]
  E --> F["Onyx batch deploy + onboarding<br/>14 - 17 Dec"]
```

Each phase ends with `gno test` passing, `e2e.sh` extended, new threat tests added (vote stuffing, RSVP over capacity, editor privilege escalation, goal-display spoofing), and the lab logs updated.

> [!WARNING]
> Every new feature competes with M6 (README, ARCHITECTURE, SECURITY, DEMO) and with getting **≥15 real external pages**. Judges reward polish and real users, not feature count. If we fall behind, cut from the bottom up: E4 stretch ideas first, then RSVP check-ins and badges.
