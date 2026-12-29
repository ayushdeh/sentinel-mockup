# Sentinel v11: Ayushman's Overview in Ankur's round 7 (context for whoever picks this up)

File: `sentinel-mockup-dev-v11.html`. It opens the same way as `sentinel-round7.html`, with the workbook beside it.

## What this file is

`sentinel-mockup-dev-v11.html` is **Ankur's `sentinel-round7.html` as it stood on 29 Dec 2026, plus one add-on**: Ayushman's executive Overview tab from `sentinel-mockup-dev-v10.html` (v10.19, the D | D2 | D3 layouts).

- The first v11 commit is a byte-for-byte copy of `sentinel-round7.html` (sha256 `679fa3b4…3a95fb`), so `git diff` between the first two v11 commits shows exactly what was added.
- The add-on is two blocks placed just before `</body>`: a style block with the id `ove-style` and a script block with the id `ove-script`. Apart from one line break before `</body>`, no other line of round 7 is changed and nothing is removed.
- `sentinel-round7.html` itself is not touched and is not in git.

Ayushman's decisions of 29 Dec, in his words: "I need to plug in my Overview into that file", "Use his theme", keep the D | D2 | D3 control, keep the page band, and "Copy beside it as v11 in our naming convention".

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
| `more` | `false` | Whether the attention list is open past its first three. |
| `cases`, `plain`, `roll`, `d3cases` | as v10 | See `V10-OVERVIEW-CONTEXT.md`. |

## What the page holds

One sentence built by rule from the figures, what needs attention, three numbers (bought, in play, running), bookings by fiscal year, what is in play, how it is running, the year's cases, and room to grow. Every card opens the tab that holds its working.

Rules that still apply to this page:

- No AI-written text. Every sentence is built by rule from the data.
- No score, no scorecard, no bands (George, 24 Dec).
- One money measure: net bookings.

## Where the figures come from in this file

Round 7 has none of the v8/v9/v10 Overview code, so the add-on carries a small model of its own (`oveCtx`) that reads the registers directly: lifetime and twelve-month net bookings; the Renewals tab's own model (`rtEvents`, `rtEnrich`) for what is due, unquoted and lapsed; open opportunities; feature adoption against the industry. `oveBuild`, which draws the page, is v10.19's as it stands, with three helper names changed.

**Known differences from round 7's own tabs** (not reconciled; this is a mockup):

- Twelve-month bookings: the Overview counts the last 365 days. The Bookings tab's "in the last 12 months" figure is lower.
- Open deals: the Overview shows each deal at its full value. Round 7's home used expected revenue.
- Round 7's data has far fewer case rows than the v10 file's, and its renewals model returns fewer renewals due, so Cases, renewals and escalations show smaller counts here than in v10 for the same account.

## Left out, compared with v10

- "Download one-pager" (the print page).
- The initials tile and pills beside the account name. Round 7's title row has its own.

## How it was made, and editing it

The two blocks are generated in the Sentinel thread from the v10 Overview source, so the page itself is maintained there. The blocks are self-contained and safe to edit in place. If you do, add a line under "Changes made in place" below so a later regeneration does not lose them.

### Changes made in place

(none yet)

## Checks run on this build

- The add-on script parses.
- Every account's Overview drawn in the three layouts at 1440 wide (243 draws): no script errors from the add-on, no broken text, no sideways scroll, nothing spilling or cut, parts of In play add up to the number shown, rows of three are equal thirds.
- Clicked through for the made-up group `P-002`: the layout control switches layouts; a tile and an Open button open Financials › Bookings; the control and `data-ove` leave with the tab; Deals, Install base, Service and Renewals still render; the attention list opens; `__ove.on = false` draws round 7's home; the band shows this page's line on Overview and round 7's own line on the other sections and when the add-on is off.

Not checked: other window widths, print, Safari, Firefox, phones, screen readers. Figures were not reconciled with the workbook.

One page error, "PRS is not defined", appears at boot. It is in `sentinel-round7.html` as received and is not caused by the add-on.

## Open

- A pricing metric on the Overview (nothing on D, D2 or D3 covers pricing today) and a fuller Room to grow card. Options were drawn for Ayushman on 29 Dec; neither is in this file until he picks.

## Reminders

- The workbook is not fully scrubbed. Do not paste real customer names or hostnames into a chat or a note. Use the made-up accounts (`A-0005` Kentworth Group, `P-002` Kentworth Biosciences) for pictures and examples.
- `sentinel-mockup-dev-v7.html` has uncommitted edits that are not this thread's. Leave them alone.
