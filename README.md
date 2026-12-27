# RuralCashFlow

**Seasonal Cash-Flow Financial Structuring & Micro-Enterprise Advisory**  
*Built for Problem Statement 3: AI-Driven Financial Structuring & Demography-Aware Banking/Insurance Matching for Rural Micro-Entrepreneurs.*

RuralCashFlow helps rural micro-entrepreneurs, artisans, and smallholder farmers align working-capital credit, government subsidies, micro-insurance, and lean-month savings with real seasonal income cycles—replacing rigid monthly EMIs and missed sowing/festive credit windows.

## Features

- **Problem Contrast (`#problem`)** — Side-by-side comparison of conventional flat EMI banking CRMs vs. pre-window, elastic seasonal structuring.
- **Seasonal Cash-Flow Structuring Studio (`#studio`)**
  - Supports **Smallholder Farmer**, **Festive Artisan / Weaver**, and **Village Dairy & Kirana** archetypes across 5 Indian agro-economic regions.
  - Interactive sliders for annual turnover and working capital needed, household subsidy categories, collateral profile, and primary seasonal risk.
  - Dynamic **12-Month Cash-Flow vs. Repayment SVG Chart** comparing monthly revenue, flat bank EMI (flagging deficit months), and adaptive step-up EMI with lean-month moratoriums.
  - **Automated Blended Capital Structure** combining eligible subsidy/margin money, subsidized formal credit, parametric micro-insurance, and lean-month sweep savings.
  - **Pre-Window Action Calendar (Q1–Q4)** with proactive disbursement and coverage deadlines.
  - **Context-Aware Advisory Q&A** responding dynamically to the active profile.
  - **Save & Export Brief** — Local scenario comparison (`localStorage`) and print-ready advisory brief.
- **Demography-Aware Banking & Insurance Catalog (`#products`)** — Filterable catalog of 9 rural credit, subsidy, micro-insurance, and savings products with dynamic Match Scores and detail modals.
- **Field Cycle Personas (`#stories`)** — Loadable case profiles for Vidarbha farming, Eastern UP festive pottery, and Cauvery Delta dairy/kirana units.
- **For Banks, RRBs & MFIs (`#partners`)** — Portfolio Resilience Simulator estimating slippage reduction and bundle rates.

## Project Structure

```text
ruralcashflow/
├── index.html          # Main semantic HTML5 markup & SEO metadata
├── styles.css          # Editorial agri-fintech CSS design system & responsive layouts
├── app.js              # Structuring engine, SVG chart, matcher, Q&A & localStorage
├── assets/
│   ├── hero.jpg
│   ├── farmer.jpg
│   ├── artisan.jpg
│   └── microbiz.jpg
├── .gitignore
└── README.md
```

## Running Locally

No build step or external packages are required—this is a pure HTML/CSS/JS static site.

```bash
# Option 1: Open index.html directly in your browser

# Option 2: Run a local HTTP server
python3 -m http.server 8000
# Visit http://localhost:8000
```

## Deploying to GitHub Pages

1. Push all files to a GitHub repository.
2. Go to **Settings → Pages**.
3. Under **Build and deployment**, select **Deploy from a branch**, choose `main` and `/ (root)`, and click **Save**.

## Disclaimer

Scheme rates, subsidy tiers, and portfolio slippage projections are illustrative demonstration parameters modeled on public Indian schemes (KCC, PMFBY, PMEGP, PM Vishwakarma, Mudra, SHG-Bank Linkage). Verify actual eligibility with participating financial institutions.
