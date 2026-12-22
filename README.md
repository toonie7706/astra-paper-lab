# ASTRA PAPER LAB

A mobile-first, installable PWA prototype for rule-based paper trading.

## Run locally
Serve this directory over HTTPS or localhost (service workers require a secure context). For example:

```bash
python3 -m http.server 8000
```

Then open `http://localhost:8000`.

## Deploy free
Upload the contents of this folder to a GitHub repository and enable GitHub Pages, or import the repository into Cloudflare Pages. Open the HTTPS deployment on iPhone Safari and choose Share → Add to Home Screen.

## Current prototype scope
- User-selected initial virtual USD balance before initialisation.
- Local persistence, portfolio equity, cash, paper positions and trade log.
- Public Binance hourly candles for BTC/ETH and Yahoo Finance chart endpoint attempt for stocks.
- Eight transparent rule-based signal modules and basic risk sizing.
- Simulated execution only; no brokerage integration or real orders.

## Data limitations
Browser CORS and upstream API policies may prevent Yahoo Finance requests from working on some deployments. The UI marks unavailable feeds rather than fabricating prices. A production release should route stock quotes through a small server-side proxy with provider terms/API limits respected. This prototype has no authentication or cloud sync; data stays in the browser's local storage.
