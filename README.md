# DSE Stock Watch

Simple daily stock update for 6 Dhaka Stock Exchange stocks, made for everyone — including non-technical and older readers. Big text, Bangla + English, green = up, red = down.

**Live page:** https://nazsakib.github.io/dse-stock-tracker/ (after GitHub Pages is switched on)

## Stocks tracked

| Ticker | Company | Sector |
|---|---|---|
| BRACBANK | BRAC Bank | Bank |
| BXPHARMA | Beximco Pharmaceuticals | Pharmaceuticals |
| JAMUNABANK | Jamuna Bank | Bank |
| GP | Grameenphone | Telecommunication |
| SQURPHARMA | Square Pharmaceuticals | Pharmaceuticals |
| LHB | LafargeHolcim Bangladesh | Cement |

## What the page shows

- Today's closing price and whether it went up or down
- How the price changed in the **last 7 days, 1 month and 3 months** (bars)
- **Next 1 month / next 3 months**: a low–usual–high price range for each stock, worked out from its support and resistance levels (the prices where it has turned before)
- The DSEX index and the two investment plans (Plan A balanced, Plan B Shariah-leaning) with their daily value

## How it works

- `index.html` — the page. It loads `data.json` and draws everything. No build step.
- `data.json` — all the numbers. Updated every trading day after the market closes (about 5:30 PM Dhaka time) by the daily watch.
- Prices come from Dhaka Stock Exchange closes via AnalystBro, cross-checked on the DSE site / Assetick / StockNama.

## "What may happen next" — read this first

The 1-month and 3-month ranges are **estimates from past prices, not a promise**. Prices can go outside the range. This page is information only, not investment advice. Never invest money you need soon.

## Setup (for the owner)

1. Create a public repo named `dse-stock-tracker` and push these files to `main`.
2. Settings → Pages → Build and deployment → Deploy from a branch → Branch `main`, folder `/ (root)` → Save.
3. The page goes live at https://nazsakib.github.io/dse-stock-tracker/ within a few minutes.
