# Sentinel v9: a new Overview format (context for whoever picks this up)

File: `sentinel-mockup-dev-v9.html` (opens the same way as v8, workbook beside it). Started 24 Dec 2026 from the Sentinel thread as a byte-for-byte copy of v8.12 (`672e785`). v8 and its note (`V8-OVERVIEW-BRIEF-CONTEXT.md`) stay as they are; read that note for everything about the file that v9 has not changed yet.

## Where things stand

- `1316b2f` v9 as copied from v8.12.
- Step 2 is decided: Ayushman took the picks in the metric table below as they stand (24 Dec).
- `330d61e` v9.1: two lighter looks, Paper and Sky, behind `V9_LOOK`, with a picker in the top bar.
- v9.2 (see `git log --oneline`): **Step 3 is decided.** Ayushman chose Sky, and the look is on for the Overview tab only. The picker is off.
- Step 4: four layouts were sketched in the chat (Timeline, Bands, Mosaic, Split). Ayushman asked for Timeline to be built first.
- `81db641` v9.3: **Step 5, the Timeline layout, is on the real page** (`OV9`). It is the only layout so far and has no toggle.
- 25 Dec, his review of v9.3: "the page looks too short, the reference Account 360 overview had a full fledged analysis and a long page".
- v9.4 (see `git log --oneline`): **the Overview is now a long page** (`OV9.deep`). The v9.3 card is its first screen and its one-pager; seven sections of analysis follow it.
- Step 6 (other layouts behind a toggle) had just been started when he said this, and nothing of it was built. It waits until the long page's content is settled, because every layout would need the same depth.
- Next: his review of the long page, section by section.

## Why v9 exists

Discussion with George, 24 Dec 2026 (notes in the Google Doc "Discussion with George", which also holds the 15 Dec notes):

- The Overview is deferred to the last two weeks of the roughly five that remain, because it is a composite of pages that are not built yet.
- Meanwhile Ayushman explores a one-pager with AI: key metrics only, several layout options, no scorecard.
- The same notes cover a left sidebar, a lighter header, the Bookings chart, a list of about eight pages and a sample Excel. Those are not part of v9 unless Ayushman says so.

Ayushman's decisions for v9, same day:

1. A new file, v9. v8 is not touched.
2. **Charts are allowed on the Overview.** This reverses decision 6 in the v8 note.
3. **A lighter look.** George on 15 Dec: the brown scheme reads as old; he preferred a lighter, more modern, blue design shown in that session (not seen by this thread). On 24 Dec: the header bar is too large; keep colours light.
4. **Start clean.** v8's four layouts (Grid, Lifecycle, Headline, Questions) are not on the v9 page. Their code stays in the file, switched off behind one flag, because nothing is deleted from these files.
5. The page is metric-led, not question-led.
6. Quality first on the model: Claude Fable 5.2 for every step.
7. **v9 work stays on the Overview tab.** When the first looks changed the other tabs too, Ayushman asked "Why are you working on tabs other than Overview?" and then "Yes only Overview tab". Do not restyle, retune or otherwise change another tab in v9 unless he asks.
8. **The Overview is a long page with a full analysis, as Account 360's is** (25 Dec, after seeing v9.3). The short card stays as the first screen and as the download. This widens George's "key metrics only" for the page as a whole; the first screen still meets it.

Carried over from v8 unless Ayushman says otherwise: no health score, no AI-written text, the five rule-based alerts, one price measure (net bookings), a company line only where it has a named source, the arrival animation, the one-page download.

## The reference: Account 360 (information only)

`account360-handover-sanitized/` in this folder documents a live internal app, Account 360, with a made-up account. Ayushman: use it "as reference for the information only", not for design or visualization. It is kept out of git (`.git/info/exclude`); its screenshots show an internal app and are not to be published.

- Read its `HANDOVER.md` before reusing anything. Section 6 lists faults in that app: the AI briefing is out of date and contradicts the data, arrays are counted twice, and two price measures are mixed.
- Its figures are invented. Do not quote them as real.
- Its 78% discount goal is that app's rule. No goal line is drawn in v9 unless Ayushman gives the number.

## The plan (agreed 24 Dec)

1. Set up v9: copy, commit, handover folder out of git. **Done.**
2. Agree the metric set. **Done: the picks below.**
3. Choose the look: two or three lighter looks as colour sets over the file's token sheet, with a slimmer top bar, shown on real pages. Ayushman picks one. **Done: Sky, on the Overview tab only (v9.2).**
4. Sketch four layouts in the chat with the agreed metrics, each with a different skeleton and its chart forms. **Done: Timeline, Bands, Mosaic, Split. He asked for Timeline first; Bands and Mosaic were the other two suggested.**
5. Build the first layout on the real page in the chosen look. Ayushman reviews it before the rest. **Built: Timeline (v9.3). His review asked for a long page; built as v9.4. Waiting for his review of that.**
6. Build the other layouts behind a toggle; then the arrival animation and the one-page download for each.
7. Check and hand off: renders for full, sparse and group accounts, a one-page print check, a sweep of the other tabs under the new look, this note brought up to date. Each step is committed separately.

## Step 2: the metric set (decided 24 Dec)

Ayushman: "go with your picks". So every row marked Keep is on the page, row 5 is left out, and the two rows marked Optional (11 and 14) stay off the first builds and can be added later. Values are Kentworth Group's (`A-0005`), as of 14 Nov 2026. "Accounts" is how many of the 81 in the workbook have the data.

| # | Metric | What it is | Kentworth Group | Accounts | Pick |
|---|---|---|---|---|---|
| 1 | Lifetime bookings | Net bookings, all time, with the first booking date | $42M since Jan 2019 | 81 | Keep |
| 2 | Bookings, last 36 months | Net bookings by quarter, split by how they buy, with the change on the 36 months before. Chart. | $11M, down 39% | 80 | Keep |
| 3 | Mix | Share of those bookings: subscription, hardware, support renewals | 69%, 20%, 12% | 81 | Keep, inside chart 2 |
| 4 | Average discount | 1 less net over list on booked lines, last 36 months | 39.5% | 80 | Keep |
| 5 | Discount by type | The same, split hardware, subscription, support | 38.4%, 39.7%, 40.0% | 46, 73, 37 | Leave |
| 6 | Lifetime value | Modelled, with the change on a year ago | $78M, down 1% | 81 | Keep |
| 7 | Open pipeline | Open deals: value, count, by close quarter, the largest deal. Chart. | $11.2M in 8 deals, largest $3.3M | 43 | Keep |
| 8 | Renewals due | Due in 12 months: value, contracts, unquoted | $1.8M, 24 contracts, 21 unquoted | 68 | Keep |
| 9 | Arrays and capacity | Active arrays, raw capacity, sites, by product family. Chart. | 131 arrays, 67 PB raw, 11 sites | 81 | Keep |
| 10 | Contract status | Arrays out of support, support ending within 6 months, past end of life | 17, 20, 31 | 45, 56, 44 have any | Keep |
| 11 | Utilisation and data reduction | Capacity used, data reduction ratio | 41%, 3.7 to 1 | 79, 81 | Optional |
| 12 | Feature adoption | Share of features in use, against the industry | 48% against 62% | 56 | Keep |
| 13 | Support | Open cases, escalations, the change on a year ago | 38 open, 3 escalations, up 10 | 81 (53 have open cases) | Keep |
| 14 | People | Buying roles covered, meetings in 90 days | 4 of 4, 2 meetings | 80 | Optional |
| 15 | Team | Account manager, customer success, systems engineer | 3 names | 57 have a name | Keep |
| 16 | Alerts | The five rule-based alerts of v8 | 5 | 73 have one or more | Keep |
| 17 | Company line | One line on who they are, only with a named source | shown | 46 | Keep |

Since v9.4 the long page also shows row 5 (discount by how they buy, as three facts in the Discount section) and row 11 (capacity in use and data reduction, by family, in the Installed base section). The first screen is still the Keep rows only.

Not proposed, from Account 360: Top line delta (it needs a normalized list price, which the workbook does not have), Margin % (no definition), deal and opportunity counts (only 11 accounts' bookings carry an opportunity id), the AI briefing. Competitive losses could be drawn from the `win_loss` sheet; George questioned win-loss at single-account level on 15 Dec, so it is left out unless asked for.

## Step 3: the looks (v9.1 and v9.2, 24 Dec)

**Decided: Sky, on the Overview tab only.** v9.1 applied a look to every themed tab; Ayushman did not want that, so since v9.2 `render()` calls `v9LookApply()`, which sets `data-look` only while an account's Overview tab is open and removes it everywhere else. Moving from the Overview to another tab, the top bar goes from white and 48px back to stone and 64px (as it already goes to black on Company).

A look is a second set of values over the themed page's token sheet, keyed by `data-look` on `<html>`. It takes nothing away: without the attribute the page is v8's.

- **Paper:** the same brand without the brown. White bar, neutral greys, cooler inks, Pure Orange still the one accent, Familjen Grotesk kept.
- **Sky:** George's own palette, which the Deals pages (`.pl4`, `.pr4`, `.wl4`) and his earlier layout already use (ink `#121317`, slate, the blue `#006BA2`, Archivo), brought to the frame. A white sheet on a pale blue-grey ground, blue as the accent, crisper corners. With Sky the frame and the Deals pages agree for the first time.
- **Both:** the top bar is 48px (64 in stone), the gutter 16px (24), the account header tighter, so the page's content starts at 184px, not 230px. Geist Mono replaces Space Mono for the small labels. The sheet's hairline runs round the white bar. The company's mark in the closing band stays orange.
- **The picker:** Stone | Paper | Sky, floating over the empty middle of the top bar (it is not part of the bar). It was for choosing and is off now; `pick: true` brings it back, on the Overview tab.

`const V9_LOOK = { v: 'sky', pick: false, scope: 'overview' }` sits beside the `OVS_` switches; styles are in `<style id="sentinel-v9-looks">`, after the v8 Overview's block.

- `v: 'stone'` gives v8.12's Overview to the pixel (checked on two layouts, two accounts).
- `v: 'paper'` is the other look.
- `scope: 'all'` puts the look on every themed tab, as v9.1 did. Do not use it unless Ayushman asks.

Checked on v9.2: Bookings (also scrolled), CLV, Renewals, Pipeline, Fleet (also scrolled), Cases and Company, for two accounts, each opened after the Overview: the same picture as v8.12 apart from the few pixels of the page's own moving marks, which v8 shows against itself. Clicking Overview, Financials, Overview, Company, Overview switches the look on and off each time with no script errors. The v8 one-pager prints on one page in Sky for three accounts (A4 and Letter).

What a look does not reach when its scope is `'all'`:

- **The Company tab.** It is still George's earlier layout (no theme, black top bar), as in v8. The picker hides there.
- **The palette inside the Deals pages**, which is scoped to those pages (already cool and blue).
- **Chart colours set in script** (`PAL`, read once at load, and `BK4_H`): the Bookings, Install base and Service charts keep their colours in every look. The new Overview's charts will be drawn in the look's palette.

Checked on v9.1: the Overview, Bookings (also scrolled, with the docked strip), CLV, Renewals, Pipeline, Fleet and Cases for Kentworth Group in each look, with no script errors and no text overflowing its box; the picker by mouse and keyboard, carried across accounts and tabs. Not checked: a screen reader, Safari or Firefox.

## Step 5: the Timeline layout (v9.3, 24 Dec)

What the account has bought and what is coming, on one line of time joined at today, with what it runs as a band underneath. It keeps v8's frame: the alerts bar, the card's header with the tags and the download button, the company line with its source, the team row and the foot.

- **So far (left of today):** lifetime bookings (the one large figure), the last 36 months with the change on the 36 before, the average discount, lifetime value. Under them, bookings by quarter for the last 13 quarter slots, stacked by how they buy. The legend carries the mix as shares.
- **Ahead (right of today):** open pipeline and renewals due in 12 months as figures, then two small charts on one row of quarters: open pipeline by close quarter and renewals by quarter. Each has its own scale and a value on every bar, because the two differ several times over. The first slot is Overdue (a deal past its close date, a lapsed renewal), in red; the last is Later.
- **What they run:** arrays with raw capacity and sites, arrays by family (top four and Other), support contracts as one thin bar (in contract, ending within 6 months, out of support, none on record) with the count past end of life beside it, feature adoption against the industry, open cases with escalations and the change on a year ago.
- **Every figure and every chart title is a button** that opens the tab holding its working (Financials: Bookings, CLV, Renewals; Deals: Pipeline, Pricing; Install base: Fleet, Lifecycle; Service: Cases). Bars show a tooltip on hover.

Where it lives:

- `const OV9 = { on: true, lay: 'timeline' }`, beside `V9_LOOK`. **`on: false` brings back v8's four layouts and their toggle** (checked: the same picture as v9.2 for three layouts, two accounts). `lay` is for the layouts to come.
- `ov9Timeline(c)` builds the body; `briefP1` calls it and puts the result in the card in place of the question-led layouts, which are then not built. If it throws, the error is logged (`ov9:timeline`) and v8's layout is drawn.
- Styles: `<style id="sentinel-v9-overview">`, classes `ov9-*`. The page root gets the class `ov9p`, the card `ov9c`.
- The charts are HTML (flex columns with heights in per cent), not SVG, so print can set their heights with two variables (`--ov9-h`, `--ov9-h2`).

Rules it follows:

- The 36 months are the Bookings tab's window (back from the as-of date), so the figure agrees with the tab it opens.
- A change of more than 300% is written as a multiple ("29× the prior 36 months"). With nothing in the prior 36 months it says so.
- Discount is 1 less net over list on the rows that have a list price. No goal line.
- Pipeline slots add up to the open pipeline figure. Renewal slots are the 12 months due plus the lapsed ones, so they add up to more than the "due in 12 months" figure when something has lapsed.
- Chart colours: Subscription `#006BA2`, Hardware `#F47230`, Support renewals `#00B894`, checked with the dataviz skill's validator on white (it passes; the orange and the aqua are under 3 to 1 against white, which is why the legend names them and the tooltip gives the values). Portworx and anything else fold into a grey "Other". Open money ahead is slate. Red and amber are kept for overdue, out of support and ending soon, and always come with a word.
- Text is never in a series colour.

Checked on v9.3 (Chromium, 1440 by 900):

- All 81 accounts open with no script errors, no text overflowing, no wrapped detail lines, no colliding bar labels.
- All 14 buttons open the right tab; the tooltips show and go away, also on changing tab; the tab order runs left to right, top to bottom, with a focus ring at each stop.
- The arrival is a simple fade for now, once per account; nothing moves with reduced motion.
- **The one-pager prints on one page for all 81 accounts on A4 and Letter** (162 real PDFs; tightest is the group `P-002` on A4, 19px to spare). The Timeline sheet is drawn at a zoom of .78 where v8's is .86.
- The other tabs are the same picture as v8.12 apart from the page's own moving marks.
- 1100px and 760px were looked at once: the two halves stack; not tuned.
- Not checked: a screen reader, a real printer, Safari or Firefox.

Known gaps:

- Kentworth Group's card ends at 900px at this window size, so the team row is just below the first screen.
- The lifetime value figure for the largest group reads "$1,152M" (the app's own money format has no billions).
- An account with no bookings in 36 months leaves the chart area nearly empty.
- Utilisation, data reduction and People (rows 11 and 14) are not on the page, as decided.

## The long page (v9.4, 25 Dec)

Under the summary card and the team row comes a second card, "In detail", with a row of jump links and seven sections in the summary's own order. Each section has a title that opens its tab, one figure, a few facts, and charts or tables to the right.

| Group | Section | What it shows |
|---|---|---|
| So far | Bookings | By fiscal year (up to 12 years, stacked by how they buy); the same years as shares; by product line for 36 months with net, share and discount; the five largest bookings |
| So far | Discount | By quarter as a line, with the account's own 36-month average dashed (not a goal); each booking's discount against its list price on a log scale; facts: the 36 months before, and by how they buy |
| Ahead | Pipeline | Open value by stage; the six largest open deals with stage, close date (overdue marked), value and competitor; facts: largest deal, share in advanced stages, Commit, past close date |
| Ahead | Renewals | Contracts due in 12 months by quote status; the next six to renew; facts: no quote started, of those within 90 days, lapsed |
| What they run | Installed base | One row a family: arrays, raw capacity, capacity in use, data reduction, load, out of support, ending in 6 months, past end of life; support ending by quarter; the five largest sites by capacity |
| What they run | Adoption | Features in use by feature group with the industry marked; four coverage measures across the fleet (arrays reporting, Evergreen, software in support, SafeMode) |
| What they run | Support | Cases opened by quarter for eight quarters (Sev 1 and 2 against Sev 3 and 4); open cases by severity; open escalations |

A blue rule with the Today mark parts Discount from Pipeline, as the summary's spine does.

Where it lives:

- `OV9.deep` (true) draws the sections; **`deep: false` gives v9.3's short page** (checked: the same picture, three accounts). `OV9.sections` lists the sections drawn, so one can be dropped by removing its name.
- `ov9Deep(c)` builds them; `ov9Kit(c)` holds what it shares with `ov9Timeline` (fiscal quarters, formats, the door and figure buttons, the tooltip, the column chart). Each section is built on its own, so one failing (`ov9:deep:<name>` in the error log) does not take the others down.
- Styles are in the same `<style id="sentinel-v9-overview">` block, from the comment "v9.4 · the long page". The page root gets the class `ov9d`.
- **Print leaves the sections out**, so the one-pager is as v9.3 (checked: one page on A4 and Letter, eight accounts).

What it takes from Account 360, and what it does not:

- Taken, as information: bookings over the years, the product against subscription mix, discount over time, the pipeline's largest open deals, the fleet by family with utilisation, data reduction, load and the three contract counts.
- Not taken: its AI-written briefing (no AI text on this page, as before), its 78% goal line, its two price measures (net bookings only), its drawers and filters, its look.
- Not in Account 360 but on this page: renewals, adoption and support.

Rules it follows, beyond those of the summary:

- "Support ending" places an array by the months of support it has left, the measure the family table and the summary use. The workbook's contract end dates do not always agree with that figure (six of Kentworth's arrays), because the made-up data was built around an earlier "today".
- Sites are ranked by raw capacity. Deal names drop a leading account name. Largest bookings are named by model.
- Cases use two tones of one slate (ordered severity), not series colours.

Checked on v9.4 (Chromium, 1440 by 900):

- All 81 accounts open with all seven sections, no script errors, no numbers or headers cut off, nothing drawn outside the card, no "NaN" or "undefined" in the text. Row names shorten with an ellipsis in 34 accounts (site and contract names); the full name is in the hover title.
- The seven section titles open the right tabs; the seven jump links land their section just under the docked strip; the tab key reaches every one with a focus ring; the new charts' tooltips show.
- The other tabs are the same picture as v8.12 apart from the page's own moving marks.
- 1100px and 760px were looked at once: the sections stack; not tuned.
- Not checked: a screen reader, Safari or Firefox.

Known gaps:

- The page is about 3,600px tall for Kentworth Group (1,900 to 2,700px of it sections, depending on the account).
- A sparse account shows thin charts (two bookings make two columns and two dots).
- The sections have no arrival animation.
- For the sample accounts (`R-`), the renewals table shows array hostnames, as the Renewals tab does. Do not paste those into a chat or a note.

## What the data check found (24 Dec)

Computed in the running page with the app's own `forAccount` (it rolls groups up), for all 81 accounts: 48 made-up accounts (`A-`), 10 sample accounts (`R-`), 23 groups (`P-`).

- **The figures agree with the page.** Lifetime bookings, open deals and array counts computed this way match what the v8 Overview shows, for every account. The 36-month bookings and their change match the Bookings tab for Kentworth Group ($11.1M, 39 bookings, down 39%).
- **Window.** The Bookings tab's default is 36 months back from the as-of date; Account 360 uses 12 fiscal quarters. v9 should use the tab's window so the Overview and the tab it opens agree.
- **Discount.** Every booking row has `list_price`, so the discount (1 less net over list, weighted by list) is there for 80 accounts. By type it is patchy.
- **How they buy.** `motion` is in the data for 11 accounts (the sample accounts and their group). For the other 70 the app fills it at load from licence and business type and marks it modelled (v8 already does this for the Bookings tab).
- **Capacity** is `raw_tb` (raw terabytes), not the effective TiB of Account 360.
- **Contract status** comes from three columns of `systems`: `out_of_support`, `support_months_left` (6 or less), `eol_exposed`.
- **Arrays are not counted twice** at account level: one row per hostname in every account. One group (`P-RT10`, the sample accounts together) has 970 rows and 781 hostnames; not looked into.
- A swing can make the change on the 36 months before meaningless (one sample account shows several thousand per cent). The page needs a rule for that.

## Things to know

- The themed pages take their colours from one token sheet (`:root[data-theme="everpure"]`, generated from `source/theme_tokens.py`, which this thread does not have). A look is a second set of values over those tokens. Since v9.2 it is applied on the Overview tab only.
- The file has two looks today and neither is light: the themed one (stone, walnut, orange; top bar 88px) and George's earlier one behind "See this page in its previous layout" (black bar, red and blue).
- The workbook is not fully scrubbed (`company.what_they_do` names real customers). It stays out of git. Do not paste real customer names or hostnames into a chat or a note.
- `sentinel-mockup-dev-v7.html` still has uncommitted edits that are Ayushman's or Ankur's. They are not touched.

## How Ayushman works on this file

As in the v8 note: edit in place and commit each change locally with the two trailers; hide new behaviour behind a flag, never delete, and say which flag restores; no explanatory text beside controls; as little text on the page as possible; he decides what goes on the page item by item (propose, show it on the real page, then build what he picks); this is a mockup, so renders and a syntax check, not data audits.
