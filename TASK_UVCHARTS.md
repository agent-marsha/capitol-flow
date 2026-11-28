# TASK — Volume section: row links (Robinhood + TradingView) and a volume chart on the stock page

Extend the EXISTING app. Do not redesign it. Read `web/app.js` and `web/styles.css` first.

## User request, verbatim
> "For the Where the volume is section show the charts on the stock page. Also link to robinhood
> and trading view page"

Two changes. Both are display-only — **do not modify any Python file.**

---

# PART 1 — Row links in "WHERE THE VOLUME IS." (`#unusual-vol`)

Each row in the screener table gets two links, mirroring the pattern the option rows already use
(`.opt-link`, and the `Robinhood ↗` link added earlier). Add them in the existing `DAY` column or
as a trailing cell — whichever the dominated markup makes cleanest — and keep the table
**scannable**; this must not turn a dense screener into a wall of buttons.

**TradingView** — link to the chart, not a symbol page (symbol pages need an exchange prefix the
data does not carry, so a bare ticker resolves via the chart route):
```
https://www.tradingview.com/chart/?symbol=<TICKER>
```
label `TradingView ↗`. `target="_blank" rel="noopener noreferrer"`. aria-label:
`Open <TICKER> on TradingView, new tab`.

**Robinhood** — there is **no public per-ticker options URL**; the verified working URL is the
stock page:
```
https://robinhood.com/us/en/stocks/<TICKER>/
```
Dotted tickers map to a dash (`BRK.B` -> `BRK-B`). label `Robinhood ↗`. aria-label:
`Open <TICKER> on Robinhood, new tab`. Do **not** claim this opens an option or a chart.

Both links must be **inline SVG-or-text links styled like `.opt-link`** — no icons, no buttons,
no background chips.

---

# PART 2 — Volume chart on the stock page (`#/stock/<TICKER>`)

The screener tells you a name traded unusual volume. On that name's stock page there should now be
a **volume picture**, not just the numbers.

## Where
A new block on the stock page, placed **after the existing OPTIONS block and before/near THE
HISTORY section**. Section id `#uv-stock`. Follow the existing page rhythm: `micro` label,
`h3`/`h4` heading, then the graphic.

## What to draw — a volume bar chart
Use `prices[TICKER].daily` (same source the candlestick chart uses: `{t,o,h,l,c,v}`).
- **Bars = daily volume**, last ~60 sessions, oldest left.
- **The 20-day average volume as a line** over the same window, so "unusual" is visible as bars
  poking above it.
- **Flag days that fired the unusual-volume screen** — the row's own `date` (from
  `D.unusual_volume.recent` and also `D.unusual_volume.fires` if the ticker appears there).
  A fired bar gets a **marker above it** (small filled tick/dot) and a **visually distinct bar
  fill**. The marker must not rely on colour alone — add the tick shape so it survives colour
  blindness.
- If the chart would be unreadable at 60 bars on a phone, drop to 30; do not shrink bars to
  sub-pixel.

## The readout next to/under the chart
One compact row of facts, no prose paragraphs:
- **Latest session volume vs its 20-day average** (e.g. `782.6M vs 287.6M · 2.7×`)
- **Elder Impulse state** for the latest bar if it can be derived client-side, else omit rather
  than guess — **do not compute indicators you cannot verify**.
- The number of fired days in the window, e.g. `2 unusual days in 60`.

## THE HARD CASE — tickers with no price data
The screener covers ~503 S&P names but `prices` carries only ~120. So most screener rows point at
a ticker with **no OHLCV on hand**.

- **If `prices[TICKER]` is missing or has fewer than ~25 daily bars: render NOTHING.** No chart,
  no empty frame, no placeholder, no error. This is expected, not a failure.
- **Never fabricate a volume series**, and never draw a chart from the screener's single row.
- Do **not** fetch anything from the browser — this app boots from the bundle and makes no data
  calls for charts.

---

## Wording — unchanged discipline
- The chart describes **where volume was abnormal**. It is not a signal.
- **Banned** anywhere in these additions: bullish, bearish, accumulation, distribution, buying
  pressure, selling pressure, smart money, strength, weakness, conviction, breakout, confirm.
- A bar above the average says the session traded more than usual. It does **not** say which way.
  If you label the flagged bars, use `UNUSUAL` / `HIGH VOLUME` — never `BUY`, `BREAKOUT` or
  `STRENGTH`.
- Where the price went that day is a separate fact; if you show it, describe it plainly.

## Guardrails
- No `NaN` / `Infinity` / `undefined` / `$0` on screen.
- Missing/`null` `unusual_volume`, or a ticker absent from `recent`: the stock page renders
  exactly as it does today — no new empty block.
- No client-side fetch. No Python edits.
- `node --check web/app.js` passes. No existing section's behaviour changes.
- Responsive: the chart must scale, not overflow; the row-links block must stay scannable at 375px.

## Definition of done
- Every `#unusual-vol` row carries a working TradingView link and a working Robinhood link.
- A stock page for a ticker WITH price data shows a volume bar chart with a 20-day average line
  and flagged unusual days, plus the compact readout.
- A stock page for a ticker WITHOUT price data renders nothing extra and logs no error.
- No banned word appears in either addition (verify programmatically).
- `node --check web/app.js` passes.
