# Sentinel v8: the Overview as a strategic brief, context to continue from

For whoever picks this up next: Ayushman in another chat, Ankur, or either one's Claude.
File: `sentinel-mockup-dev-v8.html` (opens the same way as v7, workbook beside it). Written 21 Dec 2026.

All of the v8 work was done on 21 Dec 2026 in a chat thread that was not the Sentinel thread. This note carries what that chat knew, so the work can continue anywhere. Nothing else is needed from that chat except the two option images named under "Open decision".

## Where things stand

- `sentinel-mockup-dev-v8.html` is committed in the local git of this folder:
  - `647fe28` v8 as first built (About, four figures with small charts, an alert rail). Kept as a revert point.
  - `e02abb5` v8 with the Overview as a strategic brief. This is the current file.
- `sentinel-mockup-dev-v7.html` still has its own uncommitted edits (the health-panel detail work and `OVX_WATCH_RANKED`). They were not touched or committed.
- One decision is open: how to lay out the alerts. See "Open decision".

## Why v8 exists

VP feedback on the v7 Overview, shared 21 Dec 2026:

- "What to watch" was confusing and mapped almost one to one onto the scoring categories. Condense it into a sidebar alert (contract expiry, deal near close) rather than written insights, which are harder to get right than expected.
- The scoring radar used both colour and shape and took too much space. It should be clickable, with a tooltip per dimension.
- Phase 1 (January): the Overview as a polished HTML one-pager, with no scoring for now.

Ayushman's decisions on top of that, same day:

1. A new file, v8. No switch back to the old Overview.
2. "No scoring" means the account health score only. The modelled Lifetime value figure stays.
3. Five rule-based alerts (below). No advice, no owners, no status colours.
4. Ask Sentinel hidden. A company summary shows only where it has a named source.
5. The radar's colour-or-shape question waits for Phase 2.
6. **No charts on the Overview.** A chart makes the page analytical from the first glance. The Overview is strategic, for C-level readers; the charts are on the tabs.
7. Question-led wording, with as little text as possible.
8. Not wanted: a "What are they working towards?" block (customer priorities) and a block naming the customer's own people.
9. Wanted: the arrival animation, and a one-page download.

## What the Overview is now

One raised card, "Account brief", in Ankur's exhibit grammar (the page's one `--r-card` card with `--shadow-hero`, one 72px figure, the second ink for headings, hairlines rather than boxes).

- **Header row:** the kicker, the segment tags, a "Download one-pager" button.
- **The company in a line**, only when the company row has `source_name`. Under it: "Source: <name>, <month year>", plus "group profile" when the text is the parent's.
- **Three questions**, side by side, each with two answers (a figure, what it is, one line of facts) and links to the tabs:

| Question | First answer | Second answer | Links |
|---|---|---|---|
| What are they worth to us? | Lifetime net bookings, "booked since <month year>", year on year (the 72px figure) | Lifetime value, "modelled" where it is | Bookings, Lifetime value |
| What do we look after? | Arrays, sites, added in 12 months | Open cases, escalations and Sev 1 / Sev 2, change on a year ago | Install base, Service |
| What is coming up? | Renewals due in 12 months, contracts, unquoted | Open deals, count, closing in 12 months | Renewals, Deals |

- **Alerts** in a 360px column on the right (see "Open decision").
- **"Who is on it?"** under the card: account manager, customer success, systems engineer.
- A foot line: "Figures as of <date>" and Sources.

Every figure is read from the models the tabs use. The four tiles of v7 (`P10.stats`) are still built and are read for their values, but not drawn. "Year on year" is net bookings in the last 12 months against the 12 before; the hover says so.

### The alerts

Fixed rules, as of `D.meta.today`. At most five lines, overdue first. A line appears only when its rule fires; each opens its tab.

| Alert | Fires when | Opens |
|---|---|---|
| Renewal lapsed or unquoted | a renewal is lapsed, or due within 12 months with status "Not started" | Financials › Renewals |
| Close date passed | an open deal's close date is before today | Deals › Pipeline |
| Escalation open | an escalation is active | Service › Escalations |
| Deal near close | an open deal closes within 30 days | Deals › Pipeline |
| Contract expiring | a renewal falls due within 120 days | Financials › Renewals |

The thresholds are in `OVP1_RAIL` (`expiryDays: 120`, `closeDays: 30`, `max: 5`). "Contract expiring" uses the Renewals tab's renewals, not list prices: the older 120-day rule (`bookAlerts`, type `cliff`) prices from list price and gives $0 for the real sample accounts. For a group, its accounts' records are added together. The rules sit behind an (i) on screen and print as a footnote.

### Arrival, and the one-pager

- **Arrival:** once per account per visit (`window.__ovsSeen`): the company line, each question in turn, then the alerts and the team. About 1.5 seconds. Off under reduced motion, and skipped for the Overviews the app draws off screen to read peers (`window.__ov6Peer`).
- **Download one-pager:** opens the print dialog with the title set to "<account> - account brief - <date>". The print layout hides the app's chrome and adds a masthead (Everpure mark, "Sentinel · Account brief", account name, as-of date and fiscal quarter, "Internal · confidential"), the alert rules as a footnote and a sources line. One landscape page on A4 and on Letter. A one-click PDF would need a server; that belongs to the real product.

## What v8 turned off, and how to bring it back

| What | How it is off | To bring back |
|---|---|---|
| Health score, radar, six categories, What to watch, status key, "How this is judged", Present | not drawn; their code still runs inside `ov5Page` | add them back to the page assembly (Phase 2) |
| The account health row on the other tabs | `const AHP = { on: false, ... }` | `on: true` |
| Ask Sentinel: its button, its three menu entries, "draft the email" on the home page | `const ASK_ON = false` | `true` |
| The footer's "See this page in its previous layout" | not shown on the Overview only (`onOvP1`) | remove the condition |
| The fallback to George's older account home (it showed a score) | `renderOverview` always draws the brief, in either look | see the wrapper near "the previous Overview, unless" |
| AI-written company summaries on the Overview | shown only with `source_name` | `showD` in the About block |

## Where it lives (search for these; line numbers shift)

- `Sentinel v8` : every change carries this in a comment.
- `<style id="sentinel-v8-overview">` : all the brief's styles (classes `ovs-*`), including the narrow layouts, the arrival and the print sheet.
- `const briefP1` : inside `ov5Page`; builds the card, the alerts, the team row and the masthead. The page is assembled just under it.
- `const OVP1_RAIL` : the alert thresholds.
- `const ASK_ON`, `const AHP` : the two switches above.

## Open decision: the alerts take too much room

With few alerts the column is mostly empty tint and still takes a third of the width (seen on Alderman Digital, `A-0003`, two alerts). Two fixes were mocked on 21 Dec, not built. Ayushman has the two images ("Alerts option A - fourth question", "Alerts option B - bar across the top").

- **Option B, recommended: a bar across the top.** One tinted bar, about 44px, between the tabs and the card: the kicker "Alerts", then each alert as its label and figure with a hairline between, the (i) at the right. The line of facts moves to hover, and prints under each alert on the one-pager. The card takes the full width and "Who is on it?" becomes its fourth column, people stacked. The page stays the same height (about 808px at 1440 wide) whatever the number of alerts. Five alerts fit on one line at 1440; below about 1180 the bar wraps.
- **Option A: a fourth question in the card.** The alerts move into the card as "What needs attention?", keeping their line of facts; the team row stays below. With two alerts the column is half empty, though white rather than grey. With five the card grows by about 85px and gaps open above the links in the other columns.
- To weigh: the VP's words were "sidebar alert". A still reads as a column on the right; B does not.

Still to settle when building B: the no-alerts state ("Nothing to flag." or no bar), the facts line on touch screens, the arrival order.

## Known issues, not fixed

- **Kentworth's Pipeline tab disagrees with the Overview.** For the made-up accounts, Deals › Pipeline draws "Today · 18 Aug" and, for Kentworth Group, "$9.8M total open pipeline, 4 deals". The registers as of 14 Nov 2026 hold 8 open deals, $11.2M, which the Overview shows. The real sample accounts agree across the two (Sample Account 01: 15 deals, $36M). Worth fixing, or avoiding, before a C-level click-through.
- **The Company tab still shows AI-written summaries**, and on Sample Account 01 the text names a real company. The named-source rule is on the Overview only.
- **Two things are called "Alerts":** the Overview's, and the header button, which opens the older subscription list (empty by default).
- Deals › Win/loss logs a console error for Sample Account 01. It is in v7 as received.
- The workbook is not fully scrubbed and stays out of git. Do not paste real customer names or hostnames into a chat or a note.

## Checks run on `e02abb5`

- Six accounts at 1440×900 (Kentworth Group, Alderman Group, Sample Accounts 01 and 04, two groups): no script errors, the whole page on one screen, no clipped text, no sideways scroll.
- Two accounts at 1280, 1180, 1024 and 768 wide: below 1180 the alerts sit under the card; below 900 the three questions stack.
- Every link and alert line opens its tab, by mouse and by keyboard. The (i) tooltip shows. The download sets the file name and restores the title.
- Eight other tabs: no errors, no health row, no Ask button. George's older look also draws the brief on the Overview.
- Print: one page on A4 and on Letter for all six accounts.
- Not checked: a screen reader, a real printer, Safari or Firefox.

## How Ayushman works on this file

- He decides what goes on the page, item by item. Propose, show it on the real page, then build what he picks.
- As little text on the page as possible.
- Commit before a change, so it can be reverted. v7's pending edits are his or Ankur's: leave them.
