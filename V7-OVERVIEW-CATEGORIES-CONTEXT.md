# Sentinel v7: Overview account health categories and the account health panel, merge context

For Ankur (and his Claude), to merge Ayushman's account health work into the main mockup.
File: `sentinel-mockup-dev-v7.html`. Workbook: `c360-registers.xlsx` beside it. Written 14 Dec 2026, updated the same day for the panel (v7.5 to v7.8) and on 15 Dec for the Bookings questions (v7.9, v7.10).

There are three pieces of work, in this order:

1. **The Overview categories** (v7.2 to v7.4): the six health categories and how the status is set.
2. **The account health panel** (v7.5 to v7.8): a compact row on every tab that shows where the account stands and how that tab moves the score.
3. **The Bookings questions, redrawn** (v7.9, v7.10): the five question cards on Revenue › Bookings (Question-led layout). It is separate from the health work; section 3 below.

## 1. The Overview categories

### What changed, in one paragraph

The Overview layout is unchanged (the v10 page: score, radar, category table, What to watch, four tiles, About). What changed is the set of six health categories and how the status is set. Profit moved out of the score into **Value** (shown in How this is judged and on the Present slides; the on-page strip is off), **Adoption** and **Relationship** are new, **Footprint** is renamed **Install base**, Retention is narrowed to renewals, and a **money gate** makes an account At risk when renewals are at risk, whatever its average.

### The categories

| Category | Scored measures | Context (not scored) |
|---|---|---|
| Retention | Renewals without a quote, **Renewals lapsed** (new), Support coverage | **Renewals due, 12 months** (new) |
| Growth | Bookings 12 months, pipeline coverage, advanced-stage pipeline, white space, deals that went nowhere | |
| Adoption (new) | Feature adoption, Fusion, SafeMode | Evergreen coverage |
| Install base (was Footprint) | Run-out 12 months, capacity in use, array load, **Arrays reporting** (new), **Software in support** (new) | Data reduction |
| Support | First-response SLA, open Sev 1/2, escalations, customer-raised case growth | Time to resolve |
| Relationship (replaces Satisfaction) | **Executive sponsor**, **Buying roles covered**, **Meetings, last 90 days** (all new), NPS, CSAT | Survey responses |
| Value (not in the score) | Net margin, median discount, bookings reversed | Lifetime value |

Detractors is still computed but not shown.

### Decisions and why

1. **Health is what the account does; value is what it is worth.** Profit lifted profitable-but-leaving accounts (Sample Account 01: Profit 83 pulled a 38 Retention up to 61 Watch).
2. **Satisfaction was too thin for a sixth of the score.** It was three views of one survey stream, often with too few responses. Relationship adds who we know and how often we meet them, from the contacts and interactions sheets.
3. **Adoption is the leading sign of renewal**, so it gets its own category instead of sitting inside Retention.
4. **Install base matches the tab name.** It adds two measures that almost always have data, so the category is scored more often.
5. **Money gate:** when Retention is At risk and renewals are lapsed or unquoted, the account is At risk. A plain average let $3M at stake read Watch (Kentworth Group, 59).
6. **Scoring rules are otherwise unchanged:** 100 / 50 / 0 a measure, a category needs 2 scored measures, the account score is the mean of the scored categories, bands under 55 / 55–69 / 70+.

## 2. The account health panel on every tab

### What it is

One row directly under a tab's sub-tab line and above its KPI strip: the account's score and status, the categories this tab feeds, and this tab's weakest scored measures as chips. Anything that does not fit on the one line goes into a "+N more" button. A toggle opens the detail in three columns:

1. **Account health, by category:** the six categories with their scores, this tab's marked, and the money gate when it applies.
2. **What the tab contributes:** each scored measure the tab owns, with its bands (on track / watch / at risk and the points each gives), its weight in the account score and what the score would be if it moved. A tab with more than two measures gets one line a measure, worst first, and a summary line ("with all on track the account would score 60; with all at risk, 47").
3. **Also on this tab, not scored here:** context rows, Value rows, and measures read on the tab but scored on another (for example NPS and CSAT are read on Company and scored on Service).

The panel reads everything from `ovxHealth`, which builds the Overview once off-screen, so the panel cannot disagree with the Overview. The score button opens the Overview. The open or closed state (`AHP.open`) is carried from tab to tab. Nothing is drawn on the Overview itself or on the contact page.

### Which tab owns which measures

A tab owns the scored measures whose next step in `OVX_STEPS` opens that section (and that view, for the keys that name one).

| Tab (key in `AHP_TABS`) | Feeds | Scored measures it owns |
|---|---|---|
| Revenue › Bookings (`revenue/Bookings`) | Growth | Bookings 12 months |
| Revenue › Renewals (`revenue/Renewals`) | Retention | Renewals without a quote, renewals lapsed |
| Revenue › CLV (`revenue/CLV`) | Nothing: CLV is Value | None (net margin is Value) |
| Deals, all four views (`deals`) | Growth | Pipeline coverage, advanced-stage pipeline, white space, deals that went nowhere |
| Install base, all four views (`install-base`) | Retention, Adoption, Install base | Support coverage, feature adoption, Fusion, SafeMode, run-out, capacity in use, array load, arrays reporting, software in support |
| Service (`service`) | Support, Relationship | SLA, open Sev 1/2, escalations, case growth, NPS, CSAT |
| Company (`company`) | Relationship | Executive sponsor, buying roles, meetings |

Every scored measure belongs to exactly one tab (checked). Lifetime value has no next step; it shows as context on CLV.

### How to turn it off or change it

- `AHP.on = false` removes the panel from every tab.
- `AHP_TABS` sets each tab's name, its context rows (`ctx`) and the measures read there but scored elsewhere (`also`: id and a note). Add a key there and the panel appears on that tab.
- `ovxScore(T, money)` is a pure function, so the "if it moved" scores are recalculated, not stored.

### Where it lives (search for these; line numbers shift)

| What | Anchor |
|---|---|
| Reading the account's health from any tab | `ovxHealth`, `ovxRuleMap`, `ovxHealthOf` (cached per account and as-of date in `window.__ovxHealthCache`; about 100 ms the first time) |
| The panel, its tab table and the flag | `const AHP`, `AHP_TABS`, `ahpTab`, `ahpPanel`, placed just before `ovxVerify10` |
| Bookings placement | `ahpPanel(A, 'revenue', 'Bookings')` before `bkWindowBand` in `bk4Page` and `bkqPage`, and before `if (BK_V2) bkWindowBand(…)` in the older `revBookings` |
| Every other tab | the `renderPanel` wrapper that follows `ahpPanel`; it inserts the panel after `.viewtabs`, and skips a page that already has one |
| Styles | the `.ahp*` rules at the end of the main style block, before the `@media (max-width: 900px) { #panel .ahp-body … }` line. `#panel .ahp` carries its own Everpure colour tokens so it also draws on the older theme (Company), and `html[data-theme="everpure"] #panel > .ahp` lifts the 1104px content cap so it matches the sub-tab line |

## 3. Bookings, the five questions redrawn (v7.9, v7.10)

The figures are as they were. The drawing changed, and in v7.10 the first-half-against-second-half comparison was taken out of Q1 to Q3 (see below).

| Question | Before | Now | Why |
|---|---|---|---|
| Q1 What are they buying, Q2 How are they buying, Q3 Who brings the deals | Q1 and Q3: columns that each fill 100% of their quarter. Q2: stacked dollars, no scale | Each quarter in dollars (or deals) on one scale with gridlines, and a 2px gap between the parts | A $50K quarter stood as tall as a $3M one, and with three or four deals a quarter the mix read as noise |
| Q4 Where is the growth coming from | A bridge with wide bars in register order | Rises first, then falls, largest first; narrower bars joined at the running total; the change in percent on the last total | Reads left to right as one sum |
| Q5 How much rests on a few deals | A Pareto: deal bars on a dollar scale and a running-share line on a percent scale | One bar is the window and a block is a deal, with the half-way point marked ("half of the $11M sits in the 10 largest deals"); below it the deals on one dollar scale | Two scales on one chart invite reading the line against the wrong axis |
| The card | The tab's label and question repeated inside the card, then the answer | The card opens on the answer (first sentence as the heading, the rest under it). A table row, a key entry or a mark under the pointer picks out the same series or deal everywhere in the card | The question is already in the tab directly above |

**The first half of the window against the second is off (v7.10, Ayushman's call).** v7 as received said "X went from 16% in the first half of the window to 0% in the second" and carried a Move column in Q1; v7.9 added two bars that drew that comparison. It does not hold up: the halves are not a fiscal period, they are unequal (6 quarters against 7 in a 36-month window), and the second includes an unfinished quarter. With `BKQ_HALVES = false` the cards drop the two bars and their brackets, the "went from … to …" sentence and the Move column. If a comparison over time is wanted later, fiscal years or the last 12 months against the 12 before are the sound cuts.

Also: a question with one series only (every dollar through direct sales) shows no key. The thin state (fewer than 4 deals) and the no-history state of Q4 are unchanged.

- Switches: `BKQ_VIZ2 = false` draws everything as in v7.8 (half comparison included, as received). `BKQ_HALVES = true` brings the half comparison back into the redrawn cards, as in v7.9.
- Code: `bkqNice`, `bkqLink`, `bkqFitHalves`, `bkqCols2`, `bkqBridge2`, `bkqConc`, placed just before `bkqRail`; the old `bkqCols`, `bkqBridge` and `bkqPareto` are kept. The branches are in `bkqCard` and `bkqShell` (search `BKQ_VIZ2`).
- Styles: `v7.9 · Bookings, the five questions redrawn`, after the last `.bkq-pls` rule; everything hangs off `.v2`.
- Colours are the app's own for each product line, way of buying and source; none were changed.

## Where the Overview work lives (search for these; line numbers shift)

| What | Anchor |
|---|---|
| Header comment and switches | `v7.2 · the categories recut`, `OVX_RECUT`, `OVX_GATE` |
| The six categories (old set kept) | `OVX_CATS`, `OVX_CATS_V1`, `OVX_VALUE` |
| New measures | the `if (OVX_RECUT)` block at the end of `ovxNewRows` |
| Money gate | end of `ovxScore` (returns `gate`) |
| Value strip (off) | `ovxValueStrip`, called beside `healthC2` in `ov10Build`; shown only when `OVX_VALUE_STRIP` is true |
| Category routing (tab, What to watch list, owner) | `OVX_SECT` |
| What to watch, Relationship list | `Relationship: () =>` inside `WI` in `ov10Build` |
| How this is judged | `ovxRulesPanel`, `OVX_RULE_ID`, `OVX_RULES_NEW` |
| Present slides | `unit`, `gate`, `val` in `deckData`; slide 3 in `deckSlides` |
| Styles | `v7.2 · Overview, the categories recut` at the end of the main style block |

## Switches

- `OVX_RECUT = false` brings back the old six (Growth, Profit, Footprint, Support, Retention, Satisfaction) everywhere. The panel follows, because it reads the categories from the Overview.
- `OVX_GATE = false` lets the status follow the score alone.
- `OVX_VALUE_STRIP = true` shows the Value strip under the health card (removed at Ayushman's request: it repeated the Lifetime value tile).
- `AHP.on = false` removes the account health panel from every tab.

## Provisional, needs sign-off (George)

- Bands for the new measures: renewals lapsed (any = at risk), arrays reporting (90% / 70%), software in support (95% / 85%), executive sponsor (named, not negative, contact within 180 days), buying roles (all 4 / 3 / 2 or fewer), meetings (3+ and not halved / 1–2 / none).
- The money gate rule itself.
- Whether Detractors should come back.
- How much one measure is worth. Each measure is worth 100 ÷ (measures in its category) ÷ (scored categories) points of the account score, so Bookings 12 months is up to 3 points and a measure in a two-measure category is worth more. The panel prints this on every tab, so the sign-off should look at it there.

## Data notes

- Contacts and meetings are measured to the latest interaction on record, not to the as-of date, because the interaction data stops about 90 days before 14 Nov 2026.
- The Relationship list in What to watch shows contact names from the workbook.
- `c360-registers-scrubbed.xlsx` is not fully scrubbed: `company.what_they_do` still names real customers. The workbook is kept out of git.
- Deals › Win/loss logs a console error for Sample Account 01 (`wl2:section: Cannot read properties of undefined (reading 'v')`, from `wl2WhySay`). It is in v7 as received and is not touched by this work.

## History (local git in the Sentinel folder)

| Commit | What |
|---|---|
| `6cf69fc` | v7 as received |
| `c4c48cb` | v7.1 executive first screen (tried, then reverted) |
| `28061d5` | Revert of v7.1 |
| `d1743c7` | v7.2 categories recut, Value strip, money gate |
| `8f957a4` | v7.3 rules panel, Relationship in What to watch, Present wording |
| `9ddf88c` | v7.3 this note |
| `f901cd9` | v7.4 Value strip removed from the page |
| `a79aa9b` | v7.5 `ovxHealth`: the account's health readable from any tab |
| `9f7c935` | v7.6 Bookings: the account health panel above the KPI strip |
| `d85218d` | v7.7 the panel on every tab |
| `318a53c` | v7.8 panel wording, and this note brought up to date |
| `017345c` | v7.9 Bookings, the five questions redrawn |
| latest (`git log --oneline`) | v7.10 Bookings, the first-half/second-half comparison off |

To merge, take `git diff 6cf69fc HEAD` (the v7.1 pair cancels out). `git revert <commit>` undoes any single step; reverting `d85218d` removes the panel from every tab except Bookings, and `AHP.on = false` removes it everywhere without touching the code. `BKQ_VIZ2 = false` restores the v7.8 drawing of the Bookings questions.

## Checks run

Syntax check of the app script. Renders at 1440×900 of Sample Account 01 (R-0001), Kentworth Group (A-0005) and the group (P-RT10): no page errors, `__c360Errors` empty, and the page's own score check (`ovxVerify10`) passes. Both Overview switches were rendered off and restore the earlier behaviour. Present slide 3 fits its 1280×720 frame. The panel was rendered on all 14 tab views for R-0001 and A-0005: exactly one panel on each, after the sub-tab line, on one line, with the open state carried from tab to tab; the only console error is the Win/loss one noted above. The Bookings questions were rendered for R-0001, A-0005 and the group at 12, 36 and 60 months, in Value and Deals, and for small accounts in the thin and no-history states, with no errors; with `BKQ_VIZ2` off the cards have the same sizes and text as v7.8.
