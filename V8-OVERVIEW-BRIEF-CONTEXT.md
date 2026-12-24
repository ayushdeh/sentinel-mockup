# Sentinel v8: the Overview as a strategic brief, context to continue from

For whoever picks this up next: Ayushman in another chat, Ankur, or either one's Claude.
File: `sentinel-mockup-dev-v8.html` (opens the same way as v7, workbook beside it). Written 21 Dec 2026; updated the same day, from the Sentinel thread, for v8.1 to v8.5, on 22 Dec for v8.6 to v8.8, on 23 Dec for v8.9 to v8.11, and on 24 Dec for v8.12.

All of the v8 work was done on 21 Dec 2026 in a chat thread that was not the Sentinel thread. This note carries what that chat knew, so the work can continue anywhere. Nothing else is needed from that chat except the two option images named under "Open decision".

## Where things stand

- `sentinel-mockup-dev-v8.html` is committed in the local git of this folder:
  - `647fe28` v8 as first built (About, four figures with small charts, an alert rail). Kept as a revert point.
  - `e02abb5` v8 with the Overview as a strategic brief (three questions, the alerts in a column on the right).
  - `456d70e` v8.1: the alerts as one bar across the top (option B below). `OVS_ALERT_BAR = false` restores the column.
  - `d11f314` v8.2: a try, the brief as eight questions on the score's six categories, with Feature adoption. `OVS_SIX = false` restores the three questions. Ayushman's verdict: "grid is good", but it looked like a table.
  - v8.3 (see `git log --oneline`): the same grid restyled so it no longer reads as a table. This is the current file.
- `sentinel-mockup-dev-v7.html` still has its own uncommitted edits (the health-panel detail work and `OVX_WATCH_RANKED`). They were not touched or committed.
- The alerts layout is decided: option B, built in v8.1. See "Decided: the alerts as a bar".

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
- **The company in a line**, only when the company row has `source_name`. Since v8.5 it runs the card's full width at 24px (`OVS_LEAD_WIDE`), about 90 characters a line, two lines for every account that has one; before, it was capped at 74ch at 18px, which left a third of the full-width card empty. Under it: "Source: <name>, <month year>", plus "group profile" when the text is the parent's.
- **Eight questions** in a 4 × 2 grid (v8.2, see the next section). Before v8.2, and with `OVS_SIX = false`: **three questions**, side by side, each with two answers (a figure, what it is, one line of facts) and links to the tabs:

| Question | First answer | Second answer | Links |
|---|---|---|---|
| What are they worth to us? | Lifetime net bookings, "booked since <month year>", year on year (the 72px figure) | Lifetime value, "modelled" where it is | Bookings, Lifetime value |
| What do we look after? | Arrays, sites, added in 12 months | Open cases, escalations and Sev 1 / Sev 2, change on a year ago | Install base, Service |
| What is coming up? | Renewals due in 12 months, contracts, unquoted | Open deals, count, closing in 12 months | Renewals, Deals |

- **Alerts** as one bar between the tabs and the card (v8.1). Before v8.1, and with `OVS_ALERT_BAR = false`: a 360px column on the right.
- **"Who is on it?"** as a row under the card: account manager, customer success, systems engineer. Ayushman does not want it as a fourth column of the card.
- A foot line: "Figures as of <date>" and Sources.

Every figure is read from the models the tabs use. The four tiles of v7 (`P10.stats`) are still built and are read for their values, but not drawn. "Year on year" is net bookings in the last 12 months against the 12 before; the hover says so.

### The eight questions (v8.2, a try)

Asked for on 21 Dec: regroup the cards by the score's six categories, see what can be added, and get Feature adoption onto the page. One grammar for every cell: the question (it is the door to the tab; the link rows are gone), one figure, what it is, one line of facts. Only the first figure is 72px. No score, no band, no status colour.

| Cell | Category | Figure | Facts | Opens |
|---|---|---|---|---|
| What are they worth to us? | Value | Lifetime net bookings, "booked since <month year>" | year on year | Financials › Bookings |
| Will they renew? | Retention | Renewals due in 12 months | contracts, unquoted | Financials › Renewals |
| What is in the pipeline? | Growth | Open deals | count, closing in 12 months | Deals › Pipeline |
| Are they using what they bought? | Adoption (new) | Feature adoption, % | "against <x>% across the industry" | Install base › Fleet |
| And over their lifetime? | Value | Lifetime value, "modelled" where it is | change on a year ago | Financials › CLV |
| What do we look after? | Install base | Arrays, sites | added in 12 months | Install base › Fleet |
| What is open with support? | Support | Open cases; escalations and Sev 1 / Sev 2 | change on a year ago | Service › Cases |
| Do we know the right people? | Relationship (new) | Buying roles covered, "n of 4" | meetings in the last 90 days | Company › Company profile |

The six answers of the three-question layout are all still there, re-homed. The two new figures are read from the measures the score is built on (`ovxHealthOf(OVXN).rows`: `featadopt`, `roles`, `meetings`), so they agree with the tabs and with the score when it returns. Where a measure has no data the cell shows a dash and says so ("no feature telemetry").

What each category could also carry, from measures that already exist (none of it is on the page; Ayushman picks):

- Retention: renewals lapsed, renewals without a quote, support coverage.
- Growth: bookings in the last 12 months with the change, advanced-stage pipeline, white space ("n features behind peers").
- Adoption: SafeMode coverage, Fusion, Evergreen coverage.
- Install base: capacity in use, arrays running out of capacity within 12 months, software in support.
- Support: first-response SLA met, median time to resolve.
- Relationship: executive sponsor and last contact, NPS and CSAT (often too few responses). The cell names no customer person.

To weigh: the VP found "What to watch" too close to a one-to-one map of the scoring categories. This layout is organised by the same six, as facts and not as judgements, and it is denser than three questions. The category names are not printed on the page.

### How the grid is styled (v8.3)

v8.2 put a hairline on every side of every cell, and Ayushman said it had "a tabular look". v8.3 keeps the eight questions where they are and changes only the drawing:

- **Worth is one panel down the left.** Its two questions share a rounded block on the stone tint of the alerts bar (`--desk`). An Ash version with the figures in white was built first and shown beside it; Ayushman chose stone. `OVS_WORTH = 'ash'` draws the dark one.
- **The six category questions are open entries.** Each sits under its own exhibit top rule (`--hair-strong`), with a 36px gutter between entries and no vertical rules.
- **Under the pointer** an entry's rule turns to ink, its question underlines and its chevron steps forward.
- The panel prints as it shows.

`OVS_SIX_RULED = true` brings the ruled lattice of v8.2 back. The styles are the last block of the style element (`.ovs-six.open`, `.ovs-six.open.ash`).

### A second arrangement to show George: Lifecycle (v8.6, 22 Dec)

Ayushman asked for another layout option to put in front of George, switched with a toggle. The card's header now carries a **Grid | Lifecycle** control; Grid (above) is the default and is unchanged. The choice holds from account to account until the page is reloaded. Which one stays is George's and Ayushman's call; nothing has been decided.

Lifecycle sets the same eight answers out in the order of the account's life with us, not as a grid of equals:

- **What it is worth** sits on one band of stone across the card: "What are they worth to us?" (the 72px figure) and "And over their lifetime?" (48px), each with its two lines of text beside the figure. As built, the band bled 24px into the card's padding so its text lined up with the stops. Ayushman: "the shading spacing is not proper on this" (it stopped 8px short of the card's border). Since v8.11 the band's edges are the content's edges, with 24px inside at the sides, 22px above it and 30px down to the line; its text is set in by 24px, so each question sits 24px right of its stop (the first and the fourth). `OVS_LC_BAND = 'bleed'` restores the old band.
- **One line with five stops** under it, left to right: What do we look after? → Are they using it? → What is open with support? → Will they renew? → What is in the pipeline? Each stop is a question (the door to its tab), one figure, what it is, one line of facts, as in the grid.
- **"Do we know the right people?"** moves to the right end of the "Who is on it?" row: our people and theirs on one line. It still names no customer person.
- The alerts bar, the company line, the team row, the download and the print sheet are the same in both.

Choices made in building it, for Ayushman to confirm or change:

- The adoption question reads "Are they using it?" here (in the grid: "Are they using what they bought?"), because the full question does not fit a fifth of the card on one line, and "it" follows from the stop before.
- The line does **not** run from bookings to lifetime value. An earlier draft had the bookings figure at the start of the line and lifetime value at its arrowhead. They are different measures: on Sample Account 01 lifetime value ($158M, "fully earned") is smaller than bookings ($457M), and an arrow from one to the other would mislead.
- The line is a rule with five markers and an arrowhead. It carries order, not data, so the "no charts on the Overview" decision stands, but it is the nearest thing to a diagram on the page.
- On arrival the line is drawn stop by stop (about 1.3 seconds, once per account, off under reduced motion).

`OVS_LAYOUT = { toggle: true, v: 'grid', headline: true }`: `toggle: false` removes the control (the page is then v8.5 to the pixel); `v` is the layout drawn first; `headline` is described next.

### A third arrangement: Headline (v8.9, 23 Dec)

Ayushman asked whether the Overview could be explored another way. Three directions were sketched in the chat with Kentworth Group's figures: Headline, Briefing (the same facts as four fixed sentences with the figures set large) and Then, now, next (three columns by time). He picked Headline. The control now reads **Grid | Lifecycle | Headline**; Grid is still the default, and Grid and Lifecycle are unchanged.

Headline sizes the same eight answers by how much they weigh:

- **Three money answers at poster size** (104px), side by side, each under its question: What are they worth to us? (booked so far), Will they renew? (renewals due in 12 months), What is in the pipeline? (open deals). Each keeps its line of what it is and its line of facts.
- **The other five as one line of facts** under a rule: lifetime value, arrays, feature adoption, open cases, buying roles. Each is a figure, what it is and its line of facts, at small size. They carry **no visible question**; the whole of each fact is the door to its tab (the question is still the button's name for a screen reader).
- No answer is dropped. The alerts bar, the company line, the team row, the download and the print sheet are the same as in the other two.

What Headline asks George: how much the first screen should carry, and whether money is what leads. It takes a position the other two do not: lifetime value, feature adoption, support and relationship sit in the small line.

Choices made in building it, for Ayushman to confirm or change:

- The three large figures are the same size. Booked so far is not set above renewals and pipeline.
- An answer that is a word ("None", where nothing renews or no deal is open) is set at 56px in the third ink, so an empty answer does not shout.
- The five facts have no questions, to keep the line quiet. If the page must stay question-led throughout, the questions can come back as a first line of each fact.
- On arrival the three figures rise in turn, then the line of facts fades in (about 1.3 seconds, once per account, off under reduced motion).

The two directions not built are still open: Briefing (more words; could be mistaken for AI-written insight even though every sentence would be a fixed template) and Then, now, next (close to the first three-question version). Advised against for Phase 1: an alerts-led page (the VP asked for the alerts to be condensed) and figures set against similar accounts (drifts back toward scoring).

`OVS_LAYOUT.headline = false` takes Headline off the control; the page is then v8.8 to the pixel.

### Headline redrawn as a front page (v8.10, 23 Dec)

Ayushman's verdict on v8.9: "The headline view is not distinct enough to the Lifecycle tab". He was right, and the reason is structural: both pages were a row of large figures, then a rule, then five small entries in columns (four of the five the same entries). Headline now has a different skeleton, set like a front page:

- **One lead:** "What are they worth to us?" with booked so far at 184px, its two lines of text under it.
- **Two seconds**, one above the other on the right, with a rule between: "Will they renew?" and "What is in the pipeline?", each at 72px with its two lines of text beside the figure.
- **One running line** under a rule, in the manner of the alerts bar: lifetime value, arrays, feature adoption, open cases, buying roles, each as its figure and its name, divided by short rules. The whole of each opens its tab.

What this version gives up, for Ayushman to confirm: in the running line the second lines of the five are **not drawn** (sites, escalations and severities, the change on a year ago, the industry figure, meetings). They are each fact's hover tip and are in its name for a screen reader, but they are not on the printed sheet. In Grid and Lifecycle they are all drawn. Booked so far is now clearly above renewals and pipeline (in v8.9 the three were equal).

`OVS_HEADLINE_LEAD = false` restores the Headline of v8.9 (the section above), to the pixel.

### A fourth arrangement: Questions (v8.12, 24 Dec)

Ayushman asked whether any absolutely distinct layout could be made. The answer given: Grid, Lifecycle and Headline are the same block (a question over a large figure with two small lines) placed three ways, inside the same frame (the alerts bar, the company line and the team row are about half the page in each). Without charts, the kind of page left is one set as running text. Two versions were sketched in the chat: Questions, and Briefing (the same facts as four fixed sentences). He picked Questions. The control now reads **Grid | Lifecycle | Headline | Questions**; Grid is still the default and the other three are unchanged.

What Questions is:

- **Lines of text, one size (22px).** Each line is a question in the accent ink followed at once by its answer in ink, the figure heavier (28px). The answers follow their questions and are not set in a column, so the list does not read as a table.
- **The second lines sit small at the right end** of each line (contracts and unquoted, sites, the change on a year ago, meetings). Nothing from the Grid is dropped.
- **The frame is folded in.** The company line is the answer to "Who are they?" (it opens Company) and the team is the answer to "Who is on it?" (the names; their roles small at the right end). There is no separate company line and no team row under the card: the card is one list of ten lines, nine where the account has no company line.
- **A whole line opens its tab**, as a question does in the other arrangements.
- **Answers that are not figures are set as words:** "No open deals", "No renewals due in 12 months", "No feature telemetry" (in the third ink); a team role with no name is named at the right end ("no customer success recorded"), and "Not recorded" stands where no one is.
- On arrival the lines rise in turn (about a second, once per account, off under reduced motion).

Choices made in building it, for Ayushman to confirm or change:

- The question "Who are they?" is new wording, written here.
- The team has no initials circles in this layout, and the roles are in lower case.
- The chevron after each question is kept as the mark of a door (not printed).
- No figure is large. That is the cost of this layout: no number stands out at a glance.

Still open from the same exchange: Briefing (four sentences). A correction made in the chat: as sketched it has fewer words than the Grid (about 40 against about 90 in the Grid's eight cells for Kentworth Group); it reads heavier because the words are sentences, and it leaves out lifetime value, the second lines and the questions. Directions looked at and left out: by time (the year ahead: drawn without a chart it becomes Lifecycle's line with dates, and it repeats the alerts bar), one answer at a time (in a still it looks like Headline, and it hides seven of the eight), ticks and crosses against the alert rules (the health score by another name).

`OVS_LAYOUT.questions = false` takes Questions off the control; the page is then v8.11 to the pixel.

### The alerts

Fixed rules, as of `D.meta.today`. At most five lines, overdue first. A line appears only when its rule fires; each opens its tab.

| Alert | Fires when | Opens |
|---|---|---|
| Renewal lapsed or unquoted | a renewal is lapsed, or due within 12 months with status "Not started" | Financials › Renewals |
| Close date passed | an open deal's close date is before today | Deals › Pipeline |
| Escalation open | an escalation is active | Service › Cases (the Escalations view is hidden in this build, so the tab opens on Cases) |
| Deal near close | an open deal closes within 30 days | Deals › Pipeline |
| Contract expiring | a renewal falls due within 120 days | Financials › Renewals |

The thresholds are in `OVP1_RAIL` (`expiryDays: 120`, `closeDays: 30`, `max: 5`). "Contract expiring" uses the Renewals tab's renewals, not list prices: the older 120-day rule (`bookAlerts`, type `cliff`) prices from list price and gives $0 for the real sample accounts. For a group, its accounts' records are added together. The rules sit behind an (i) on screen and print as a footnote.

### The bar opens (v8.7, 22 Dec, a try)

Ayushman asked whether the alerts should become a pop-up or a collapsible sidebar. The advice given, which he accepted for now: no. A pop-up hides the one thing on the page that says "act now", loses the figure and does not print; a sidebar takes back a third of the width (Lifecycle's five stops no longer fit) and, closed, is a pop-up; and putting each alert in the cell it belongs to recreates the one-to-one mapping the VP objected to. If the VP's word "sidebar" has to be met literally, a sidebar open by default in Grid only is the version to show, and that is a question for George.

Built in its place: a chevron at the bar's right end (beside the (i)) opens the bar where it is. Every alert stays in its row and gains its line of facts under it, with a hairline between alerts; an alert widens to as much as 380px where there is room. Closed is the default and is the bar of v8.1 plus the chevron. The state carries from account to account; with no alerts there is no chevron. Open, the bar is 63 to 98px tall at 1440 wide (44px closed), so the card moves down by that much. The print sheet is not affected: it already printed the facts.

`OVS_ALERT_EXPAND = { on: true, open: false }`: `on: false` removes the chevron (the page then matches v8.6 to the pixel); `open` is the state the page starts in. Styles: the last block of the style element (`.ovs-bx`, `.ovs-bar.open`). Checked: one to five alerts open on one row at 1440; mouse and keyboard, focus stays on the chevron; both layouts; no hover tip while the facts show; an alert still opens its tab.

### Arrival, and the one-pager

- **Arrival:** once per account per visit (`window.__ovsSeen`): the company line, each question in turn, then the alerts and the team. About 1.5 seconds. Off under reduced motion, and skipped for the Overviews the app draws off screen to read peers (`window.__ov6Peer`).
- **The sheet on A4 (v8.8):** the one-pager ran to a second page on A4 for the fullest account, the group Kentworth Biosciences (`P-002`), in Grid. Three things were spending the page: the app frame's 16px gutter stayed on in print (above, below and beside the sheet), an empty last grid row for the Sources panel cost a row gap, and the rows stood 16px apart. Now the gutter is off in print, the sheet has five rows with the foot line in the last, the Sources panel does not print (the foot line names the sources) and the rows stand 14px apart. `OVS_PRINT_FIT = false` restores the old sheet. Checked with real PDFs: all 81 accounts, both layouts, A4 and Letter, 324 sheets, each one page; the tightest (that group, Grid, A4) has 16px to spare.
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
- `const OVS_ALERT_BAR`, `const OVS_SIX`, `const OVS_SIX_RULED`, `const OVS_LAYOUT`, `const OVS_ALERT_EXPAND`, `const OVS_PRINT_FIT`, `const OVS_LEAD_WIDE`, `const OVS_WORTH` : beside `OVP1_RAIL`.
- The lifecycle: the block marked `Sentinel v8.6` in `briefP1` re-sets the eight cells built for the grid (`LIFE`, `REL`, the toggle `ltg`); its styles are the last block of the style element (`.ovs-lt`, `.ovs-lc`, `.ovs-ends`, `.ovs-path`, `.ovs-st`, `.ovs-rel`). Its arrival uses the class `golc`, removed when the arrival is over. The headline: the block marked `Sentinel v8.9` just after it re-sets the same cells (`HEAD`; `LAY` is the layout actually drawn); its styles (`.ovs-hl`, `.ovs-big`, `.ovs-rest`) and its arrival class `gohl` follow the lifecycle's. The front-page Headline (`OVS_HEADLINE_LEAD`) is the block marked `Sentinel v8.10` inside it; its styles follow (`.ovs-hl.ld`, `.ovs-ld`, `.ovs-side`, `.ovs-run`). The questions: the block marked `Sentinel v8.12` after the headline's re-sets the same cells as lines (`QS`), and a second block marked `Sentinel v8.12` just before `const card` adds the company line and the team as the first and last lines; the page carries the class `qsl` (no team row), the arrival class is `goq`, and the styles are the last block of the style element (`.ovs-qs`, `.ovs-ql`, `.ovs-qr`). The bar is built next to the rail in `briefP1` (`const bar`), the eight cells in the block marked `Sentinel v8.2` (`let SIX`). Their styles are the last two blocks of the style element (`.ovs-bar`, `.ovs-six`, `.ovs-cell`).

## Decided: the alerts as a bar (option B, built in v8.1)

With few alerts the column was mostly empty tint and still took a third of the width (seen on Alderman Digital, `A-0003`, two alerts). Two fixes were mocked on 21 Dec; Ayushman chose B the same day. As built: with no alerts the bar stays and says "Nothing to flag."; the facts line shows on hover and on keyboard focus (on a touch screen a tap opens the tab, which shows them); on arrival the bar fades in first. Each of those is a small change if he wants it otherwise. The two options, as they were put:

- **Option B, chosen: a bar across the top.** One tinted bar, about 44px, between the tabs and the card: the kicker "Alerts", then each alert as its label and figure with a hairline between, the (i) at the right. The line of facts moves to hover, and prints under each alert on the one-pager. The card takes the full width. (The mock made "Who is on it?" the card's fourth column; Ayushman did not want that, so it stays a row under the card.) The page stays the same height (about 808px at 1440 wide) whatever the number of alerts. Five alerts fit on one line at 1440; below about 1180 the bar wraps.
- **Option A: a fourth question in the card.** The alerts move into the card as "What needs attention?", keeping their line of facts; the team row stays below. With two alerts the column is half empty, though white rather than grey. With five the card grows by about 85px and gaps open above the links in the other columns.
- To weigh: the VP's words were "sidebar alert". A still reads as a column on the right; B does not.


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

## Checks run on `d11f314`, and again on v8.3

- Kentworth Group, Alderman Digital, Sample Account 01, a group (Alderman Brands), an account with no alerts and one with no feature telemetry at 1440×900: no script errors, no clipped text, no sideways scroll. v8.2 was 6px taller than v8.1; v8.3 is 16px taller again (80px over `e02abb5`), so with a company line the "Figures as of" foot line sits at the fold at 900px high.
- Sixty accounts opened in turn: none to five alerts, the bar always one line at 1440.
- Every question and every alert opens its tab by mouse; the questions follow the download button in keyboard order. The three tooltips show.
- Print: one landscape page on A4 and on Letter for four accounts, the facts line under each alert.
- 1180, 1024 and 768 wide: the bar wraps, the questions go to two columns. Looked at once, not tuned.
- Each switch off draws the earlier page (same size, same text); `OVS_SIX_RULED = true` draws v8.2 to the pixel. The Ash panel's text colours all clear 4.5:1 on Ash.
- Ten other tab views for two accounts: no errors.

## Checks run on v8.6

- Lifecycle at 1440×900 for Kentworth Group, Alderman Digital, Sample Account 01, a group, an account with no alerts and one with no feature telemetry: no script errors, no clipped text, every question and line of facts on one line. The card is 30px shorter than the grid's.
- The toggle by mouse and by keyboard (focus stays on it); the choice carries to the next account; each stop, both worth figures and the people question open their tabs; the year-on-year tooltip shows.
- The arrival sampled part-way (the line reaches each stop in turn) and under reduced motion (nothing moves).
- Print: one landscape page on A4 and on Letter for four accounts in Lifecycle, and for Kentworth in Grid.
- Narrower widths looked at once (stops wrap three across under 1180px), not tuned.
- Grid with `toggle: false` matches v8.5 to the pixel; with the toggle, only the card's header row differs. Ten other tab views for two accounts: no errors.

## Checks run on v8.9

- Headline at 1440×900 for Kentworth Group, Alderman Digital, Sample Account 01, two groups, the longest description, an account with no alerts and one with no feature telemetry: no script errors, no clipped text.
- The toggle by mouse and by keyboard (focus stays on it); the choice carries to the next account; all eight doors open their tabs (three questions, five facts); the year-on-year tooltip shows; a fact shows a focus ring.
- The arrival sampled part-way and under reduced motion (nothing moves).
- Print as real PDFs: one landscape page on A4 and on Letter for all 81 accounts in Headline (162 sheets); the tightest, the group Kentworth Biosciences on A4, has 22px to spare.
- With `headline: false`, Grid and Lifecycle match v8.8 to the pixel for three accounts. With it on, Grid and Lifecycle differ from v8.8 only in the card's header row (the control has a third choice).
- Widths of 1100px and 760px looked at once (the facts wrap three across, then the figures stack), not tuned. Ten other tab views for two accounts: no errors.
- Not checked: a screen reader, a real printer, Safari or Firefox.

## Checks run on v8.10

- The front-page Headline at 1440×900 for the same eight accounts as v8.9: no script errors, no clipped text, the running line on one line for every one (the group Kentworth Biosciences is the longest).
- The toggle by mouse and keyboard; all eight doors open their tabs; each of the five facts shows its hover tip and a focus ring; the year-on-year tooltip shows; the arrival part-way and under reduced motion.
- Print as real PDFs: one landscape page on A4 and on Letter for all 81 accounts (162 sheets); the tightest, Kentworth Biosciences on A4, has 13px to spare.
- With `OVS_HEADLINE_LEAD = false`, Headline matches v8.9 to the pixel for three accounts. Grid and Lifecycle match v8.9 to the pixel.
- Widths of 1100px and 760px looked at once, not tuned. Ten other tab views for two accounts: no errors.

## Checks run on v8.11

- Lifecycle at 1440×900 for three accounts, measured: the band's edges equal those of the company line and the five stops; both figures and their text share baselines (within 1px). 1100px and 740px rendered once.
- Print as real PDFs: one landscape page on A4 and on Letter for all 81 accounts in Lifecycle; the tightest, Kentworth Biosciences on A4, has 19px to spare.
- With `OVS_LC_BAND = 'bleed'`, Lifecycle matches v8.10 to the pixel; Grid and Headline are unchanged (two accounts each).

## Checks run on v8.12

- Questions at 1440×900 opened for all 81 accounts: no script errors and no line wraps; 46 accounts have ten lines, 35 have nine (no company line). Looked at: Kentworth Group, the group Kentworth Biosciences, Sample Account 01, and an account with no feature telemetry and no team recorded.
- The toggle by mouse and by keyboard (focus stays on it); the choice carries to the next account; all nine doors open their tabs, from the answer and from the right end of the line; the tab order runs down the list; the year-on-year tooltip shows; the alerts bar opens with it.
- The arrival sampled part-way and under reduced motion (nothing moves).
- Print as real PDFs: one landscape page on A4 and on Letter for all 81 accounts in Questions (162 sheets); the tightest, Kentworth Biosciences on A4, has 21px to spare.
- With `questions: false`, Grid, Lifecycle and Headline match v8.11 to the pixel (three accounts each). With it on, they differ from v8.11 only in the card's header row (the control has a fourth choice).
- Widths of 1100px and 760px looked at once, not tuned. Ten other tab views for two accounts: no errors.
- Not checked: a screen reader, a real printer, Safari or Firefox.

## How Ayushman works on this file

- He decides what goes on the page, item by item. Propose, show it on the real page, then build what he picks.
- As little text on the page as possible.
- Commit before a change, so it can be reverted. v7's pending edits are his or Ankur's: leave them.
