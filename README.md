# Crypto Insights Dashboard

A responsive React + Vite dashboard prepared from `Crypto_Dashboard1.xlsx`.

## Included views
1. Time-based Top 10 by 24h volume (visible from 9:00 AM inclusive until 5:00 PM local browser time).
2. Coin comparison (select any two coins).
3. Top 5 liquidity share (price-range filter).
4. Current vs previous 1-hour price (price-range filter).
5. Historical price insights for coins priced $0–$5.
6. Low-budget investment insights (price-range filter and stablecoin/tokenised asset exclusion).

## Data
The app uses a JSON snapshot exported from the workbook's `Clean_Data`, `Data_200`, and `T6_Data` sheets. To refresh it after changing the workbook, regenerate `src/data/cryptoData.json` from those sheets.

The site does not execute Excel VBA, formulas, or native Excel slicers. Their dashboard behavior is implemented in React. The data is a static workbook snapshot, not a live crypto price feed.

## Run locally
Install Node.js (LTS), then:

```bash
npm install
npm run dev
```

## Build
```bash
npm run build
```

## Deploy to Vercel
1. Upload this project folder to a new GitHub repository.
2. In Vercel, choose **Add New → Project** and import that repository.
3. Framework preset: **Vite** (Vercel usually detects it).
4. Build command: `npm run build`
5. Output directory: `dist`
6. Select **Deploy**.

No environment variables or backend database are required.
