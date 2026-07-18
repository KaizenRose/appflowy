# Stock Research Kit

A personal equity-research kit built on **Anthropic's Claude for Financial Services** marketplace, extended with the workflow improvements developed while researching NVR, Inc.

> ⚠️ Everything this kit produces is **research and analysis, not financial advice**, and never a recommendation to buy, sell, or hold. It does not move real money.

## What's installed

```bash
claude plugin marketplace add anthropics/financial-services
claude plugin install financial-analysis@claude-for-financial-services
claude plugin install equity-research@claude-for-financial-services
```

- **financial-analysis** — DCF, comps, LBO, 3-statement models, competitive analysis, deck QC
- **equity-research** — earnings analysis, initiating coverage, sector overviews, morning notes, screens

## The five core commands

| Command | What it does |
|---|---|
| `/comps [TICKER]` | Trading multiples vs. closest peers → cheap or expensive at a glance (Excel) |
| `/dcf [TICKER]` | Discounted cash flow with WACC + sensitivity → a fair-value number (Excel) |
| `/competitive-analysis [TICKER]` | Competitive landscape & moat assessment |
| `/earnings [TICKER]` | Post-earnings update: beat/miss, management tone, thesis check |
| `/3-statement-model [TICKER]` | Linked income statement, balance sheet & cash flow (Excel) |

> If a `/command` doesn't register, the plugins were installed mid-session — start a fresh session so they wire up as native slash commands. The workflow in `SKILL.md` runs the same analysis regardless.

## What this thread added (the enhancements)

The stock kit's commands assume premium data feeds (FactSet, S&P/Kensho, Morningstar, etc.) that require paid subscriptions. When those aren't connected, the plain commands fall back to thin data. This kit's `SKILL.md` codifies a **public-data workflow** that produces institutional-quality output without a premium feed:

1. **Public-data research fan-out.** Gather figures via parallel research passes over SEC filings, earnings releases, Census/NAHB/Freddie Mac, and reputable aggregators — cross-checked, with `[E]` flags on anything estimated.
2. **FCF-first DCF.** Value on unlevered free cash flow / owner earnings, not accounting EPS — and include an explicit **FCF-vs-net-income conversion** table (decisive for capital-light vs. land-heavy businesses).
3. **Formula-driven, verified models.** Every Excel is built with live formulas (blue = input, black = formula, green = cross-tab link) and **programmatically verified before delivery** — comps statistics recomputed, DCF arithmetic checked, 3-statement balance/cash-tie-out proven with the `formulas` library.
4. **Compile-to-deliverable.** Consolidate a full run into a downloadable **Markdown + PDF** report (see `reports/`).
5. **Disclaimer discipline.** "Analysis, not financial advice" carried into every artifact.

## Contents

```
stock-research-kit/
├── README.md                      ← this file
├── SKILL.md                       ← the reusable stock-report workflow
├── reports/
│   ├── NVR-research-report.md     ← worked example (compiled)
│   └── NVR-research-report.pdf
└── models/
    ├── NVR_Comps_Analysis.xlsx
    ├── NVR_DCF_Model.xlsx
    └── NVR_3Statement_Model.xlsx
```

The NVR files are a **worked reference example** of the full five-command run, produced with the workflow above.
