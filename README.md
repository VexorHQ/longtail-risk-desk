# LongTail Risk Desk

Position sizing for Solana long-tail assets, built during Long Tail
(Superteam × CoinGecko, 1–15 Dec 2026), Trading & Financial Markets track.

Traders size by conviction and discover liquidity at exit. This desk sizes
by liquidity first: a live Solana-ecosystem screener feeds a position sizer
that states every denominator — risk as % of equity, stop as % price move,
position as % of 24h volume — before any trade is placed.

**Live app:** https://vexorhq.github.io/longtail-risk-desk/
**Demo video (56s):** [docs/demo.mp4](docs/demo.mp4)

![Desktop](docs/screenshot-desktop.png)
![Sizer](docs/screenshot-sizer.png)
![Mobile](docs/screenshot-mobile.png)

## Run it

No build step, no dependencies. Open `index.html`, or serve the folder:

```bash
python3 -m http.server 8000
# visit http://localhost:8000
```

Optional: paste a CoinGecko Analyst API key into the UI to raise rate
limits. The key stays in your browser tab and is never committed.
See `.env.example` (no real keys).

## How Coingecko API is used

Data by Coingecko API. On load, the app calls
`GET /api/v3/coins/markets?category=solana-ecosystem&order=volume_desc&per_page=50&sparkline=true&price_change_percentage=24h,7d`
and drives everything from the response:

- Screener rows: price, 24h and 7d change, 7d sparkline.
- Liquidity label per asset: 24h volume ÷ market cap
  (thin < 3%, workable 3–10%, deep > 10%). Stablecoins are excluded.
- The sizer uses the selected asset's live price and 24h volume, and warns
  when a position exceeds 1% of daily volume.
- If the live call fails (rate limit, offline), clearly labelled demo rows
  are shown instead — never passed off as live data.

Attribution "Data by Coingecko API" appears wherever market data is shown.

## How Solana is used

- The screener covers the Solana ecosystem category specifically.
- Connect Solana wallet (Phantom / Solflare via `window.solana`) is
  read-only: it reads the public key and SOL balance from a public Solana
  RPC endpoint (`getBalance`). Nothing is signed or sent.

## The sizing math

```
size = equity × risk% ÷ (stop% + fees/slippage%)
```

Worked example: equity $2,500, risk 1.5% of equity, stop 6% price move,
0.3% fees → size $595.24; a stop-out loses ≈ $37.50 = 1.50% of equity.
A max-position cap (% of equity) can bind first, and the UI says so when
it does. Decisions can be logged (browser-local) and exported as JSON.

Sizing math only — not financial advice, and no profit is promised.
