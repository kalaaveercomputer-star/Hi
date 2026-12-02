# KalaaVeer CoinDCX BB Blast – Web/PWA (5M)

## Run locally
Open `index.html` in a modern browser. Depending on browser restrictions, local-file access or CoinDCX CORS may prevent API requests. Recommended: publish with GitHub Pages.

## Publish using GitHub Pages
1. In your GitHub repository, create a folder named `webapp` (or use repository root).
2. Upload **index.html, manifest.json, sw.js, icon.svg** directly into that folder (not nested inside another project folder).
3. Repository → Settings → Pages.
4. Under Build and deployment, choose **Deploy from a branch**, branch `main`, folder `/webapp` (or `/root` if files are at root), Save.
5. Wait for Pages deployment, then open the displayed HTTPS URL in Chrome.
6. Chrome ⋮ → Add to Home screen / Install app.

## Scanner logic
- CoinDCX active USDT Futures instrument list.
- 5-minute candle resolution (`5`), 36-hour candle history.
- Uses only fully closed 5-minute candles.
- Bollinger Bands: SMA 20, population standard deviation, 2 deviations.
- Signal: close crosses above upper band (bullish) or below lower band (bearish), compared with prior closed candle's band.
- Volume multiplier = signal candle volume / average volume of previous 20 closed candles.
- Strict tiers: >10x Yellow; >30x Green; >50x Red (highest tier shown).
- Manual SCAN NOW; no Telegram, no private API key, no trading execution.

## Important
This static browser app calls CoinDCX public endpoints directly. If CoinDCX blocks browser cross-origin (CORS), the scan will show an error. In that case a small hosted proxy/backend is required; a pure static GitHub Pages site cannot bypass CORS. Public API rate limits may also apply. This version has not been live-verified against CoinDCX in the browser.
