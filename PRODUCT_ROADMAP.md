# TradeScope — Product Brief & Roadmap

Last updated: 2026-12-08

This document is the durable source of truth for the product direction, requirements, and implementation priorities. Preserve existing user requirements when changing the codebase. Do not remove a feature or simplify the product without an explicit decision.

## Product vision

Build a free, browser-based charting and technical-analysis terminal inspired by the usability of TradingView, with a strong drawing engine, reliable chart navigation, clear risk/reward planning, and useful market data. The product is an analysis terminal, not a broker: no order execution or claims of trading signals.

## Core product principles

- Free to use; avoid paid dependencies and subscriptions where practical.
- Minimize setup and manual work for the user.
- Reliable chart interaction comes before adding more features.
- Preserve existing capabilities while improving architecture.
- Be transparent about data sources, limitations, and approximations.
- Work incrementally: small commits, validate each change, keep the deployed app usable.

## Current baseline

- Lightweight Charts-based single-chart web terminal.
- Binance public spot OHLCV data and WebSocket updates.
- Symbol/timeframe selection, favorites, chart types, historical candle loading.
- EMA 20/50/200, SMA 20, VWAP, RSI, MACD.
- Drawing tools: trend line, ray, horizontal/vertical lines, Fibonacci, fixed-range volume profile, Long and Short position.
- Drawing selection/movement, undo/redo, duplication, lock, import/export, keyboard shortcuts and Shift angle snapping.
- Local browser persistence for settings, favorites, and drawings.
- GitHub Pages deployment.

## User requirements to preserve

1. A polished, responsive terminal that works on desktop and mobile.
2. Free charting and technical analysis, with the goal of approaching TradingView's useful chart workflow.
3. Smooth chart navigation: vertical price scale must not jump, freeze, or be forcibly locked; AutoScale should behave predictably.
4. Historical candles should load progressively when scrolling left, with a reliable manual load-more option and no unwanted viewport jump.
5. Drawing engine must feel professional: create by click/drag, preview while drawing, select, hover, move whole objects, drag individual anchors, delete, lock, duplicate, undo/redo, persist, import/export.
6. Preserve Ctrl/Cmd-based copy/duplicate workflows and Shift angle snapping for trend lines. Add conventional Ctrl/Cmd+C, Ctrl/Cmd+V, Ctrl/Cmd+D behavior where appropriate.
7. Long/Short position tool should have independently editable Entry, Stop Loss, and Take Profit levels; clearly show absolute prices, percentage gain/loss, and Risk:Reward in an unambiguous format such as Risk 1 : Reward 2.0 (2R). No real orders are placed.
8. Fixed Range Volume Profile must work reliably: user selects a time range, profile is calculated only from candles in that range, profile moves/resizes with its anchors, and it shows up/down volume estimates, POC, and 70% Value Area.
9. Indicators and chart settings should remain usable and persistent.
10. Keep the interface clear, fast, and understandable; avoid misleading labels or overstating market-data precision.

## Roadmap (priority order)

### P0 — Reliability and bug fixes
- Verify Fixed Range Volume Profile creation using both drag and click-click interactions.
- Verify profile visibility, anchor hit-testing, movement, resizing, recalculation, undo/redo, symbol persistence, and redraw after history loading.
- Verify price-scale AutoScale and manual zoom/pan behavior.
- Verify historical pagination does not shift the visible candles unexpectedly.
- Check keyboard shortcuts, pointer capture, touch behavior, and browser cache invalidation.
- Add automated syntax/build checks where feasible; inspect GitHub Actions after each change.

### P1 — Professional drawing engine
- Move toward a consistent object model with stable IDs, points[], style, selection/hover state, and robust hit-testing.
- Keep drawing interactions isolated from chart pan/zoom only while an object is being created or dragged.
- Add clear handles for all editable points.
- Preserve existing shortcuts, snapping, local persistence, import/export, and history.
- Long/Short: explicit Entry / Target / Stop handles and labels, price and percentage readouts, risk/reward ratio.

### P2 — Volume Profile
- Keep fixed-range selection intuitive and dependable.
- Use candle-range overlap to distribute each candle's OHLCV volume across price bins; classify estimates by candle direction.
- Display POC and 70% Value Area.
- Recompute on anchor changes and keep the profile aligned with its selected time range.
- Clearly label the calculation as candle-based OHLCV approximation, not true trade/tick-level volume-at-price.

### P3 — Charting workflow
- Consider multi-chart layouts (1 / 2 / 4) after core reliability is established.
- Improve watchlist and symbol catalog.
- Add more data sources only when their coverage and limitations can be stated accurately.
- US equities integration, if added, must clearly identify the provider/feed (for example, IEX is not the full consolidated US tape).
- Forex, indices, futures, and TASE data require appropriate reliable sources; do not imply availability until connected.

### P4 — Product quality
- Responsive mobile/touch drawing.
- Accessible labels and keyboard navigation.
- Performance with long histories and many drawing objects.
- Clear status/diagnostics for data connection and feed limitations.
- Documentation and release notes for user-visible changes.

## Competitor research notes

A separate TradeScope implementation was reviewed as a reference, not as code to copy wholesale. Useful patterns observed:
- Stable drawing IDs and points[] model.
- Separate pointer interaction layer, hit-testing, handle positioning, hover/selection, and rendering.
- Long/Short positions with three independently editable price levels.
- Volume Profile with directional candle-volume estimates, POC, and 70% Value Area.
- Multiple chart layouts.
- Explicit data-feed labeling.

Adapt these ideas to our codebase without blindly replacing it or losing our existing functionality.

## Engineering rules

- Inspect current code and relevant competitor implementation before major changes.
- Make small, focused commits.
- Never claim browser-level visual testing unless it was actually performed.
- Check the exact GitHub Actions run for the latest commit; a cancelled or queued run is not a successful validation.
- After changing cached app assets, bump the service-worker cache key.
- Do not silently remove requirements or previously implemented features.
- Keep this document updated when priorities or scope change.
