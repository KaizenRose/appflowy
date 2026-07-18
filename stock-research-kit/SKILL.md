---
name: stock-report
description: >
  Run an end-to-end equity-research workflow on a public company using the Claude for
  Financial Services plugins (comps, DCF, competitive analysis, earnings, 3-statement model),
  producing verified formula-driven Excel models and a compiled Markdown+PDF report — WITHOUT
  a premium data feed. Use when the user wants to research a stock/ticker, value a company,
  build comps/DCF/3-statement models, assess a moat, or compile a stock research report.
  Triggers: "research [TICKER]", "value this stock", "build a DCF/comps/model for", "is X
  cheap or expensive", "does X have a moat", "compile a stock report".
---

# Stock Report — Public-Data Equity Research Workflow

An enhanced wrapper around the `financial-analysis` and `equity-research` plugins. Codifies the
workflow developed researching NVR: institutional-quality output from **public data only**,
**free-cash-flow-first** valuation, **formula-driven + verified** models, and a **compiled
deliverable**.

> **Always** frame output as analysis, not financial advice. Never recommend buying/selling.
> Carry the disclaimer into every file produced.

## 0. Scope & data reality (do this first)

- Confirm the ticker and what the user wants (which of the five analyses; a full run; a report).
- **Check for a data source.** The plugin commands prefer premium MCP feeds (FactSet, S&P/Kensho,
  Morningstar, Moody's, PitchBook…) that need the user's paid subscription + auth. If none are
  connected, say so plainly and proceed on **public data** — good for a first-pass/educational
  analysis, not audited institutional data.
- Note the model's knowledge cutoff vs. today; use current web search for live prices/multiples.

## 1. Gather data — public-source fan-out

Run **parallel research passes** (one per data cluster) rather than one serial sweep. Typical clusters:

- **Target company deep-dive** — business, segments, filings, most recent FY + latest quarter.
- **Peer group** — 4–8 comparables (scale/model-matched); the same metrics for each.
- **Market/industry context** — TAM, demand drivers, headwinds, structure (for the moat/primer).
- **Valuation inputs** — current price, market cap, debt, cash, beta, tax rate, share count;
  10-yr Treasury (risk-free); analyst consensus.
- **Cash-flow history** — 5 years of CFO, capex, D&A, working-capital swings (for the FCF work).
- **Balance sheet** — full line items for the years modeled (must balance).

**Rules:** cite source + period for every number; mark estimates/derived values `[E]`; prefer
primary filings (10-K/10-Q), then earnings releases, then reputable aggregators; say "not found"
rather than guessing. Cross-check load-bearing figures across ≥2 sources.

## 2. The five analyses

Load the matching plugin skill and follow its workflow, with these enhancements:

- **`/competitive-analysis`** — scope it (format, peer set, depth, investment framing) before building.
  Group peers by scale × model; use a positioning view; assess the moat against the four moat types
  (network effects, switching costs, scale economies, intangibles) and state durable advantages vs.
  structural vulnerabilities honestly.
- **`/comps`** — build the Excel with operating stats + valuation multiples and Max/75th/Median/25th/Min
  benchmarking computed over the **peer set (excluding the target)**. For financials/homebuilders,
  P/E and P/B are primary; EV/EBITDA is secondary. Interpret premiums **relative to quality** (e.g. a
  high P/B is justified by high ROE) — don't call a stock "expensive" on one multiple in isolation.
- **`/dcf`** — **value on unlevered free cash flow, not EPS.** Include:
  - a 5-yr **FCF ÷ net income conversion** table (the earnings-quality lens);
  - an **owner-earnings** note (NI + D&A − maintenance capex ± ΔWC);
  - a contrast with peers where cash conversion differs (capital-light vs. capital-heavy);
  - WACC via CAPM (Rf + β·ERP; after-tax cost of debt; capital structure);
  - terminal value both ways (perpetuity growth **and** comps-informed exit multiple) as a cross-check;
  - Bear/Base/Bull scenarios and a WACC × growth **sensitivity** grid.
- **`/earnings`** — verify timeliness first (latest release within ~3 months); beat/miss vs. consensus;
  management commentary; thesis check.
- **`/3-statement-model`** — fully linked IS→BS→CF. Historical actuals + assumption drivers are the
  only hardcodes; everything else is a formula. Model the company's real capital dynamics (e.g.
  buybacks → treasury stock → share count; working-capital drivers).

## 3. Build models — formula-driven & verified

- **openpyxl** for standalone `.xlsx`. Conventions: **blue font = hardcoded input, black = formula,
  green = cross-tab link**; grey fill for inputs, dark-blue section headers, medium-blue checks/totals.
- **Never write computed results into projection cells** — write the formula string.
- **Verify before delivery** (openpyxl doesn't evaluate formulas):
  - recompute the arithmetic independently in Python; and/or
  - evaluate the workbook with the `formulas` library (handles cross-sheet) and assert:
    balance sheet balances (`Assets − L − E = 0`), cash tie-out (`CF ending = BS cash`),
    NI link, retained-earnings roll-forward — all `= 0`.
  - (LibreOffice headless recalc is an alternative but is unreliable on openpyxl files in some sandboxes.)
- Add a **Checks** tab with a master pass/fail.

## 4. Compile the deliverable

When the user wants a report:
- Write a consolidated **Markdown** report: executive summary → each analysis → data/methodology/sources
  → disclaimer. Reference the model files.
- Render a **PDF**: `markdown` (extensions: tables, fenced_code, toc) → styled HTML → Chromium via
  Playwright (`executable_path=/opt/pw-browsers/chromium-*/chrome-linux/chrome`; do **not** run
  `playwright install`). Use `print_background=True` and a footer with page numbers + the disclaimer.
- Deliver the `.md`, `.pdf`, and `.xlsx` files.

## 5. Environment notes

- Plugin slash commands only register in a fresh session after install; mid-session, follow the
  skill workflow directly.
- Premium MCP data servers in the kit require the user's own auth (interactive `/mcp`); they're
  unavailable in headless/non-interactive runs.
- Proxy/egress may block direct fetches of SEC.gov and some aggregators — gather via web search
  extraction and cross-check, and flag that primary-source verification is recommended.

## Reference example

`reports/NVR-research-report.{md,pdf}` and `models/NVR_*.xlsx` are a complete worked run of this
workflow on NVR, Inc. — use them as the output template.
