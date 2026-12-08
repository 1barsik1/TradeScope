# TradeScope 0.5.3

Browser-based charting workspace for manual technical analysis. No broker execution, automated trading, Buy/Sell signals or copy trading.

## Included
- Binance Spot USDT symbol catalog via public REST API.
- Historical OHLCV candles and live kline WebSocket stream.
- Candlestick and volume charts, timeframe selection, symbol search.
- Horizontal levels and Fibonacci retracement, drawing Undo/Redo.
- In-app diagnostics for Binance REST, symbol catalog and WebSocket.
- Installable PWA shell and local Service Worker cache.

## Data scope and limitations
- Current data adapter supports Binance Spot USDT pairs only.
- NASDAQ/NYSE, TASE, Forex, indices and exchange futures are not connected.
- LIVE is displayed only after WebSocket handshake.
- Binance public endpoints may be restricted by region/network.
- Drawings are local to the browser; cloud sync is not implemented.
- The chart library is loaded from a CDN and requires internet access.

## Run locally
Serve this folder over localhost or HTTPS. For example:
`python -m http.server 8000`, then open `http://localhost:8000`.

Use **Проверить Binance** inside the app to test REST and WebSocket from the browser's network.

## GitHub Pages
The repository includes a workflow that publishes the root directory to GitHub Pages on every push to `main`. Enable Pages in repository Settings → Pages and select **GitHub Actions** as the build and deployment source if it is not already enabled.
