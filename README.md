# ASTRA PAPER LAB — OFFLINE

Completely self-contained **synthetic** paper-trading simulator. The runtime does not fetch from the internet, call external APIs, load web fonts, or contact a server. All assets, prices, history, company profiles, news and provider observations are fictional and generated in the app.

## Features

- 18 fictional assets across technology, industry, consumer, health, energy, finance and materials.
- Each asset's quote currency is explicitly AUD (A$); account currency is also AUD. No FX conversion is used.
- Adjustable starting virtual balance.
- Simulation clock at 1×, 10×, 60×, 240× and 1,440×.
- Independent price update intervals of 1, 5, 15, 30 or 60 seconds, and an independent AI-analysis interval measured in simulated time.
- Mixed, bull, bear, sideways, crash and high-volatility market regimes.
- Synthetic price history, selected-asset chart and portfolio equity curve.
- Five simulated data providers with small price differences, stale observations, outages, rate-limit events and injected outliers.
- Median price consensus with MAD outlier filtering; consensus requires at least three fresh comparable observations.
- Eight original strategy agents, synthetic news influence, company-specific profile drivers and risk management.
- Manual and automated paper trading, maximum three positions, 0.5% equity risk per trade, 20% maximum allocation per asset, 2× ATR stop distance, 2:1 target, fees and slippage.
- Trade history, total return, win rate, maximum drawdown, profit factor, prediction accuracy and news-driven prediction accuracy when enough outcomes have matured.
- Generated fictional news articles, automatic research-memory notes, manual notes and simulated follow-up reminders.
- Local storage persistence and a PWA offline shell.
- Responsive layout for phone and desktop.

## Run

No API key, backend, package installation or internet connection is needed.

- Easiest: open `index.html` in a modern browser that permits local JavaScript and local storage.
- For PWA installation and service-worker offline caching, serve this folder from localhost or an HTTPS static host. A simple local server is enough:

  ```bash
  python -m http.server 8080
  ```

  Then open `http://localhost:8080`.

After the files have been downloaded and loaded once, all simulator features run locally. The static PWA service worker caches the app shell. iOS installation generally requires a supported browser context and a secure origin; the simulator itself does not need network access after it is available on-device.

## Currency display

All values are AUD (A$): starting balance, cash, portfolio value, positions, prices, fees, trade history, P/L, charts and performance. The fictional instrument rows and asset selector also say `quote AUD`. There are no foreign-currency instruments in this synthetic version.

## Model caveats

This is a transparent rules-based simulator, not a general-purpose language model. Its news articles and company profiles are scenario data, not real facts. The strategy engine uses price-derived indicators plus the direction label attached to synthetic events. It does not learn a real market distribution or prove that any strategy works outside this simulation. Performance statistics describe only the local synthetic run.

## Persistence and privacy

Portfolio, generated market state, news, memories and reminders are stored in browser local storage on the current device. Clearing browser storage or resetting the app deletes that run. No data is transmitted by this app.

## Files

- `index.html` — application structure.
- `style.css` — responsive visual design.
- `app.js` — synthetic markets, providers, news, trading and metrics.
- `sw.js` — offline app-shell cache.
- `manifest.webmanifest` — PWA metadata.
