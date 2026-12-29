# Sentinel v11: Ayushman's Overview in Ankur's round 7 (context for whoever picks this up)

File: `sentinel-mockup-dev-v11.html`, now at v11.1. It opens the same way as `sentinel-round7.html`, with the workbook beside it.

## What this file is

`sentinel-mockup-dev-v11.html` is **Ankur's `sentinel-round7.html` as it stood on 29 Dec 2026, plus one add-on**: Ayushman's executive Overview tab from `sentinel-mockup-dev-v10.html` (v10.19, the D | D2 | D3 layouts), with two things added for this file in v11.1 (a Pricing card and a fuller Room to grow).

- The first v11 commit is a byte-for-byte copy of `sentinel-round7.html` (sha256 `679fa3b4…3a95fb`), so `git diff` from that commit shows exactly what was added.
- The add-on is two blocks placed just before `</body>`: a style block with the id `ove-style` and a script block with the id `ove-script`. Apart from one line break before `</body>`, no other line of round 7 is changed and nothing is removed.
- `sentinel-round7.html` itself is not touched and is not in git.

Ayushman's decisions of 29 Dec, in his words: "I need to plug in my Overview into that file", "Use his theme", keep the D | D2 | D3 control, keep the page band, "Copy beside it as v11 in our naming convention". Then, on pricing and Room to grow: "I don't see Pricing metrics in the Overview options", "the room to grow card looks empty and plain", and, from two options drawn for him, "go with A".

| Commit | What |
|---|---|
| v11 base | Round 7 as received, under this file name. |
| v11.0 | The Overview plugged in, in round 7's theme. |
| v11.1 | Option A: the Pricing card, and Room to grow as a strip across the page. |

## How it plugs in

The same way round 7's other add-ons do. The script waits until the app is installed (`renderOverview`, `render`, `pl2E`, `D.accounts`), then wraps two global functions by reassignment:

- `renderOverview(panel)`: draws this Overview instead of round 7's account home. If the build throws, the error goes to `c360Err` and round 7's own home is drawn.
- `render()`: after round 7 has drawn, it sets `data-ove` on `<html>` while this Overview is on the page, adds the layout control to the title row, and sets the band's line of words.

It exposes `window.__ove` (the settings) and `window.__oveInstalled`.

**To take it out:** delete the two blocks, or set `__ove.on = false; render()`. Either way the Overview tab draws round 7's account home exactly as before.

## Settings (`__ove.<name> = value; render()`)

| Name | Default | What it does |
|---|---|---|
| `on` | `true` | `false` draws round 7's own Overview. |
| `lay` | `'d'` | Layout drawn first: `'d'`, `'d2'` or `'d3'`. |
| `pick` | `true` | The D \| D2 \| D3 control at the right of the title row. `false` removes it. |
| `look` | `'theme'` | `'theme'`: the page in round 7's own type, ink, hairlines and corners. `'own'`: the page as designed in v10 (Figtree, rounded cards, pastel ground). |
| `band` | `true` | `false` hides round 7's page band while this Overview is drawn. |
| `line` | `'Value, what is in play and what to watch'` | The band's line while this Overview is drawn. Round 7's own line names the health score, which this page does not have. `''` leaves round 7's words. |
| `price` | `'card'` | `'card'`: the Pricing card (v11.1). `'line'`: the same three figures as one line under the bookings chart, no card (the option B that was not chosen). `'off'`: no pricing on the page, as in v11.0. |
| `grow` | `'full'` | `'full'`: Room to grow as a strip across the page with the offers and the workloads not yet covered (v11.1). `'offers'`: the same without the workloads. `'one'`: the largest offer and its name alone, as in v11.0. |
| `more` | `false` | Whether the attention list is open past its first three. |
| `cases`, `plain`, `roll`, `d3cases` | as v10 | See `V10-OVERVIEW-CONTEXT.md`. |

`__ove.price = 'off'; __ove.grow = 'one'; render()` gives back v11.0's page exactly (checked: the page's markup is identical).

## What the page holds

One sentence built by rule from the figures, what needs attention, three numbers (bought, in play, running), bookings by fiscal year, what is in play, how it is running, the year's cases, pricing, and room to grow. Every card with an Open button opens the tab that holds its working.

Rules that still apply to this page:

- No AI-written text. Every sentence is built by rule from the data.
- No score, no scorecard, no bands (George, 24 Dec).
- One money measure: net bookings.

### Pricing (v11.1)

Why it was added: the v9 Overview had a Discount section, which went when the v10 executive cut halved the content. Nothing on D, D2 or D3 covered pricing, and no card opened Deals › Pricing.

- The figure is the discount off list. Under it is one scale from 0% with up to four marks: a tall mark for this account (all deals), a diamond for similar accounts, and a point each for large deals ($750K and over) and small deals (under $250K), joined by a band.
- The closing sentence gives the net price of a TiB and the average deal.
- **Every figure is the Pricing tab's own**: the card calls `pr2Model` and then `pr4KpiModel` over the window that tab is set to (`PR4.kw`), so the card and the tab it opens say the same. The result is kept per account and window in `window.__ovePx`, because that model takes about a quarter of a second for a large group.
- A mark is drawn only where the tab has the figure. Of the 81 accounts and groups, 29 have a figure for both deal sizes and 73 have a similar-accounts figure. A group has no segment of its own, so it has no diamond.
- Where it stands: in D it is the third card of the last row. In D2 and D3, whose row of three is full, it is a strip across the page above Room to grow.

### Room to grow (v11.1)

- A strip across the page that closes all three layouts. It holds what the next best offers come to, each offer as a bar against the largest (the same offer at several accounts is one row), and the workloads the whitespace register lists as not yet covered.
- The bars are pale with a broken edge, the way the year in progress is drawn in the bookings chart: not booked yet.
- Of the 81 accounts and groups, 9 have several offers, 37 have one, and 35 have none. With one offer the strip is a single line. With none there is no strip, as before.

## Where the figures come from in this file

Round 7 has none of the v8/v9/v10 Overview code, so the add-on carries a small model of its own (`oveCtx`) that reads the registers directly: lifetime and twelve-month net bookings; the Renewals tab's own model (`rtEvents`, `rtEnrich`) for what is due, unquoted and lapsed; open opportunities; feature adoption against the industry. Pricing uses the Pricing tab's own model, as above. `oveBuild`, which draws the page, is v10.19's with three helper names changed, plus the two v11.1 pieces.

**Known differences from round 7's own tabs** (not reconciled; this is a mockup):

- Twelve-month bookings: the Overview counts the last 365 days. The Bookings tab's "in the last 12 months" figure is lower.
- Open deals: the Overview shows each deal at its full value. Round 7's home used expected revenue.
- Round 7's data has far fewer case rows than the v10 file's, and its renewals model returns fewer renewals due, so Cases, renewals and escalations show smaller counts here than in v10 for the same account.

## Left out, compared with v10

- "Download one-pager" (the print page).
- The initials tile and pills beside the account name. Round 7's title row has its own.

The Pricing card and the fuller Room to grow are in this file only. The v10 file's Overview is still v10.19.

## How it was made, and editing it

The two blocks are generated in the Sentinel thread from one source, so the page itself is maintained there. The blocks are self-contained and safe to edit in place. If you do, add a line under "Changes made in place" below so a later regeneration does not lose them.

### Changes made in place

(none yet)

## Checks run on v11.1

- The add-on script parses.
- Every account's Overview drawn in the three layouts at 1440 wide (243 draws): no script errors from the add-on, no broken text, no sideways scroll, nothing spilling or cut, parts of In play add up to the number shown, rows of three are equal thirds.
- The Pricing card's five figures against Deals › Pricing for the two made-up accounts (`P-002`, `A-0005`): the same. Its Open button lands on that tab.
- The columns of the Pricing strip and the Room to grow strip start where the cards above them start, in all three layouts.
- `price` and `grow` in each of their values, and the two together switched back to v11.0.
- Clicked through for `P-002`: the layout control; a tile and an Open button; the control and `data-ove` leave with the tab; Deals, Install base, Service and Renewals still render; `__ove.on = false` draws round 7's home; the band shows this page's line on Overview and round 7's own line elsewhere and when the add-on is off.

Not checked: other window widths, print, Safari, Firefox, phones, screen readers. Figures were not reconciled with the workbook.

One page error, "PRS is not defined", appears at boot. It is in `sentinel-round7.html` as received and is not caused by the add-on.

## Reminders

- The workbook is not fully scrubbed. Do not paste real customer names or hostnames into a chat or a note. Use the made-up accounts (`A-0005` Kentworth Group, `P-002` Kentworth Biosciences) for pictures and examples.
- `sentinel-mockup-dev-v7.html` has uncommitted edits that are not this thread's. Leave them alone.
