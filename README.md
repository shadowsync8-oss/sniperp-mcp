<p align="center"><img src="assets/banner.png" alt="SNIPERP MCP server" width="100%"></p>

SNIPERP is a market data terminal for crypto perpetual futures, made for short-term trading on 1–5 minute charts. This is its MCP server: it connects your own AI (Claude, ChatGPT, Codex, Gemini or any MCP client) to the terminal.

The AI reads live data from Binance, Bybit, OKX, Bitget, Hyperliquid, MEXC and Gate, checks ideas against the past, and draws on your chart when you ask. It cannot place orders.

```
https://sniperp.com/mcp
```

[Terminal](https://sniperp.com/) · [Connect](docs/connect.md) · [Tools](docs/tools.md) · [Examples](docs/examples.md)

## Connect

| Your AI | How |
|---|---|
| **Claude** (web, desktop) | Customize → Connectors → Add custom connector, paste the address, sign in with Google |
| **Claude Code** | `claude mcp add --transport http sniperp https://sniperp.com/mcp`, then `/mcp` to sign in |
| **Codex** | `codex mcp add sniperp --url https://sniperp.com/mcp`, then `codex mcp login sniperp` |
| **ChatGPT, Gemini, Cursor, VS Code, others** | [docs/connect.md](docs/connect.md) |

The connection is part of Pro beta, which opens with a Google sign-in. Use the same Google account as on sniperp.com, so that the AI sees your chart, watchlist and settings.

## What it does

**Checks an idea.** "A large sale comes and the price holds, so it should rise." It finds every such place on the 45 busiest coins and compares what followed with any other moment.

![Every large sale on the chart, with a thread to how many coins rose at the same time](assets/idea.png)

Here there were 1,543 such places in 10 days. The price went up first after 51% of them, and after 50% of all moments. So this one has no edge, and it says so. What set them apart was the rest of the market: when the price held, more of the other coins were rising in the same five minutes.

**Draws what a candle chart does not show.** Each drawing is made on your own chart for the question you asked.

![Six drawings on the chart: levels around the price, coins that move together, busy hours, where volume changed hands, and the order book over six hours](assets/drawings.png)

From the top left: the levels around the price, by how long it usually takes to reach them (two moments of the same chart), which coins move together, when in the day a coin is busy, where most of the volume changed hands, and how much stands in the way up and down. The labels here are in Hungarian. On an English page they are in English.

**Follows the money.** Which exchange the volume came from, and whether it was bought or sold. Every thread is the same sum.

![BTC volume of four hours, running from the candles to the exchanges and on to bought or sold](assets/whose.png)

It also opens candles to show the order book inside them, compares the cost of a trade across the exchanges, reads market structure on any timeframe, follows liquidations, funding and open interest, and sets alerts that fire with the page closed. The full list is in [docs/tools.md](docs/tools.md).

## Things to ask

- What happened inside the last three candles?
- Does it mean anything when a new low is taken out and the candle closes back above it?
- Which PRIME markets are the cheapest to trade right now, relative to ATR?
- Check this trade before I take it: long HYPE, $5,000, stop 1% below.
- Every 15 minutes, tell me only about markets turning PRIME and big liquidations.

"This" and "here" work too: mark a candle on the chart with *Mark for AI*, then ask. More in [docs/examples.md](docs/examples.md).

## Limits

- It places no orders and has no access to your exchange accounts.
- It has no AI of its own. Your assistant runs under your own subscription.
- Drawing, and checking ideas, need a SNIPERP page open in a browser on your computer. The market data tools do not.
- The past of the order book is SNIPERP's own recording. It goes back days to weeks, not years.
- It describes data. It is not financial advice.

## About this repository

It holds the documentation of the MCP server, and it is the place for bug reports and ideas: [open an issue](../../issues/new/choose). SNIPERP itself is not open source.

[Privacy](https://sniperp.com/privacy) · support@sniperp.com
