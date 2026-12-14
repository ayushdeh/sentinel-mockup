# Sentinel v7: Overview account health categories, merge context

For Ankur (and his Claude), to merge Ayushman's Overview category work into the main mockup.
File: `sentinel-mockup-dev-v7.html`. Workbook: `c360-registers.xlsx` beside it. Written 14 Dec 2026.

## What changed, in one paragraph

The Overview layout is unchanged (the v10 page: score, radar, category table, What to watch, four tiles, About). What changed is the set of six health categories and how the status is set. Profit moved out of the score into **Value** (shown in How this is judged and on the Present slides; the on-page strip is off), **Adoption** and **Relationship** are new, **Footprint** is renamed **Install base**, Retention is narrowed to renewals, and a **money gate** makes an account At risk when renewals are at risk, whatever its average.

## The categories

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

## Decisions and why

1. **Health is what the account does; value is what it is worth.** Profit lifted profitable-but-leaving accounts (Sample Account 01: Profit 83 pulled a 38 Retention up to 61 Watch).
2. **Satisfaction was too thin for a sixth of the score.** It was three views of one survey stream, often with too few responses. Relationship adds who we know and how often we meet them, from the contacts and interactions sheets.
3. **Adoption is the leading sign of renewal**, so it gets its own category instead of sitting inside Retention.
4. **Install base matches the tab name.** It adds two measures that almost always have data, so the category is scored more often.
5. **Money gate:** when Retention is At risk and renewals are lapsed or unquoted, the account is At risk. A plain average let $3M at stake read Watch (Kentworth Group, 59).
6. **Scoring rules are otherwise unchanged:** 100 / 50 / 0 a measure, a category needs 2 scored measures, the account score is the mean of the scored categories, bands under 55 / 55–69 / 70+.

## Where it lives (search for these; line numbers shift)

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

- `OVX_RECUT = false` brings back the old six (Growth, Profit, Footprint, Support, Retention, Satisfaction) everywhere.
- `OVX_GATE = false` lets the status follow the score alone.
- `OVX_VALUE_STRIP = true` shows the Value strip under the health card (removed at Ayushman's request: it repeated the Lifetime value tile).

## Provisional, needs sign-off (George)

- Bands for the new measures: renewals lapsed (any = at risk), arrays reporting (90% / 70%), software in support (95% / 85%), executive sponsor (named, not negative, contact within 180 days), buying roles (all 4 / 3 / 2 or fewer), meetings (3+ and not halved / 1–2 / none).
- The money gate rule itself.
- Whether Detractors should come back.

## Data notes

- Contacts and meetings are measured to the latest interaction on record, not to the as-of date, because the interaction data stops about 90 days before 14 Nov 2026.
- The Relationship list in What to watch shows contact names from the workbook.
- `c360-registers-scrubbed.xlsx` is not fully scrubbed: `company.what_they_do` still names real customers. The workbook is kept out of git.

## History (local git in the Sentinel folder)

| Commit | What |
|---|---|
| `6cf69fc` | v7 as received |
| `c4c48cb` | v7.1 executive first screen (tried, then reverted) |
| `28061d5` | Revert of v7.1 |
| `d1743c7` | v7.2 categories recut, Value strip, money gate |
| `8f957a4` | v7.3 rules panel, Relationship in What to watch, Present wording |
| (next) | v7.4 Value strip removed from the page |

To merge, take `git diff 6cf69fc HEAD` (the v7.1 pair cancels out).

## Checks run

Syntax check of the app script. Renders at 1440×900 of Sample Account 01, Kentworth Group (A-0005) and the group (P-RT10): no page errors, `__c360Errors` empty, and the page's own score check (`ovxVerify10`) passes. Both switches were rendered off and restore the earlier behaviour. Present slide 3 fits its 1280×720 frame.
