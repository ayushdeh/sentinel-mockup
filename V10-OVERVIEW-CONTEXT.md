# Sentinel v10: the executive Overview (context for whoever picks this up)

File: `sentinel-mockup-dev-v10.html` (opens the same way as v9, workbook beside it). Made on 25 Dec 2026 from the Sentinel thread as a copy of v9.4 (`4b67274`) plus one patch. v9 and its note (`V9-OVERVIEW-CONTEXT.md`) stay exactly as committed; read that note, and the v8 one, for everything about the file that v10 has not changed.

## Where things stand

- 25 Dec, Ayushman on v9.3: "the page looks too short". On v9.4, the long page: "No, this is too long now. I want to do a complete design and visual rehaul of the entire Overview tab. Don't carry anything from the existing version and start with creating the best possible Overview for C level execs for an Account 360 view."
- A six-step plan was agreed: brief, three concepts as pictures, final design, build the first screen in a new file, build the rest, check and hand off.
- The brief was written and he answered yes to its six decisions (links at the end of this note).
- The pictures went through four rounds:
  1. Three concepts in an editorial look. His reply: "very old and dated with square corners and traditional pages. I want it to be modern ... Use pastel colors for a light view".
  2. The same three redrawn in a modern pastel look. His reply: "too dense and busy with an overload of information not at all suited for C level executives".
  3. Concept D, the executive cut, on about half the content. His reply: "it's still too much info". A one-screen version, E, was drawn.
  4. He then chose D ("lets try D") and asked for two more options like it: D2 (numbers first) and D3 (side panel), which hold the same content in other arrangements.
- "Let's build all the three." **v10 is that build** (`7bb1b8b`). The three are on the real Overview behind a small D | D2 | D3 control. The brief's decisions 2 (nineteen content items) and 4 (two screens) are superseded by D's amount.
- 28 Dec, v10.1 (`acdcc0f`): the browser tab's title says v10. It still read v8, carried over from the copies. The v9 file's title still says v8.
- 28 Dec, his review of v10: "we'll keep all three as options. But the 'Who holds it' card needs to go from all the options. Can you think of something related to cases?"
- v10.2 (see `git log --oneline`): **a Cases card stands where "Who holds it" stood, in all three arrangements** (`OVE.cases`). "Who holds it" is switched off, not deleted.
- 28 Dec, on the Bought number and the Bookings by fiscal year card: "aren't bought and bookings by year duplicates?" They were. Each of the three numbers drew a small chart that told again what the card under it draws.
- v10.3 (see `git log --oneline`): **the three numbers are plain** (`OVE.plain`): a number, its unit and one line of text. Charts are only in the cards.
- 28 Dec, on the two overlaps left ("What would you recommend for the overlaps?", then "make the changes but switches are not required"). v10.4 (see `git log --oneline`), with no switch for either:
  - **The part-year column in Bookings by fiscal year carries no figure.** Only the record year is labelled, so the last twelve months in Bought is the page's one recent figure. The part-year's amount is still in its tooltip.
  - **"Cases open" moved into the Cases card, and "How it is running" has a third ring, Capacity in use.** The Cases card's line now gives what is open and the customer-raised trend; the median days to close left the page and stays in the Service tab.
- Left as it is, on purpose: the sentence repeats the Bought and In play figures. It is the summary; the tiles are the figures.
- 28 Dec, on the Bookings by fiscal year card: "the bookings chart looks quite plain . What can we add?", then "can we add a rolling four years average line? Show me a mockup", then "go with A but can we stylize the line?" (A was a figure on every full year). v10.5 put the figures inside the columns and drew a gradient line outlined in white. He sent a screenshot of it: "the viz doesn't look good". The line started in mid-air, its outline cut the tops of the columns, and the figures in the columns made it heavy. Shown three reworks, he chose the first: "go ahead with 1". v10.6 (see `git log --oneline`):
  - **Nothing is drawn inside a column.** Every full year's figure stands in a row under the year labels, the record year in bold. The part-year still carries none. The columns are a little slimmer.
  - **The rolling four-year average is one thin dark line over the columns** (`OVE.roll`), with a point on each year and a ring on the last. No outline, no colour fade. A key above the chart reads "Four-year average, now $X". The column tooltip gives the year's average.
  - The line needs five full years of bookings to draw two points. 34 of the 81 accounts have that; the other 47 show the chart with its figures and no line and no key.
  - Not built, and shown to him: the line run across the whole chart with the early years dotted (the average of the years there are); a mark on each column in place of the line; a three-year and a two-year window (42 and 57 accounts).
- 28 Dec, after the chart: "okay I think this info is good. Can you do a full analysis of the design and visualizations of the Overview now and look for things that can be polished?" He was given fifteen findings in three groups, with a numbered picture of where each sits. His answer: "do 1 to 8 as one pass, then 9 and 10 as a consistency pass". Then, for the rest: "go ahead with 11 - 15".
- v10.7 (see `git log --oneline`), the first pass, with no switches (each pass is one commit, to be reverted whole):
  1. **Room to grow carries its unit**: "$548K next best offer", as the three numbers do. The line under it is the offer's name alone.
  2. **The industry's level is a thin arc outside the Features in use ring**, from the same start, so the two lengths read against each other. Its caption is "Industry 62%" behind the same thin line. It was a short stroke across a track too pale to be seen, with a caption that had to explain it.
  3. **The year in progress is drawn as unfinished**: a pale column with a dashed outline. It was the strongest colour on the page.
  4. **Needs attention**: one label over each group (the first group's in the card's head) where every row carried a tag; "3 of 6 shown" is gone and the button under the list is the one counter, with a chevron; every row says its count once ("21 renewals have no quote started / Of the 24 due in the next 12 months").
  5. **No dead space in the shorter card of a row**: a card is a column, its closing line stands at its foot (so the last lines of the cards in a row are level), and the rings stand in the middle of the room they have and are larger. In D3 the panel's two cards take up the panel's spare height; the gaps between its blocks are the page's own.
  6. **The three origins of cases are rows**, the count first and right-aligned, where the third key fell alone to a second line.
  7. **Ring captions are one line each.** A long one may take two in D3, and any may in a window under 1280 wide. The rings shrink with their card.
  8. **Accounts with little data**: an account with no cases gets a narrower Cases card with one quiet line in its middle; In play with no deals says "No open deals."; a ring with no figure is an empty track; the chart's columns are wider when there are five years or fewer; the record-year line is left out under three years of bookings.
- v10.8 (see `git log --oneline`), the second pass, also with no switches:
  9. **Card edges and shapes.** The white cards and the three numbers carry a hairline (`--ove-edge`), so they hold their edge where the page's ground fades to near-white. One corner radius for every card, band and strip (28px; the cards inside D3's panel keep 22px). One padding (28px above and below, 30px at the sides), so the sentence, the three numbers and every card's title start on the same line down the page.
  10. **Type.** Four text sizes where there were eight: 13px for labels, 14px for running text, 15.5px for a row's headline, 17px for a card's title. Three weights where there were five: 400, 600, 700. The figures keep their own sizes. Under the chart the record year is in bold and the other years in the regular weight.
  - Found on the way: the Everpure theme sets `box-shadow: none !important` on every element, so the shadows this page's styles asked for were never drawn. They are taken out of the styles; the hairline does their work.
- v10.9 (see `git log --oneline`), findings 11 to 15, with no switches:
  11. **Header.** "Download one-pager" is a quiet outlined button, no heavier than the layout control beside it. Two things in this finding were left alone. The site picker reads "11 sites …" because that is the app's own label for the menu, not a cut-off; it is frame code shared by every tab. The D | D2 | D3 control stays, since he is keeping the three arrangements as options; `OVE.pick = false` hides it for a showing.
  12. **The three numbers answer the pointer**: the card's edge and ground take a tint (in D2, where they stand in one band, the label is underlined).
  13. **The chart's baseline is a hairline**, a little firmer than the rules between rows. It was the heaviest line on the page.
  14. **In D the date of the figures is a quiet line at the foot of the sentence's card**, and the sentence starts at the card's top, level with "Needs attention". The card is as tall as the attention card beside it, so the empty band has not gone: it is under the sentence now, not above it. D2 and D3 are as they were.
  15. **One entrance.** When an account's Overview opens, the chart's columns rise from the baseline, left to right, and the average line is then drawn across them (about 1.2 seconds in all). It plays on opening the tab, on changing account and on changing arrangement; not on a redraw of the same page (the attention list opening), not in print, and not for a reader who has asked the system for less motion.
- 29 Dec, looking at D3: "why is cases part of the left panel?" It was there because "Who holds it" had been, and Cases took its slot on 28 Dec. Then: "can you look at the layouts of all the three Overview options for inconsistencies like this and let me know?" He was given nine findings with a numbered picture of each arrangement. His answer: "let's fix all of them".
- v10.19 (see `git log --oneline`), the consistency pass, with no switch except for the first:
  1. **Cases is out of D3's panel** (`OVE.d3cases`). The panel is the first of the page's three columns and holds the sentence and what needs attention. In play, How it is running and Cases run as one row under it, as in D2, and Room to grow is a strip across the foot. The attention card runs to 8px of the panel's edge, so its text starts on the sentence's line, and stands at the panel's foot. Where the panel is the taller side, the bookings chart grows to the panel's foot (the columns are shares of the chart's height now, in every arrangement). A third card beside In play and How it is running, first suggested, did not fit: three cards in D3's right side would have been about 270px each.
  2. **The date of the figures is one quiet line under the sentence** in all three. It was that line in D, a pill to the right in D2 and a pill above the sentence in D3.
  3. **A card's own figure is 34px everywhere**: the year's cases and the next best offer. In D both were 46px, the size of the three numbers.
  4. **The card under the In play number is titled "What is in play"**, as "Running" stands over "How it is running". **The parts of a figure add up to it as shown**: Kentworth read $13.0M over parts shown as $7.5M, $3.8M and $1.8M, each rounded on its own; it now reads $7.4M, $3.8M, $1.8M (see "Money" below).
  5. **Capacity is told in one place.** Its six-month change ("Up 12% in six months") is a second line under the Capacity ring. Room to grow keeps the offer and its name.
  6. **D3's three numbers stand on one surface**, white, as in D. Each had its own tint (lavender, blue, the rings' pale grey), and the third read as switched off.
  7. **The In play key is three rows** where the card is a third of the page (D2 and D3), the figure first, as the Cases key is. In D's wider card it stays one line.
  8. **A card's top right corner is for its Open button only.** "Act now" stands beside the title of Needs attention, and the "Watch" label over the second group stands at the left with it. Room to grow has no button: none of the six tabs has a view for the offer.
  9. **Rows of three are equal thirds**, on the columns of the three numbers. In D2 the band's dividers fall on the gaps between the cards under them and each number starts where its card does. A Room to grow strip lays its three pieces (name, figure, offer) on the same three columns.
  - Done on the way, each following from the nine: the line under a ring's name is 13px, a label, so three captions stand clear in a card a third of the page wide; a Cases card with no cases keeps its third of the row (it was narrower); in D an account with no next best offer has two cards in its last row, on the 7 to 5 split of the rows above; in D the Room to grow figure stands under the title, level with the Cases figure beside it.
- Next: his review.

## What the page holds

The same nine things in each arrangement, and nothing else:

1. **One sentence**, built by rule from the figures, with the date of the figures as a quiet line under it. For the made-up account Kentworth Group (`A-0005`): "Kentworth has bought $41.6M from us since 2019. The last twelve months ran 25% ahead of the year before, and $13.0M is now in play."
2. **Needs attention.** The app's own alert rules, the three most pressing shown, the rest behind "N more"; one "Act now" or "Watch" label over each group.
3. **Bought.** Lifetime net bookings; one line: the last twelve months against the year before.
4. **In play.** Open pipeline plus renewals due in 12 months; one line: how many open deals and renewals that is.
5. **Running.** The number of arrays; one line: their capacity and how many sites.
6. **Bookings by fiscal year.** One colour, the year in progress a pale column with a dashed outline, each full year's figure in a row under the year labels, the rolling four-year average as a thin line with a point on each year, one line of text under it.
7. **What is in play** (the card's title; the number above it is "In play"). Committed, not yet, renewals; the three largest deals; the share due by the end of the fiscal quarter.
8. **How it is running.** Three rings about the fleet: arrays in contract, features in use (the industry's level a thin arc outside the ring), capacity in use (with how many arrays are past 85% full and the change over six months). Facts only, no judgement.
9. **Cases** (how many the last twelve months raised, who found them (three rows), what is open now, customer-raised cases against the year before) and **Room to grow** (the value of the largest next best offer on record and its name).

The three arrangements:

- **D, the executive cut.** The sentence beside what needs attention; the three numbers; bookings beside in play; running, cases, room to grow as three equal cards under the three numbers.
- **D2, numbers first.** The sentence as a strip; the three numbers large in one band; attention beside bookings; in play, running, cases as three equal cards under the three numbers; room to grow as a strip on the same three columns.
- **D3, side panel.** The sentence and what needs attention in a panel one column wide; the three numbers and bookings beside it; in play, running, cases as three equal cards under them; room to grow as a strip. Until v10.18 the panel also held Cases, and in play and running stood on the right (`OVE.d3cases = 'panel'`).

All three stay as options (Ayushman, 28 Dec).

## The rules in force

- **No AI-written text.** Every sentence on the page is assembled by a rule from the workbook's figures and carries their date.
- **No score, no scorecard, no bands** (George, 24 Dec).
- One price measure: net bookings.
- Only the Overview tab changes. Every other tab is as v9.4 drew it.
- Nothing is deleted. v9's Overview and v8's four layouts stay in the file, switched off.
- As little text on the page as possible. No explanatory text beside toggles.
- Colour means one thing each: violet is what they bought, blue is open pipeline, green is renewals. Rose and amber are kept for "Act now" and "Watch" and always carry the word. Everything else is the neutral: the rings, and the case origins as one hue from light to dark.
- No text under 13px; key figures 28px and up.
- Pictures and notes use made-up accounts only. Do not paste real customer names or hostnames from the workbook into a chat or a note; `company.what_they_do` in the workbook names real customers.

## The switches

All in one object, `OVE`, in the app script (search for `const OVE =`):

| Switch | Now | What it does |
|---|---|---|
| `OVE.on` | `true` | `false` brings back v9.4's Overview, its Sky look and its frame, exactly. Checked pixel for pixel against v9.4. |
| `OVE.lay` | `'d'` | The arrangement drawn first: `'d'`, `'d2'` or `'d3'`. |
| `OVE.pick` | `true` | The D / D2 / D3 control beside the account's name. `false` removes it. |
| `OVE.more` | `false` | Whether the attention list is open past its first three. |
| `OVE.cases` | `true` | The Cases card where "Who holds it" stood, in all three arrangements. `false` brings "Who holds it" back; checked pixel for pixel against the page as it was before. |

| `OVE.plain` | `true` | The three numbers as plain figures with one line each. `false` brings back the small chart in each (columns, bar and keys); checked pixel for pixel against the page as it was before. |

| `OVE.roll` | `true` | The rolling four-year average line on Bookings by fiscal year, and its key. `false` draws the chart without it. |

| `OVE.d3cases` | `'row'` | Where Cases stands in D3. `'panel'` puts it back in the left panel, with In play and How it is running beside each other on the right and the panel at its old width, as in v10.2 to v10.18. The other eight changes of v10.19 stay. |

The v10.4 changes have no switch, at his word. To undo them, revert that commit. The same holds for the polish passes (v10.7 to v10.9) and for v10.19 apart from `OVE.d3cases`: each is one commit. The line (v10.5, redrawn in v10.6) has a switch; the figures on every full year do not.

He is keeping all three arrangements as options, so `OVE.pick` stays `true`. To show only one: set `OVE.lay` to it and `OVE.pick` to `false`.

## Where the code is

- `oveBuild(c)` builds the page for one account and returns `{ root, head }`. `briefP1` (the Overview's builder, inside `ov5Page`) calls it first; when it returns a page, v9's Timeline and v8's layouts are not built. If it throws, the error is logged as `ove:build` and v9.4's page is drawn in v9's frame.
- `oveApply()` is called by `render()` beside `v9LookApply()`. It sets `data-ove="on"` on `<html>` only while an account's Overview tab is open, and takes the title-row pieces away on every other page.
- `oveHead(h)` adds to the account's title row: the initials tile, three facts, the layout control and Download one-pager. They leave with the tab.
- Styles: `<style id="sentinel-v10-overview">`, after v9's block. The page's rules sit under `#panel .ove`. The frame's rules sit under `html[data-ove="on"]`, written three times in each selector to outrank the theme's own frame rules without `!important`.
- Class and function names start with `ove`. The class `ov10` was already taken in this file by an older Overview.
- Figtree (SIL Open Font License) is carried in the page as base64, as the file's other faces are.
- It reuses v9's small kit (`ov9Kit`: fiscal quarters, capacity format, the chart tooltip).

## How each figure is made

- **Money**: one decimal from $1M up to $100M ($41.6M, $13.0M), so the parts of a figure can be seen to add up to it. Elsewhere the app's `finMoney`. Financials itself shows whole millions from $10M up; the values are the same. From v10.19 the parts are made to add up (`fit` in `oveBuild`): each part of $1M or more is cut to a tenth of a million and the tenths left over go to the parts cut the most, so one part can read a tenth under its own rounding (Kentworth's committed is $7.46M and reads $7.4M). A part under $1M is shown as it is. It applies under $100M; above that the number is in whole millions and the parts are shown as they are (two accounts).
- **Sentence**: lifetime net bookings and the year of the first purchase; the last 365 days against the 365 before (`M.bk`); in play. It has wordings for level, more than three times, no prior year, nothing booked, nothing in play and no bookings at all. The account's short name drops one trailing word such as Group, Inc or Ltd.
- **Needs attention**: act now: open deals past their close date, renewals due in 12 months with no quote started, open escalations. Watch: lapsed renewals, deals closing within 30 days, contracts ending within 120 days. Sorted act first, then by the money in them. The windows come from `OVP1_RAIL`.
- **Bought**: lifetime net bookings; the line compares the last 365 days with the 365 before (`M.bk`). With `OVE.plain = false` the tile also draws twelve small columns, windows of three months ending today.
- **In play**: all open deals plus renewals due in 12 months; the line counts them. Committed, in the In play card, is the forecast category Commit.
- **Running**: active arrays; the line gives raw capacity and the number of sites. Out of support is the register's flag and ending soon is six months of support or less; that split is the "Arrays in contract" ring, and the tile's bar when `OVE.plain = false`.
- **Bookings by fiscal year**: up to nine fiscal years ending with the current one, by the register's own quarter label. Empty leading years are dropped. A figure is drawn on every full year. The rolling four-year average of a full year is the mean of that year's net bookings and the three years before it, counting a year with no bookings as zero; it is drawn from the first year that has three years of history behind it to the last full year, and never on the year in progress. For Kentworth Group: $4.7M, $6.1M, $6.2M, $5.2M, $5.1M (FY22 to FY26).
- **Capacity in use**: as Install base's Capacity view states it. Weighted by raw capacity, over the live arrays that report how full they are; "past 85% full" counts the reporting arrays. For Kentworth Group: 42%, 3 past 85% full. Two of the 81 accounts have no array that reports it. The second line under the ring is the capacity growth over six months from the expansion signals (the mean, for a group), shown from half a percent up; 45 accounts carry it.
- **Share due to land**: deals with a close date and renewals falling before the end of the current fiscal quarter (the next one if this one has under 30 days to run), over everything in play.
- **Features in use**: the measure the old score was built on (`featadopt`), shown as a fact; the mark on the ring is the industry figure.
- **Cases**: counted exactly as the Service tab counts them. The rows come from the tab's own `sv7Rows`; the last twelve months are 365 days; the three origins are the tab's (proactive behind the scenes, proactive seen by the customer, customer-raised); customer-raised is compared with the 365 days before; open now and its Sev 1 and Sev 2 counts come from the same rows. For Kentworth Group: 169 cases, 107 + 42 + 20, 38 open with 5 at Sev 2, customer-raised 31% down. Accounts with no cases say "No cases on record." (25 of the 81).
- **Who holds it** (off, `OVE.cases = false`): the contact whose role is Executive sponsor, else the Economic buyer, else the first contact. Commitments are the ones on our side.
- **Room to grow**: the whitespace row with the largest offer value. Accounts with no offer on record have no Room to grow.
- A group is its accounts added together. Its title row says "Group of N accounts".

## The frame, while the Overview is open

- Pastel ground; the top bar as one rounded glass bar; the sheet is transparent and 1360px wide instead of 1280, as in the pictures.
- The tab row sits in the top bar from a window width of 1300px. Narrower, it is a pill row under the account's name.
- The search opens to its usual 320px field; the tab row steps aside while it is open.
- The group-level notice under a group's name is hidden; the title row says the same.
- On every other tab all of this is gone and the frame is v9.4's.

## The download

Download one-pager prints the page, as before. The whole page lands on one landscape sheet, Letter or A4, under the print masthead. The frame is not printed.

## What differs from the pictures he approved

- "Past due" in the deal rows, where the pictures said "Past its close date". The long label cut off deal names in the narrower cards of D2 and D3.
- Kentworth shows six things needing attention, not five: lapsed renewals are a line of their own.
- The picture's tab "About the company" is "Company" in the app.
- In D3, when the three rows shown are not all "Act now", a small "Watch" label sits over the rows it covers.
- The breadcrumb row stays above the account's name. The pictures did not show it; it is how a reader gets back to the portfolio, the group or a site.
- The pictures show "Who holds it". The page shows Cases in its place, at his request on 28 Dec.
- The pictures show a small chart in each of the three numbers. The page shows them plain, since 28 Dec.
- The pictures show a tag on every row of Needs attention, a mark across the Features ring, the cases' origins as keys in a line, and Room to grow's figure with no unit. The page differs in each since the polish pass of 28 Dec (v10.7).
- The pictures show the bookings columns with one figure and no line. The page shows a figure for every full year under the year labels, and the four-year average line, since 28 Dec.
- Since 29 Dec (v10.19): the pictures show Cases (as "Who holds it") in D3's panel, D3's numbers on three tints, the date of the figures as a pill in D2 and D3, "In play" as the title of two blocks, the capacity change in Room to grow, and "Act now" in the card's top right corner. The page differs in each.

## Checked, and not checked

Checked on 25 Dec, in Chromium, at 1440 by 900 unless said otherwise:

- The app script parses.
- All 81 accounts open in the new Overview with no script error, no broken figure text and no sideways scrolling (each account in one arrangement, every third in all three).
- Looked at, one by one: Kentworth Group in all three arrangements; a group, a sparse account and a third account in one or two each.
- The layout control, the attention list's toggle, the column tooltip, and where each tile, row and "Open" button lands.
- `OVE.on = false` is pixel-identical to v9.4's Overview.
- Bookings, Renewals, Pipeline, Fleet, Cases, Company and the portfolio page after visiting the new Overview are pixel-identical to v9.4 visited the same way.
- Window widths 1920, 1366 and 1100: nothing cut off or overlapping. 390: nothing breaks, but the page is not designed for a phone.
- The download: one page for Kentworth in all three arrangements, on Letter and A4; also a group and one more account.

Checked again on 28 Dec for v10.2, the same way:

- The app script parses. All 81 accounts open with the Cases card, with no script error and no broken text; in each, the three origins add up to the year's count.
- Looked at: Kentworth Group in all three arrangements, and an account with no cases.
- "Open Service" lands on Service, Cases.
- `OVE.cases = false` is pixel-identical to the page as it was before, in all three arrangements. Bookings and Service's Cases view are unchanged.
- The download is still one page in all three, on Letter and A4.

Checked again on 28 Dec for v10.3, the same way: the script parses; all 81 accounts open with three plain tiles, no script error, no broken or cut-off text; Kentworth Group looked at in all three arrangements; a tile still opens its tab; `OVE.plain = false` is pixel-identical to the page as it was before, in all three; Bookings and Service's Cases view are unchanged; the download is one page in all three, on Letter and A4.

Checked again on 28 Dec for v10.4, the same way: the script parses; all 81 accounts open with no script error and no broken text; in each, the capacity ring shows the figure the Capacity view's own measure gives; no account shows "Cases open" in "How it is running"; the part-year's amount is in its tooltip; Kentworth Group looked at in D and D3; the download is one page in all three, on Letter and A4. The change touches only the Overview's own builder, so other tabs were not compared again.

Checked again on 28 Dec for v10.5, the same way: the script parses; all 81 accounts open with no script error and no broken text; 34 carry the line and its key, 47 carry neither; no figure spills out of its column or runs into its neighbour; the line's two ends stay inside the chart; the tooltip on a column gives the year's average; `OVE.roll = false` removes the line and the key; Kentworth Group looked at in all three arrangements, and the chart alone on four other accounts (one with a steep rise, a group, two with two years of bookings); the download is one page in all three, on Letter and A4, and the line prints. The change touches only the Overview's own builder, so other tabs were not compared again.

Checked again on 28 Dec for v10.6, the same way: the script parses; all 81 accounts open with no script error and no broken text, at 1440 and at 1100 wide; 34 carry the line and its key, 47 carry neither; the line has one point for each year it covers and every point stays inside the chart; no figure spills out of its slot under the axis and each full year with bookings has one; the tooltip on a column gives the year's average; `OVE.roll = false` removes the line and the key; Kentworth Group looked at in all three arrangements, and the chart alone on four other accounts, the one in his screenshot among them; the download is one page in all three, on Letter and A4. The change touches only the Overview's own builder, so other tabs were not compared again.

Checked again on 28 Dec for v10.7, the same way: the script parses; all 81 accounts open in all three arrangements (243 draws) at 1440 and at 1100 wide with no script error, no broken text and no sideways scroll; no ring caption runs into its neighbour or out of its card; nothing spills out of a card and no figure is cut off; 25 accounts show the quiet Cases card and 33 "No open deals."; Kentworth Group looked at in all three arrangements, with the attention list open, and at 1100 wide; a small account looked at in D; the download is one page in all three, on Letter and A4. The change touches only the Overview's own builder, so other tabs were not compared again.

Checked again on 28 Dec for v10.8, the same way as v10.7: 243 draws at 1440 and at 1100 wide with no script error, no broken text, no sideways scroll, no clash, no spill and nothing cut off; the styles now hold only the four text sizes and three weights named above; Kentworth Group looked at in all three arrangements and a small account in D and D3; the download is one page in all three, on Letter and A4.

Checked again on 28 Dec for v10.9, the same way as v10.7: 243 draws at 1440 and at 1100 wide, clean; the entrance was watched to start on opening, not to start again when the attention list opens, and to start again after leaving the tab and coming back and on a change of arrangement; the hover of a number looked at in each arrangement, and the download button's; the download is one page in all three, on Letter and A4, with the columns and the line on it.

Checked again on 29 Dec for v10.19: the script parses; all 81 accounts in all three arrangements (243 draws) at 1440, 1100 and 900 wide with no script error, no broken text, no sideways scroll, no clash of ring captions, no spill and nothing cut off. In every draw: the parts of In play add up to the number as shown; the date of the figures is the quiet line; no label stands in a card's top right corner; one card is titled "What is in play" and none "In play". At 1440: a row of three is three equal cards and its titles start where the three numbers do (and a strip's three pieces with them); in D3 the panel holds no Cases, is as wide as the card under it and as tall as the side beside it, and the chart's columns have their height. Each switch was tried on six accounts in all three arrangements (`plain`, `cases`, `d3cases`, `roll`, `pick`, the attention list open), and `OVE.on = false` still draws v9's page. Looked at: Kentworth Group in all three arrangements; in D3 also four other accounts (none needing attention, one row, no cases and no offer, the largest group), the attention list open, and `OVE.d3cases = 'panel'`; in D an account with no offer and no cases. Bookings, Pipeline, Fleet, Cases and Company profile open without error. The download is one page in all three, on Letter and A4 (the narrow-window rules added here are for the screen only; in print they had stacked D2's band and D3's panel onto a second page).

Not checked: Safari and Firefox, a wall screen, a screen reader, a real printer. Figures were not reconciled account by account against their tabs; Ayushman asked for a mockup, not a data check.

## Links

- The pictures (D, D2, D3): https://claude.ai/artifact/R5HyFtUZuo6x9GvQFWQAyE
- The brief: https://claude.ai/artifact/ELkfU27KGtrAUSdggqPGpM

Both are private to Ayushman unless he shares them.
