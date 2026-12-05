# Apple Revenue Atlas

An executive Power BI report that turns five years of Apple's public financials into one interactive view, built around a custom 3D globe instead of a standard map. The final build uses a dark navy executive theme with a dedicated filters rail and subtle motion.

![Apple Revenue Atlas dashboard](assets/report-dark.png)

<p align="center">
  <a href="https://momahmoud02.github.io/apple/"><strong>▶ Open the live dashboard</strong></a><br />
  <sub>Runs in the browser, no install. Reported financials with allocated country views, as noted below.</sub>
</p>

## Overview

| Item | Detail |
|---|---|
| Period | FY2021 - FY2025 |
| Coverage | 13 markets across 5 regions |
| Tooling | Power BI Desktop, DAX, HTML/CSS measures, TypeScript custom visual (Three.js) |
| Filters | Fiscal Year, Region, Country, Product Category |
| Page size | 1366 x 768, single-page executive layout |

All four slicers drive the same model, so the KPIs, trend, product mix, hub ranking, insights, and globe update together.

## What the report includes

- **Five KPI cards** - Revenue, Gross Profit, Gross Margin, Net Income, and Free Cash Flow, each with its own margin or context line.
- **Dedicated filters rail** - a dark panel that groups the four native slicers and labels their scope, separate from the analysis area.
- **Revenue and Net Profit trend** - a five-year comparison that keeps the full history visible while highlighting the selected year.
- **Revenue mix by product** - iPhone, Services, Wearables/Home/Accessories, Mac, and iPad, with revenue, share, and a note on product-level totals.
- **Top 5 global hubs** - country, hub city, region, revenue, and share, ranked with `RANKX` / `TOPN`.
- **Executive insights** - insight lines that follow the active filter context.
- **3D revenue globe** - a custom visual with revenue bubbles, region coloring, left/right rotation, drag interaction, reset, and click-to-focus.

## Design

The page runs on a `#0B1220` navy canvas with translucent HTML/CSS cards, a glass-style header, and staggered entrance animations on the KPI cards, filter rail, and insight list. All card content is rendered from DAX measures, so the styling follows the filter context rather than sitting in static images.

![Standalone 3D globe demo](assets/globe-dashboard.png)

## The technical challenge

The Year slicer initially changed only the header labels, not the figures. The cause was a one-direction relationship between `Calendar Table[FiscalYear]` and `Balance Sheet`:

```text
Calendar Table (many)  ->  Balance Sheet (one)     OneDirection   # filter did not propagate
Calendar Table (many)  <->  Balance Sheet (one)    BothDirections # fixed
```

After changing the cross-filter direction, the filter chain reached Income Statement, Cash Flow, Geographic Revenue, and Product Revenue. Selecting FY2025 alone moved consolidated revenue from **$1.95T** (all years) to **$416.2B**, and the globe, product mix, and hub table followed.

## DAX and report engineering

- Dynamic HTML/CSS measures build the header, KPI cards, product mix, and insights, including a Data Scope label that stays separate from the Active Context label.
- `REMOVEFILTERS` keeps the five-year trend intact while the rest of the page responds to the selected period.
- Dynamic labels switch between `FY 2025`, `FY2023 - FY2025`, and `ALL YEARS - FY2021-FY2025` based on the slicer state.
- Margin, YoY, and CAGR calculations are context-aware and guard against blank or zero revenue.
- The custom globe uses three data roles beyond country and revenue: optional year, region, and city, plus latitude/longitude. It recognises the 13 Apple reporting hubs and falls back to built-in coordinates when geo fields are missing.

## Repository contents

```text
apple-revenue-atlas/
|-- Apple_Revenue_Atlas_Pro.pbix          # Final Power BI report
|-- Apple_Revenue_Atlas_Globe.html        # Standalone 3D globe demo
|-- Apple_Revenue_Atlas_Globe.pbiviz      # Packaged custom visual
|-- data/
|   `-- Apple_Financial_Analysis_2021-2025.xlsx
|-- assets/
|   |-- report-dark.png               # Final report screenshot
|   `-- globe-dashboard.png           # Standalone globe demo screenshot
`-- README.md
```

## How to open

1. Open `Apple_Revenue_Atlas_Pro.pbix` in Power BI Desktop.
2. Allow the embedded custom visuals if prompted (`appleGlobe` and HTML Content).
3. Use the four slicers in the left panel. Keep a single year or "Select all"; clearing every year intentionally blanks the report.
4. For a standalone demo, open `Apple_Revenue_Atlas_Globe.html` in a browser.

## Data notes

- Financial figures are based on Apple's public annual reports for FY2021-FY2025. FY2021 ended 25 September 2021; later fiscal years end in late September.
- Product-level revenue is tracked separately from the consolidated income statement, so product totals can differ slightly from reported revenue.
- Geographic revenue is allocated across 13 markets and 5 regions; the globe total can differ from consolidated revenue for the same reason.
- This is a personal analytics project. It is not affiliated with, endorsed by, or sponsored by Apple Inc.

## Author

**Mohamed Mahmoud Taha** - Financial Analyst | Data Analyst

GitHub: [momahmoud02](https://github.com/momahmoud02)
