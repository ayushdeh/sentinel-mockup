# Sentinel v10.18 · Bookings tab, Drill-down layout: context for whoever works on it next

Written 28 Dec 2026 for Ankur and the Claude he works with (v10.10 built it; v10.12, v10.13 and v10.15 changed question 2's chart, v10.14 question 5's lower chart, v10.16 polished questions 1, 3 and 4). It covers one thing: the new **Drill-down** layout on
Financials › Bookings in `sentinel-mockup-dev-v10.html`. The Overview has its own note (`V10-OVERVIEW-CONTEXT.md`).

This is mockup work. It is meant to be lifted into Ankur's page design: every block is a function, one call drives
them all, and the colours and shapes are variables.

## 1. What George asked for, and what is here

From the 24 Dec notes, "Bookings Page Structure and Chart Design":

| George's point | What is built |
|---|---|
| A row of 3 supporting charts under the primary chart, driven by clicking a bar | Three ranked-bar charts: by product, by business type, by source. Each opens with its largest item as a figure (v10.18) |
| Always visible; clicking a bar acts as a filter | They are always drawn. A pressed bar cuts them to that period |
| Default state shows the lifetime view | With nothing pressed they show all time |
| Sub-questions, each answered by a different chart type, none repeating the primary chart | Five questions, five chart types (section 4) |
| Focus on what drove bookings: volume, pricing, deal size | The questions are about how many deals, how big, what price, when, and how few |
| Do not restate the dimension splits already in the primary chart | No question splits by product, type or source. Those are the supporting row |
| Table at the bottom of the page retained | The tab's own table, cut to the pressed period |

Not built here, because they belong to the primary chart Ankur is designing: the cumulative or growth-rate line, the
time grain toggle (year, quarter, month, week) and the dimension breakout. A plain column chart stands in for it.

One open point: George's note says "segment" where this build has "source". Segment is an attribute of the account
(Enterprise, Commercial and so on), so on one account it is a single bar. It only splits a group page. It is available
as a setting (section 5).

## 2. Where it is and how to see it

- File: `sentinel-mockup-dev-v10.html`, with the workbook beside it as `c360-registers.xlsx`.
- Open an account, then Financials › Bookings. The layout switch under the KPI band now has three choices:
  **Drill-down** (new, shown first), **Question-led** and **Current**. The other two draw exactly what they drew in v10.9.
- Use the made-up account Kentworth Group (`A-0005`) for pictures. `hmOpenView('A-0005', 'revenue', 'Bookings')` opens it.
- The script is one block in the app script, starting at the comment `Sentinel v10.10 (28 Dec 2026) · BKD`, just before
  the Renewals page. The styles are one block, `<style id="sentinel-v10-bookings">`. Prefix for everything new: `bkd`.

## 3. The page, top to bottom

The top of the tab is unchanged: window pills (12, 36, 60 months), KPI band, layout switch. The pills still set the
KPI band's span and nothing else in this layout. The KPI band is not filtered by a pressed bar.

Under that, inside one element (`div.pl2.bk4.bkq.bkd`):

1. **Primary chart, a stand-in** (`bkdPrimary`, `section.bkd-pc`). Net bookings a fiscal year, or a quarter with the
   toggle. Each bar is a button. Pressing one sets the period, pressing it again clears it.
2. **The label** (`bkdBar`). The tab's own "Showing" bar (`fin3Showing`): "All time · account", or a chip with the
   period, the count of deals, the money, and Reset. The docked strip at the top of the window says the same when the
   page is scrolled (`fin3Lens`), with its own ✕.
3. **Three supporting charts** (`bkdTrio`, `div.bkd-trio` of `section.bkd-tc`). Ranked bars, each the share of net
   bookings. With a period pressed, a thin dark mark on each row shows that row's share over all time, and a category
   the account usually buys but did not in the period is listed as "none". Up to `BKD.top` rows, the rest folded.
   Since v10.18 each card opens with its largest item as a figure (`div.bkd-ld`: the share at 32px, the name, the
   money, a 10px bar) and the rest follow under a rule as lighter rows with 5px bars (`div.bkd-rows.lite`). All the
   bars in a card are on one scale, the largest's. `BKD.trio = 'bars'` draws every item as a row of the same weight, as
   before. Two other styles were drawn and not chosen (the bar as the row; one panel with a split bar); they are not
   in the file.
4. **Five questions** (`bkdRail`, `bkdCard`). The tab's own rail and card: an answer sentence, a chart, an aggregated
   table, a how-to-read line, Export CSV. One card is open at a time.
5. **Every booking** (`bkdLedger`). The tab's own table and its four tiles (`bk4Ledger`), on the period's deals.

## 4. The five questions

| # | Question | Chart | Table beside it |
|---|---|---|---|
| 1 | What drove the change? | Bridge (`bkdBridgeFine`): prior total, how many deals, how big at list, discount, this total. The totals are slim solid bars; each step is a tinted block with a firm edge where it lands; under each step is what moved ("16 → 25 deals") | The three drivers, before and after, with each one's effect |
| 2 | How big are their bookings? | Deals against money, Sankey style (`bkdFlow`): two stacks, the deals on the left and the money on the right, each split by size band with the largest at the top, and a band joining each size's two blocks. Lighter is smaller. A band that widens brings more than its count | The same bands, largest first: deals, share of deals, value, share of money. Each row carries its band's shade; hovering a row lights its band |
| 3 | What price do they get? | Scatter (`bkdScatterFine`): one dot a purchase, list price across, discount up. A line at the discount on the money, named on the chart in a pill | By size at list: deals, list, net, off list |
| 4 | When do they buy? | Grid (`bkdGridFine`): a column a fiscal year, a square a quarter, darker is more booked. Quarters before the first booking are dashed outlines. The scale under it runs from the smallest quarter booked to the largest | By quarter of the year (a pressed quarter: that quarter in each year) |
| 5 | How much rests on a few deals? | The tab's concentration chart (`bkqConc`), kept from v7.9: a strip of the deals, then columns. In this layout the columns are the ten largest deals and, set apart, one hatched column for the average of the rest (`bkdConcTail`, v10.14) | The ten largest deals |

The rule the five follow, as Ayushman reads it: no two questions share a chart type. In v10.10 questions 2 and 3
were both charts of dots (one dot a deal, and a scatter). v10.12 made question 2 a ring. On 28 Dec Ayushman asked for
something better than the ring, saw three options drawn on Kentworth (deals against money, deal size year by year, a
smoothed shape of deal sizes) and chose deals against money, built in v10.13 as lines. On 29 Dec he asked whether it
would be better as a Sankey, saw it drawn that way and said go ahead: v10.15. It is Sankey in look only. Nothing flows
from one size band to another; each band changes weight between its share of the deals and its share of the money. Its
two ends are stacked bars, which is closer to the primary chart's type than the lines were; Ayushman was told so. The
five are now a bridge, a Sankey-style chart, a scatter, a grid and the concentration chart.

Question 5 was changed to a treemap in v10.11 on a misreading of which chart repeated. v10.12 put it back as it was.
The treemap is still in the file behind a switch (section 5). On 29 Dec Ayushman asked for the lower chart without a
row of bars for the smaller deals, saw three options (one average column, rank groups, one shape) and chose the
average column. Later that day he said the ten largest deals' share was not clear on the chart or the table, so
v10.17 says it in three places: a bracket over their ten blocks in the strip ("Ten largest 21% $8.7M"), the same
figure under their columns, and a "Ten largest deals" sum row in the table above the smaller deals' row (`bkdConcTen`).
The strip is otherwise unchanged. With 14 deals or fewer every deal is still a column. The
Question-led layout's copy of the chart is untouched.

How each reads the pressed period:

- **1** compares the period with the same span a year earlier. A fiscal year against the one before, a quarter against
  the same quarter a year back, a year in progress against the same months of the year before. With nothing pressed it
  compares the last full fiscal year that has deals with the one before it.
- **2** draws the period's stacks and bands in the period's colour, with a thin stack outside each side for the same
  split over all time.
- **3** always draws every purchase, so the period is seen against the rest: its dots larger, in the period colour and
  ringed in white, the others small and pale. The period's line and the all-time line (dashed) each carry a pill with
  their name and figure, at opposite ends so close values do not sit on each other.
- **4** always draws every year. The pressed year's squares take the period's colour on a soft backdrop; a pressed
  quarter's square does the same, with a ring.
- **5** ranks only the period's deals.

## 5. The one call, and the settings

Any chart can set the period. The three charts, the open question, the table, the label and the docked strip follow.

```js
bkdSelect({ fy: 2021 })                 // a fiscal year (21 works too)
bkdSelect({ fy: 2021, q: 3 })           // a fiscal quarter
bkdSelect({ from: '2020-02-01', to: '2020-04-30', label: 'Feb to Apr 2020' })   // any span, both days included
bkdSelect(null)                         // all time
bkdSelection()                          // { from, to, label, kind } or null; kind is 'fy', 'q' or 'x'
```

Every change is also announced: `document.addEventListener('bkd:select', e => …)`, with `e.detail` the same object or
`null`. A primary chart should listen to it, so its bar clears when the user presses Reset or the chip.

A month or a week works through `from` and `to`. Give it a `label`, or it is named by its two dates.

To put the blocks in another page design, without the tab's top:

```js
bkdMount(hostElement, 'A-0005', { primary: false })   // host must be inside #panel: the styles are scoped there
```

Settings, on the `BKD` object:

| Setting | Default | What it does |
|---|---|---|
| `BKD.on` | `true` | `false`: the tab opens on Question-led as in v10.9. The Drill-down button stays on the switch |
| `BKD.primary` | `true` | `false`: the stand-in chart is not drawn |
| `BKD.dims` | `['product', 'type', 'source']` | The three supporting charts. Others in `BKD_DIMS`: `motion`, `family`, `segment`, `account` |
| `BKD.top` | `5` | Rows a supporting chart shows before the rest fold into one |
| `BKD.trio` | `'lead'` | The supporting charts' style. `'bars'`: every item a row of the same weight, as in v10.10 to v10.17 |
| `BKD.grain` | `'y'` | The stand-in's bars: `'y'` fiscal years, `'q'` quarters |
| `BKD.size` | `'flow'` | Question 2's chart. `'slope'` shows the same figures as lines (v10.13), `'ring'` the ring of v10.12, `'dots'` one dot a deal (v10.10) |
| `BKD.few` | `'cols'` | Question 5's chart. `'map'` shows the treemap of v10.11 instead: a tile a deal, sized by value |
| `BKD.tail` | `'avg'` | Question 5's lower chart. `'all'` draws it as the tab does: a column for each of the first forty deals |
| `BKD.fine` | `['drv', 'price', 'when']` | The questions drawn in the finer style of v10.16. Take an id out and that question is drawn as in v10.15; `[]` for all three |
| `BKD.motion` | `true` | `false`: no entrance when a card is drawn |
| `BKD.q` | `0` | Which question is open |

Variables, on `.bkd` in the style block:

| Variable | Default | Used for |
|---|---|---|
| `--bkd-all` | `#5F7184` | Bars, question 2's bands, dots and the grid when nothing is pressed |
| `--bkd-sel` | `#FF7023` | The pressed period wherever it shows: its bar, its rows, its bands, its dots, its outline, the bridge's right total |
| `--bkd-rest` | `#D9CFBF` | The other periods while one is pressed |
| `--bkd-mark` | `var(--ink)` | The all-time mark, the median line, the discount line |
| `--bkd-card-line`, `--bkd-card-r`, `--bkd-gap` | hairline, 14px, 12px | Card edge, corner, gap between the three charts |
| `--bkd-bar-r`, `--bkd-dot` | 4px, 10px | Bar corner, dot size |
| `--bkd-up`, `--bkd-dn` | `#1E7F5C`, `#C2452F` | The bridge's steps that add and take away, and the pill on its right total |

Colour carries one meaning here: orange is the pressed period. Green and red appear only on the bridge's steps and the
table's effect column, each with its sign.

Motion: when a card is drawn, the bridge's bars rise in turn and the grid's squares fade in, in under half a second.
It is off for a reader who asks for reduced motion, and `BKD.motion = false` turns it off for everyone. One exception: question 5's chart is the tab's own and keeps the tab's
emphasis colours, orange for the three largest whatever is pressed. The table names its three largest in the same orange.

## 6. How the figures are made

- **Money** is the register's net bookings, summed by booking line, after reversed-and-rebooked pairs are taken out
  (`bk4Model`, the same model the rest of the tab reads). The primary chart, the label and the supporting charts use it.
- **A deal** is an opportunity, valued at the net of its lines (`M.deals`). On a made-up account the register has no
  opportunity ids, so each line is one deal. Counts, sizes, the bridge, question 2's bands, the scatter and the table use deals. On a real
  account the deals' total can differ a little from the lines' total, as the tab already says in its footnote.
- **Product** is the model line (`bk4Md`), **business type** comes from the account's history (`bkTypedBookings`),
  **source** is the deal source (`bk4SrcOf`). A deal takes these from its largest line.
- **List price and discount** are read from purchases that carry both. Renewals are left out, as on the tab's
  "discount on the money" tile. The card says how many deals that covers.
- **The bridge.** Net = deals × average size, and where list prices exist, average size = average list × (1 − discount).
  The change between two periods is split by the log-mean rule, so the steps add up exactly to the change whatever
  their order: with `lam = (V1 − V0) / ln(V1 / V0)`, how many = `lam·ln(N1/N0)`, discount = `lam·ln(p1/p0)` with
  `p` = net over list on priced purchases, and how big = `lam·ln(S1/S0)` minus the discount step, with `S` = net per
  deal. Where no list price exists there are two steps, how many and how big.
- **Fiscal calendar:** the year starts 1 Feb. FY21 Q1 is Feb to Apr 2020. "Today" is the workbook's date, 14 Nov 2026.
- **Question 2's headline** names the bigger deals as a minority. Size bands are fixed (under $100K, to $250K, to
  $500K, to $1M, to $5M, over). Among the cuts that leave the bigger deals at most a third of the deals, it takes the
  one where their share of the money most exceeds their share of the deals; with no such cut, the widest gap of any.
  With every deal in one band it says so instead.
- **The quarter in progress** counts in "deals in N of M quarters" only once it has a deal.

## 7. The sentences

No AI-written text. Each answer line is assembled by fixed rules from the same figures the chart draws, and names the
period it is about. Examples from Kentworth:

- "FY21 came in $2.6M over FY20, at $8.4M. More deals added $3.2M, smaller deals at list took away $1.3M and a smaller
  discount added $709K."
- "FY21: 28% of the deals are over $500K, and they bring 54% of the money. The 25 deals run from $90K to $1M; half are
  under $272K, against $247K over all time."
- "FY21 Q4 booked $2.6M, the largest of the 8 fourth quarters on record."

Thin cases have their own wording: nothing to compare with, no list prices, one to three deals, an empty period.

## 8. What is reused from the tab, so it restyles with the tab

`fin3Showing` and `fin3Lens` (label and docked strip), `bkqShell` (question card), `bkqTable` and `bkqCsv` (table and
export), the `bkq-bridge v2` classes (the bridge before v10.16, still there behind `BKD.fine`), `bkqConc` (question 5; `bkdConcTail` calls it and swaps its lower chart),
`bk4Ledger` (table at the foot), `bkq-rail`
(sticky rail), `bkq-tg` (the stand-in's toggle), `iaTip` (tooltips). New chart classes: `bkd-pc`, `bkd-cols`,
`bkd-col`, `bkd-trio`, `bkd-tc`, `bkd-ld` (a supporting chart's leading figure), `bkd-r`, `bkd-rt`, `bkd-br` (bridge), `bkd-sl bkd-fl`, `bkd-sc fine`, `bkd-grid fine`, `bkd-gy`, `bkd-gc` (and `bkd-ring`,
`bkd-dots`, `bkd-tm` behind their switches). In `bkd-sl` the stacks and bands (or the lines) are an SVG stretched to the
card and the labels are HTML placed in pixels, so the words keep their size at any width.

The theme sets `box-shadow: none !important` on every element, so rings are drawn with `outline`.

## 9. Checked, and not checked

Checked on the final build:

- The app script parses.
- All 81 accounts, at 1440 and 1100 wide: the layout opens, then all time, up to three fiscal years and one quarter are
  pressed, and all five questions are opened each time. No page or app errors, no broken text, nothing spills its card.
- Kentworth looked at in both states and every question. The largest group (1,794 deals) and a three-deal account
  looked at.
- Quarter bars, a pressed quarter, the year in progress, a custom span through the call, an empty period.
- Clearing by the chip, by Reset, by pressing the bar again, and from the docked strip. Enter on a bar from the
  keyboard, with focus staying on it.
- The three-way switch on two accounts. A period stays with its account when leaving and returning to the tab, and is
  dropped on another account. `BKD.on = false`, `BKD.primary = false` and `bkdMount`.
- The five CSV exports download with the right rows (v10.10). The ring's export was downloaded again in v10.12.
- v10.13, deals against money: every account again at both widths, same presses, no errors, no broken text, no label
  outside its card or on top of another. Looked at on Kentworth in both states, on the largest group and on a
  three-deal account (one flat line, and the headline says all three deals are in one band). Hovering a table row
  thickens its line. The CSV downloads with the five columns. The switch shows the ring and the dots again.
- v10.16, questions 1, 3 and 4 polished: every account again at both widths, same presses, no errors, no broken text.
  The bridge's labels stay inside the card and off each other; its lines under the steps wrap at the narrower width.
  The scatter's two pills stay inside the plot and apart. Looked at on Kentworth in both states, with a quarter
  pressed, and on the largest group. The entrance plays by default, not with `BKD.motion = false`, and not under reduced
  motion. `BKD.fine = []` draws all three as in v10.15. The three CSV exports still download.
- v10.18, the supporting charts' leading figure: every account again at both widths; each card has its figure, the
  name and money beside it stay inside the card, and the three cards are the same height. Looked at on Kentworth with
  nothing pressed, a year pressed, a quarter pressed and an empty period, and on a three-deal account. The tooltip on
  the leading figure reads as a row's does. `BKD.trio = 'bars'` draws the rows as before.
- v10.17, the ten largest's share on question 5: every account again at both widths; where there are more than ten
  deals the bracket, its label and the two sum rows are there, the label inside the card and clear of the heading. The
  bracket ends on the tenth block's edge on Kentworth in both states and on the largest group.
- v10.15, question 2 Sankey style: every account again at both widths, same presses, no errors, no broken text, no
  label outside its card or on top of another, two end blocks for every band. Looked at on Kentworth in both states, on
  the largest group and on a three-deal account (one band, full height). Hovering a table row lights its band. The CSV
  downloads largest size first, as the table shows it. The switch shows the lines, the ring and the dots again.
- v10.14, question 5's lower chart: every account again at both widths, same presses, no errors, no broken text; where
  it is drawn it has its eleven columns and its label inside the card. Looked at on Kentworth in both states. Hovering
  the average column lights the smaller deals' block in the strip. `BKD.tail = 'all'` brings the forty columns back. A
  14-deal account keeps a column per deal. The Question-led layout's question 5 still draws the tab's own chart.
- Question-led, Current and five other tabs compared with v10.9 on four accounts: same markup, apart from figures
  caught mid count-up.

Not checked: Safari, Firefox, phones (under 900px the three charts stack; not looked at), print, a screen reader,
themes other than the Everpure frame. Figures were not reconciled with the workbook account by account.

## 10. Rules of this project that still apply

- The workbook is not fully scrubbed. Do not paste real customer names or hostnames into a chat or a note. Use the
  made-up accounts for pictures: Kentworth Group `A-0005`, group Kentworth Biosciences `P-002`.
- No AI-written text on the page, no score, no bands. One price measure: net bookings.
- New behaviour goes behind a switch and nothing is deleted. Here the switch is `BKD.on`.
- Each change is a local git commit, so it can be reverted. The layout is v10.10, the treemap v10.11, the ring v10.12, deals against money v10.13, question 5's lower chart v10.14, question 2 Sankey style v10.15, the polish of questions 1, 3 and 4 v10.16, the ten largest's share on question 5 v10.17, the supporting charts' leading figure v10.18.
