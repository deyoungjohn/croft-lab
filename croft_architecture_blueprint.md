# Croft — Architecture Blueprint (build spec)

> **For the implementing agent.** This is the build spec for Croft, a Gnome Tavern Hackathon entry on Gno.land. Build what it describes, in the milestone order given. Where it says **VERIFY**, check the current Gno source before writing code (the `examples/` folder and docs at the release Onyx runs), and record what you found in `docs/VERIFY.md`. Never invent a Gno API. If a verified API differs from a sketch here, follow the API and note the change.
>
> **Deadline:** submissions close **18 Dec 2026, 01:00 UTC**. Target submitting on **17 Dec**.
> **Network:** Gno.land testnet **Onyx** (`onyx-1`, RPC `https://rpc.onyx.testnets.gno.land:443`, faucet `https://faucet.gno.land`).

---

## 0. Product in one paragraph

Croft gives anyone a personal homepage that lives on-chain. The page is a Gno realm rendered by gnoweb (Gno.land's built-in web front end), so there's no frontend to host. Search engines can index it, and visitors can read the source behind every button. You make a page in one of three ways: describe it to your own AI agent (through gnomcp, the MCP server for Gno.land), click through a builder page in gnoweb, or paste a short text config. Pages are made of **widgets** such as links, a bio, a guestbook, a tip jar and a "now" feed. Widgets are separate packages and realms that any Gno project can import. Third parties can publish their own widgets, which Croft treats as **untrusted plugins**: they can't write to Croft's state, and their output is sanitized so they can't fake transaction buttons.

---

## 1. What changed after judging (and why)

Two independent judging passes ranked Croft in the top 3. One placed it #2, tied with the two ideas above and below it; the other placed it #3. Both raised the same weaknesses. This blueprint fixes each one:

| Judge finding | Fix in this blueprint | Where |
|---|---|---|
| "Technically just a page registry with widgets; where's the 40%?" | Widgets become a **plugin system with a security model**: an interrealm v2 widget contract, canonical-type checks on registration, output sanitisation against `<gno-button>` forgery, size and gas budgets, and a trust tier for verified vs community widgets | §4, §6, §8 |
| Judges without an MCP client can't try the agent path | **Three equal ways in:** agent, gnoweb **builder page** with txlink buttons, and a pasted Croftfile. The browser path is a first-class feature, not a fallback | §5 |
| gnomcp sessions are pre-release | A **day-1 spike** with a decision rule, plus agent writes that degrade to printed `gnokey` commands and txlinks | §10 (M0) |
| Storage-deposit refunds go to whoever deletes | Deletion is designed around that: **signers retract** (and get their deposit back), **owners hide** (no refund taken from the signer), and owners can purge only after a delay, which is documented | §6.4 |
| Make the "directory counter" real retention evidence | On-chain **metrics** (pages, non-owner interactions, unique visitors who act) rendered on the home page, with owner and self actions excluded | §6.6 |
| Agent validation should be rigorous | **One validator, on-chain:** the same Gno parser checks Croftfiles for agents (through a free read-only `qeval` query), for browser users and in tests | §6.2 |
| Gpao approval on every package | **Fewer, versioned packages** (one `/p/`, four `/r/`), deployed early in a batch; measure approval latency on day 1 | §3, §10 |
| Don't lean on unverified features (block hashes, `Accept: text/markdown`) | Croft uses neither. Agents read pages through gnomcp `render` and `eval` only | §7 |
| Mode B (graduating to your own realm) shows composability | Ship **one real graduated realm** plus **one third-party widget realm** that both import Croft | §6.7, §10 (M4) |

---

## 2. Success criteria (what "done" means)

1. Live on Onyx: host realm, four widget realms, `/p/` kit, one graduated example, one third-party demo widget.
2. A new user can make a page in **under 90 seconds** in a plain browser with Adena, no agent needed.
3. An agent with gnomcp can make the same page from a one-sentence description.
4. A visitor can sign a guestbook and tip GNOT through buttons on the page.
5. A malicious third-party widget **cannot**: change any Croft state, render a working `<gno-button>` or txlink that the page owner didn't set, or exceed its byte budget.
6. `gno test` passes for every package, in GitHub Actions CI.
7. README, architecture diagram and a demo video (≤ 3 min) are done; the DoraHacks submission is in by 17 Dec.
8. At least 15 real external pages exist on Onyx by submission (seeded from the Gno Discord).

---

## 3. Package layout

Gno packages are immutable, and every new path goes through gpao approval, so keep the number of packages small and version every path (`/v0`).

```
gno.land/p/<ns>/croftkit/v0      # pure library (no state)
  widget.gno        # Widget interface, RenderCtx, Budget
  croftfile.gno    # Croftfile parser + validator (single source of truth)
  safe.gno          # sanitisation helpers (wrap p/nt/markdown/sanitize or equivalent)
  theme.gno         # themes: ember | oak | moss (emoji/icon palettes)
  links.gno         # pure widget: links
  bio.gno           # pure widget: markdown bio
  *_test.gno

gno.land/r/<ns>/croft/v0         # host realm: pages, registry, router, builder UI, metrics
gno.land/r/<ns>/guestbook/v0      # stateful widget
gno.land/r/<ns>/tipjar/v0         # stateful widget (no custody)
gno.land/r/<ns>/feed/v0           # stateful widget ("now" posts)

# demonstration of composability (M4)
gno.land/r/<ns>/home/v0           # graduated Mode B realm for the team's own page
gno.land/r/<ns2>/dice/v0          # third-party widget from a DIFFERENT namespace/key
```

`<ns>` is the namespace you register on Onyx.

**VERIFY:**
- **Namespace registration:** how `r/sys/names` / `r/sys/namereg` registration works on Onyx (another entry registered `nym-receipts001` through `r/sys/namereg/v0.Register`), and whether names have format rules. Register on day 1.
- **Sanitize package:** the exact path and functions of the sanitize package (judges cite `p/nt/markdown/sanitize/v0` and `sanitize.Block*`, which escapes `<gno-button`).
- **Other packages:** the paths of `avl`, `txlink` (`p/moul/txlink`), `ufmt`, and the testing helpers.

### Repo layout

```
croft/
  gno/                      # all .gno packages, mirroring the chain paths
    p/croftkit/v0/...
    r/croft/v0/...
    r/guestbook/v0/...
    r/tipjar/v0/...
    r/feed/v0/...
    r/home/v0/...           # graduated example
    thirdparty/dice/v0/...  # third-party widget example
  agent/
    SKILL.md                # Croft skill for gnomcp-enabled agents
    examples/*.croft       # sample Croftfiles
  scripts/
    deploy.sh               # gnokey addpkg batch for Onyx
    seed.sh                 # create demo pages from separate test keys
  docs/
    ARCHITECTURE.md  SECURITY.md  VERIFY.md  DEMO.md  METRICS.md
  .github/workflows/test.yml  # gno test ./gno/...
  README.md  LICENSE (Apache-2.0)
```

---

## 4. Core concepts

| Concept | Definition |
|---|---|
| **Page** | A record owned by one address: handle, title, theme, an ordered list of widget slots, timestamps |
| **Handle** | URL key: `gno.land/r/<ns>/croft/v0:<handle>`. Either the owner's registered namespace (if they hold one) or `g1xxxx…` (the first 10 characters of their address) |
| **Widget kind** | A named renderer, e.g. `links`, `bio`, `guestbook`, `tipjar`, `feed`, or a third-party kind like `dice.roll` |
| **Slot** | One instance of a kind on a page, plus a small config string |
| **Trust tier** | `core` (first-party, imported statically), `verified` (third-party, approved by Croft maintainers), `community` (third-party, unreviewed; shown boxed with a warning and stripped of interactive elements) |
| **Croftfile** | A line-based text config describing a whole page. Agents write it, people can paste it, and the chain validates it |

---

## 5. User entry points (all three are first-class)

### 5.1 Browser builder: no agent, no CLI

`Render("build")` on the host realm shows a step-by-step builder made of txlink buttons:

```
# 🔥 Build your Croft
Step 1 — Claim your page      [Claim]            (txlink → Claim())
Step 2 — Title & theme        [Set title] [🔥 Ember] [🌳 Oak] [🌿 Moss]
Step 3 — Add widgets          [+ Links] [+ Bio] [+ Guestbook] [+ Tip jar] [+ Feed]
Step 4 — Or paste a Croftfile [Apply Croftfile]
Your page → gno.land/r/<ns>/croft/v0:<handle>
```

- Buttons are built with `txlink` and open gnoweb's `$help` call form with arguments prefilled. The user signs with Adena.
- Fields that need free text (title, bio, links) open the `$help` form for that function with a single argument.
- Show `Render("build")` only when the viewer has no page. Owners see `Render("edit:<handle>")`, which has reorder (↑/↓) and remove buttons for each slot.

**VERIFY:** whether `txlink` supports prefilled arguments plus an empty free-text argument; how gnoweb `$help` renders forms; and how the v1.7 `<gno-button>` element differs from txlink markdown links. Use whichever gives the cleanest builder.

### 5.2 Agent (gnomcp)

The user has their own MCP client (Claude, etc.) with gnomcp installed, plus the Croft skill (`agent/SKILL.md`, §7). The agent:

1. reads the widget catalog (`Render("catalog")` or `eval` of `Catalog()`),
2. writes a Croftfile,
3. validates it for free (`eval` of `Validate(src)`),
4. writes it:
   - **Testnet:** the user approves a scoped gnomcp session, and the agent calls `ApplyCroftfile(src)`.
   - **Otherwise:** the agent prints a ready-to-sign `gnokey maketx call …` command and a txlink.

### 5.3 Paste a Croftfile

On the builder page, the "Apply Croftfile" button opens the `$help` form for `ApplyCroftfile(src)`. This is how a user can take a Croftfile from any chatbot, even one with no gnomcp.

---

## 6. Detailed design

### 6.1 Widget contract (`p/<ns>/croftkit/v0/widget.gno`)

```go
package croftkit

// RenderCtx is passed by value; widgets get no handles to host state.
type RenderCtx struct {
    Owner   address // page owner
    Handle  string
    Cfg     string  // slot config (already length-checked by host)
    Theme   string
    PagePath string // e.g. "gno.land/r/<ns>/croft/v0:alice" for building links
}

type Budget struct {
    MaxBytes int // max rendered bytes for this slot (core: 4096, community: 1024)
}

// Widget is implemented by every renderer, first- or third-party.
// Render must be pure with respect to host state: it may read its OWN realm state.
type Widget interface {
    Kind() string                      // "links", "dice.roll" (third-party kinds must be "<ns>.<name>")
    Describe() string                  // one line for the catalog
    ValidateCfg(cfg string) error      // called by host on write
    Render(ctx RenderCtx) string       // markdown fragment
}
```

Rules:
- Core widgets (`links`, `bio`) are pure values in `croftkit`. Stateful core widgets live in their own realms and expose an adapter value that implements `Widget`.
- The host **never** passes a `realm` value (`cur`) to a widget. Widgets get only plain data.
- Third-party widgets register with `RegisterKind` (§6.5) and are subject to tiers and budgets.

**VERIFY (interrealm v2):**
- **Storing third-party interface values:** whether the host realm can store and call an interface value whose concrete type is defined in another realm package, and what the spec's canonical-type check requires (Interrealm v2 §11.3, plus §4.1 and §10 on authority).
- **Fallback if not:** a third-party widget slot instead renders a `<gno-frame>` (gnoweb v1.7) that embeds `gno.land/r/<ns2>/dice/v0:widget/<owner>`, which keeps third-party code out of the host's execution entirely. Pick whichever is supported, document why in `docs/SECURITY.md`, and keep the tier rules either way.

### 6.2 Croftfile format (`croftkit/croftfile.gno`)

The format is line-based, with no dependency on a JSON library. It's deterministic and fully tested.

```
# comments start with '#'
title: Alice — Go dev, Lagos
theme: ember
widget: bio | Building tiny things on gno.land.
widget: links | GitHub=https://github.com/alice ; X=https://x.com/alice
widget: feed
widget: guestbook | max=200
widget: tipjar | amounts=1,5
```

Grammar:
- Each line is `key: value`.
- Allowed keys are `title` (once), `theme` (once) and `widget` (repeatable, order kept).
- A widget line is `<kind> [| <cfg>]`.

Limits (constants, enforced in `Parse`):

| Limit | Value |
|---|---|
| Whole file | ≤ 4 KB |
| Title | ≤ 80 characters |
| Slots | ≤ 12 |
| Config per slot | ≤ 512 bytes |
| Links per links slot | ≤ 8, scheme `https://` only; `javascript:` and `data:` are rejected |
| Characters | Printable characters only; control characters rejected |

API:

```go
type Spec struct { Title, Theme string; Slots []Slot }
type Slot struct { Kind, Cfg string }

func Parse(src string) (Spec, error)          // syntax + limits
func Format(s Spec) string                     // canonical form (round-trips)
```

The host realm's `Validate(src string) string` parses the file, then runs each kind's `ValidateCfg`. It returns `"ok"` or a human-readable list of errors with line numbers. Agents call it through `eval` (free, read-only). The browser path gets the same errors when a call aborts.

### 6.3 Host realm (`r/<ns>/croft/v0`)

**State:**

```go
var (
    pages     avl.Tree // handle -> *Page
    byOwner   avl.Tree // owner address string -> handle
    kinds     avl.Tree // kind -> *KindEntry
    metrics   Metrics
    admins    avl.Tree // maintainers allowed to set trust tiers (start: deployer)
)

type Page struct {
    Handle   string
    Owner    address
    Title    string
    Theme    string
    Slots    []croftkit.Slot
    Created  int64 // block height
    Updated  int64
    Hidden   bool  // owner unpublished
}

type KindEntry struct {
    Kind     string
    Tier     string  // core | verified | community
    Source   string  // pkgpath that registered it
    W        croftkit.Widget
    Disabled bool    // maintainers' kill switch
}
```

**Write functions.** All are crossing functions taking `cur realm` per interrealm v2 (**VERIFY** the exact syntax).

| Function | Caller | Behaviour |
|---|---|---|
| `Claim(cur, handle string)` | user | `handle == ""` means an address alias. A non-empty handle must be a namespace the caller controls (**VERIFY** how to check ownership in `r/sys/names`). One page per owner |
| `ApplyCroftfile(cur, src string)` | owner | Parse + validate + replace title, theme and slots in one step. Creates the page if it doesn't exist (implicit Claim with an address alias) |
| `SetTitle(cur, title)` / `SetTheme(cur, theme)` | owner | Granular edits for the browser builder |
| `AddSlot(cur, kind, cfg)` / `RemoveSlot(cur, i)` / `MoveSlot(cur, i, dir)` | owner | Granular edits |
| `SetHidden(cur, bool)` | owner | Unpublish or republish |
| `RegisterKind(cur, w Widget)` | a realm (not a user) | Third-party registration; tier starts at `community`. Kind must be prefixed with the caller realm's namespace |
| `SetTier(cur, kind, tier)` / `Disable(cur, kind, bool)` | admin | Curation and kill switch |

Every write function:
1. Gets the caller from interrealm context.
2. Rejects calls from realms unless documented (`RegisterKind` *requires* a realm caller).
3. Enforces ownership.
4. Updates `Updated` and the metrics.

**Read functions** (safe for `eval`):

```go
func Validate(src string) string
func Catalog() string                  // kinds, tiers, descriptions, cfg hints (plain text)
func PageOf(owner string) string       // handle or ""
func Croftfile(handle string) string  // canonical export → enables "fork this page"
```

**Render routes:**

| Path | Shows |
|---|---|
| `""` | Landing page: what Croft is, a "Build yours" button, live metrics, the latest 10 pages, featured pages |
| `<handle>` | The page itself |
| `build` | The builder (§5.1) |
| `edit:<handle>` | Owner controls (buttons; viewable by anyone, but every call is owner-gated on-chain) |
| `catalog` | All widget kinds, their tiers and an import snippet for each |
| `source:<handle>` | That page's Croftfile, with a "Fork this page" button |
| `metrics` | The detailed metrics table (§6.6) |

**Page render pipeline:**

```
header (title, theme icon)
for each slot:
    entry = kinds[slot.Kind]; if missing/disabled -> "⚠️ widget unavailable"
    out = entry.W.Render(ctx)
    out = enforceBudget(out, tier)        # truncate with "…"
    out = sanitizeForTier(out, tier)      # §8.2
    if tier == community: wrap in a quote block labelled "Community widget · <source>"
footer: "Built with Croft · [view source]($source) · [Croftfile](:source:<handle>) · [Make yours](:build)"
```

### 6.4 Stateful widget realms

#### Guestbook (`r/<ns>/guestbook/v0`)

```go
type Entry struct { Signer address; Msg string; Height int64; Hidden bool }
var books avl.Tree // owner -> *avl.Tree(seq -> *Entry)
```

| Function | Caller | Rule |
|---|---|---|
| `Sign(cur, owner, msg)` | anyone except the owner | msg ≤ 280 bytes, sanitized; at most 1 entry per signer per owner per ~1 day of blocks (**VERIFY** that a block-height or time source is available) |
| `Retract(cur, owner, seq)` | the signer | Deletes the entry; the signer gets the storage-deposit refund |
| `Hide(cur, seq, bool)` | the owner | Flags the entry; nothing is deleted, so no refund is moved |
| `Purge(cur, seq)` | the owner | Allowed only on hidden entries older than N blocks; the owner gets the refund (documented in SECURITY.md) |

**Storage-deposit note:** deposits are 100 ugnot per byte stored, and the refund goes to whoever deletes the data. A 280-byte entry plus overhead is roughly 0.03–0.05 GNOT of deposit. The Retract/Hide/Purge split keeps that fair. **VERIFY** which account is charged the deposit for a realm write made in a user's transaction, and adjust the docs to match.

The widget adapter renders the last 10 visible entries and a **[✍️ Sign the guestbook]** txlink to `Sign` with `owner` prefilled.

#### Tip jar (`r/<ns>/tipjar/v0`), no custody

| Function | Caller | Rule |
|---|---|---|
| `Tip(cur, owner, note)` | anyone except the owner | Reads the coins sent with the transaction (**VERIFY** the current banker API, e.g. `banker.OriginSend()` and `NewBanker(BankerTypeRealmSend)`). Only `ugnot` is accepted, minimum 0.1 GNOT. **Forwards the whole amount to the owner in the same transaction.** Records `(tipper, amount, note ≤ 80 bytes, height)` |

- The realm holds no balance after any transaction. Add a test that asserts this.
- The cfg `amounts=1,5` sets which preset buttons show (1 to 3 values, each 0.1 to 100 GNOT).
- Render shows the total received, the top 5 tippers and the latest 5 notes.

**VERIFY:** whether txlinks or `$help` can attach `-send` coins. If they can't, the button opens `$help` with instructions, and the agent and CLI paths print `gnokey … -send 1000000ugnot`.

#### Feed (`r/<ns>/feed/v0`)

| Function | Caller | Rule |
|---|---|---|
| `Post(cur, text)` | owner of a Croft page | ≤ 280 bytes; keeps the last 50 posts (older ones deleted, and the refund goes to the poster) |

Render shows the latest 5 posts, newest first.

#### Wiring

The stateful realms find a page's owner by importing the host only for read-only lookups (`croft.PageOf`). That would create an import cycle, so put the owner check in each widget realm by address instead: the guestbook keys by owner address directly, and the host passes `ctx.Owner`. **Rule: widget realms never import the host realm.** The host imports the widget realms' adapters.

### 6.5 Third-party widgets

1. The third party deploys `r/<ns2>/dice/v0` (demo kind `dice.roll`: "roll a d20 for your visitors"; it's deterministic per height, with no randomness claims). It implements `croftkit.Widget` and calls `croft.RegisterKind(cross, myWidget)` once from an `init` or a setup function.
2. The host checks:
   - the caller is a realm,
   - the kind prefix matches the caller's namespace,
   - the canonical type is defined in the caller's package (**VERIFY** §11.3),
   - `Describe()` is ≤ 120 bytes.
3. The new kind starts at tier `community`. An admin can promote it to `verified` after reading its source on gnoweb, and record the review in the catalog.
4. Page owners add it like any other kind. Community widgets render boxed, budgeted and sanitized (§8.2).

### 6.6 Metrics (retention evidence)

```go
type Metrics struct {
    Pages, VisiblePages int
    Interactions        int   // guestbook signs + tips + feed posts by NON-owners (feed: owner-only, counted separately)
    UniqueActors        avl.Tree // addresses that made any write (excluding admins)
    UniqueVisitorsActing avl.Tree // non-owner actors on someone else's page
    ByFunction          avl.Tree // fn name -> count
    ImportsKnown        []string // third-party kinds registered (adoption)
}
```

- The landing page shows pages, unique actors, unique visitors acting and third-party widgets.
- `docs/METRICS.md` explains that team-funded wallets don't count toward the Builder Retention Prize, so the seed scripts use clearly labelled team keys and their activity is listed separately (an `admins`/`team` set excluded from the public counters).

### 6.7 Mode B: graduated realm (`r/<ns>/home/v0`)

This is the team's own homepage, written as a standalone realm. It imports `croftkit` plus the `guestbook`, `tipjar` and `feed` adapters, and composes them in its own `Render` under its own namespace. That proves the widget packages are reusable outside the host. The agent skill includes a template for generating one (§7). The README section "Use Croft widgets in your realm" shows the roughly 15-line import snippet.

---

## 7. Agent integration (`agent/SKILL.md`)

The skill tells any gnomcp-enabled agent to:

1. **Check the chain:** `onyx-1` for writes; any configured chain for reads.
2. **Read** `Catalog()` through gnomcp eval, and use only the kinds listed.
3. **Ask** for the essentials only if they're missing: title, which links, guestbook or tip jar yes/no.
4. **Write** a Croftfile, keeping it under the limits (it should quote them).
5. **Validate** with `Validate(src)` and fix until it returns `ok` (at most 3 attempts, then show the errors to the user).
6. **Write it to the chain:**
   - If the user has approved a scoped session (allowed paths `gno.land/r/<ns>/croft/v0` and the widget realms, low spend cap, short expiry), call `ApplyCroftfile`.
   - Otherwise print both a `gnokey maketx call` command and the txlink for `ApplyCroftfile`, with the source URL-encoded.
7. **Reply** with the page URL and offer to graduate the page to Mode B.
8. **Mode B:** generate `home.gno` from `agent/templates/home.gno.tmpl`, then run `gno test` locally. Deploy only on testnet and only with explicit user approval.
9. **Never** put user secrets, keys or session tokens in a Croftfile, a post or a chat message.

**Inference cost:** bring your own agent. Croft runs no model and holds no API keys. A Croftfile is a small structured output, and because validation is on-chain and free, retries are cheap. Hosted onboarding (a GNOT fee per page plus a capped free tier) is roadmap only. Say so plainly in the README.

**VERIFY:** gnomcp tool names (`render`, `eval`, `call`, session tools) and the session-scoping fields in the current gno-mcp release. Write the skill against what's actually there.

---

## 8. Security model (`docs/SECURITY.md`)

### 8.1 Threats and controls

| # | Threat | Control | Test |
|---|---|---|---|
| T1 | Someone edits another user's page | Every write is gated on `caller == page.Owner` | `TestEditByStrangerPanics` |
| T2 | A realm calls write functions pretending to be a user | User-only functions reject realm callers; `RegisterKind` requires one | `TestRealmCallerRejected` |
| T3 | Text from users or widgets **forges a `<gno-button>` or txlink**, e.g. a fake "Tip" that pays an attacker | All user text and all community-widget output goes through sanitize; core widgets build buttons only from owner-set, validated fields | `TestGuestbookButtonForgeryEscaped`, `TestCommunityWidgetCannotEmitButton` |
| T4 | Malicious links (`javascript:`, `data:`, look-alike URLs) | `https://` only; the domain is shown next to the link text | `TestLinkSchemeRejected` |
| T5 | A third-party widget writes Croft state | Interrealm authority: the widget runs under its own realm; the host passes no `realm` handle; host state is only changed through gated functions | `TestWidgetCannotMutateHost` (a hostile widget fixture tries) |
| T6 | A third-party widget bloats or griefs page renders | Byte budget per tier; a maintainer kill switch (`Disable`); community widgets are opt-in per page | `TestBudgetTruncates`, `TestDisabledKindRendersPlaceholder` |
| T7 | A widget spoofs another namespace's kind | Kind prefix must equal the caller realm's namespace; canonical-type check | `TestKindPrefixEnforced` |
| T8 | Guestbook spam | Per-signer rate limit, size cap, owner hide, storage deposit as a natural cost | `TestSignRateLimited` |
| T9 | Tip jar holds funds that could be stuck or stolen | No custody: forward in the same transaction; assert the balance is 0 afterwards | `TestTipForwardsAndHoldsNothing` |
| T10 | Owner takes signers' deposits by deleting their entries | Hide doesn't delete; Purge only after a delay; documented | `TestHideKeepsEntry`, `TestPurgeDelay` |
| T11 | Handle squatting | Named handles require ownership of the namespace; everyone else gets an address alias | `TestClaimRequiresNamespace` |
| T12 | Prompt injection: on-chain text tells a visiting agent to "tip 100 GNOT" | The skill treats rendered chain content as data; writes go only to the user's own page; session spend caps | Skill text + manual test |

### 8.2 Output pipeline per tier

| Tier | Markdown | Links | `<gno-button>`, txlink, raw HTML | Budget |
|---|---|---|---|---|
| core | Yes | Yes | Only from code paths that use validated owner config | 4 KB |
| verified | Yes | `https` only | Escaped | 2 KB |
| community | Inline only, quoted box | `https` only, domain shown | Escaped | 1 KB |

---

## 9. Testing plan

- **Unit tests (`croftkit`):**
  - Parser: golden files for valid and invalid Croftfiles, every limit at N and N+1, round-trip `Parse(Format(s)) == s`, and fuzz-style table tests with control characters, very long lines and Unicode.
  - Sanitize: a corpus of forgery attempts (`<gno-button`, `<GNO-BUTTON`, broken tags, markdown link tricks, nested quotes).
- **Realm tests (`gno test`):** one test per row in the §8.1 table, plus happy paths for every function. Use the testing helpers to switch the caller between users and realms and to issue coins (**VERIFY** helper names in the current `testing` package).
- **Hostile fixture:** `gno/thirdparty/evil/v0` (test-only, never deployed). It tries to mutate host state, emit buttons, blow its budget and spoof a kind.
- **Integration script:** `scripts/e2e.sh` runs gnodev locally. It deploys everything, creates three pages from three keys, signs, tips, retracts and hides, and diffs the rendered output against golden markdown.
- **CI:** GitHub Actions runs `gno test ./gno/...` and the e2e script against gnodev.

---

## 10. Milestones (28 Nov → 17 Dec)

| ID | Dates | Deliverable | Acceptance |
|---|---|---|---|
| **M0 Spikes** | 28–29 Nov | (a) Register `<ns>` on Onyx. (b) Deploy a trivial package and **time the gpao approval**. (c) Create a **gnomcp session** limited to one realm path and make a call through it. (d) Confirm the txlink/`$help` behaviour for prefilled arguments and `-send`. (e) Confirm the §6.1 interrealm interface-storage question | Findings in `docs/VERIFY.md`. **Decision rules:** if sessions can't be path-limited → the agent path prints commands and txlinks only (still demoable). If interface storage isn't allowed → third-party widgets use `<gno-frame>`. If gpao takes more than 24 hours → deploy all packages by 2 Dec in one batch and freeze paths |
| **M1 Kit + host** | 30 Nov–3 Dec | `croftkit` (parser, sanitize, links, bio, themes) + host realm (pages, Claim, ApplyCroftfile, granular edits, Render routes `""`, `<handle>`, `source:`), full unit tests | A page made from a Croftfile renders on gnodev; tests green |
| **M2 Stateful widgets** | 4–7 Dec | guestbook, tipjar, feed + adapters, rate limits, retract/hide/purge, no-custody tips | Security tests T1–T4 and T8–T10 green; **deployed to Onyx** |
| **M3 Builder + plugins** | 8–10 Dec | `build` / `edit` / `catalog` routes, RegisterKind + tiers + budgets + kill switch, hostile fixture, metrics | T5–T7 and T11 green; a new user makes a page in a browser in under 90 s |
| **M4 Agent + composability** | 11–12 Dec | `agent/SKILL.md`, templates, the Mode B `home/v0` realm, third-party `dice/v0` from a second key | The agent makes a page from one sentence; `home/v0` and `dice/v0` live on Onyx |
| **M5 Real users** | 13–15 Dec | Post in `#gnome-tavern-hackathon` on Discord; onboard at least 15 external pages; fix friction | Metrics page shows external pages and visitors acting |
| **M6 Ship** | 16–17 Dec | README, ARCHITECTURE diagram, SECURITY.md, demo video, DoraHacks submission | Every item in §12 checked |

Buffer: 17 Dec is kept free for fixes. Don't start new features after 15 Dec.

---

## 11. Demo video script (≤ 2:45)

1. **0:00** Hook: "Your homepage, on-chain, with its source one click away. No hosting, no code."
2. **0:15** **Browser path:** a fresh Adena wallet, the `build` page, Claim, Ember theme, add links, guestbook and tip jar. The page is live. (Shows judges they can do it too.)
3. **0:55** **Agent path:** in Claude with gnomcp, "Make me a page: Go dev in Lagos, GitHub and X, guestbook, tip jar." The agent reads the catalog, validates, writes through the session, and the page appears.
4. **1:30** A second wallet signs the guestbook and tips 1 GNOT. Show the tip arriving at the owner, and the tip jar's balance staying at 0 (on gnoscan).
5. **1:50** **Security beat:** a guestbook message trying `<gno-button …>` renders as plain text. A community widget is boxed and can't fake a button.
6. **2:10** **Composability:** `catalog` shows the third-party `dice.roll`; `r/<ns>/home/v0` imports Croft widgets in about 15 lines.
7. **2:30** The metrics page: N pages, M visitors acting. End on the repo and README.

---

## 12. Submission checklist

- [ ] All packages deployed on Onyx; links listed in the README
- [ ] Project name "Croft" (no "Gno" prefix; no implied official branding)
- [ ] Public repo, Apache-2.0, credits for imported packages
- [ ] `gno test` green in CI; badge in the README
- [ ] README sections: What · Try it in 60 s (browser) · Try it with an agent · Croftfile reference · Widgets & how to import them · Write a third-party widget · Security model summary · Architecture diagram · Metrics · Roadmap to mainnet (gpao, hosted onboarding) · Limits & known issues
- [ ] `docs/SECURITY.md` with the threat table and the storage-deposit notes
- [ ] `docs/VERIFY.md` with every API checked and the release it was checked against
- [ ] Demo video ≤ 3 min, real Onyx transactions
- [ ] DoraHacks short description + deployment link + repo + video

---

## 13. After the hackathon (Builder Retention Prize targets)

- **Mainnet:** submit the packages to gpao as soon as winners are announced. Keep paths stable (`/v0`).
- **Usage targets** (month 3 → month 6):
  - 50 → 100 unique addresses
  - 500 → 1,500 transactions
  - 20 → 50 monthly active addresses

  Guestbook signing, tips and feed posts are the recurring transactions.
- **Adoption:** at least one other project imports a widget or registers a kind. Approach the other Gnome Tavern builders (boards, quest games) with a ready-made widget PR.
- **Releases:** at least one per month (new themes, new core widgets) and two public updates a month.
- **Hosted onboarding (optional):** a small GNOT fee per page plus a capped free tier, for users who have no agent.

---

## 14. Open questions to settle in M0

1. Does `r/sys/names` expose a namespace-ownership check that a realm can call?
2. Can txlink or `$help` attach coins (`-send`) for the tip buttons?
3. Interrealm v2: can the host store and call third-party `Widget` interface values safely, and what exactly is the canonical-type check?
4. Which account pays the storage deposit for writes in a user's transaction?
5. gnomcp session fields: path allowlist, spend cap, expiry. Are they enforced as documented?
6. gpao approval time on Onyx, and whether new versions need re-approval.
7. Is a block-time or height source available for rate limits?

---

## 15. Reference links

- Event page and rules: https://dorahacks.io/hackathon/gnome-tavern/detail
- Gno docs: https://docs.gno.land · Getting started: https://docs.gno.land/builders/getting-started
- Interrealm v2: https://docs.gno.land/resources/gno-interrealm-v2
- Storage deposits: https://docs.gno.land/resources/storage-deposit
- Networks: https://docs.gno.land/resources/gnoland-networks
- gnoweb v1.7.0 release: https://github.com/gnolang/gno/releases/tag/v1.7.0
- gnomcp: https://mcp.gno.dev · repo: https://github.com/gnoverse/gno-mcp
- Onyx testnet post: https://gno.land/r/gnoland/blog:p/onyx-1
- gnodev: https://docs.gno.land/resources/gnodev · Playground: https://play.gno.land
- Adena wallet: https://adena.app · GnoScan: https://gnoscan.io
