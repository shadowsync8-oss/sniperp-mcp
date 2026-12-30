<p align="center"><a href="https://sniperp.com/"><img src="assets/banner.png" alt="SNIPERP, market data terminal for 7 perp exchanges" width="100%"></a></p>

<p align="center">
  <img src="assets/badges/exchanges.svg" alt="7 exchanges">
  <a href="docs/tools.md"><img src="assets/badges/tools.svg" alt="37 MCP tools"></a>
  <img src="assets/badges/languages.svg" alt="11 languages">
  <img src="assets/badges/orders.svg" alt="Places orders: never">
  <img src="assets/badges/price.svg" alt="Free beta">
</p>

<p align="center">
  <a href="https://sniperp.com/"><img src="assets/badges/open.svg" alt="Open the terminal"></a>
  <a href="https://cursor.com/en/install-mcp?name=sniperp&config=eyJ1cmwiOiJodHRwczovL3NuaXBlcnAuY29tL21jcCJ9"><img src="assets/badges/cursor.svg" alt="Add to Cursor"></a>
  <a href="https://vscode.dev/redirect/mcp/install?name=sniperp&config=%7B%22type%22%3A%22http%22%2C%22url%22%3A%22https%3A%2F%2Fsniperp.com%2Fmcp%22%7D"><img src="assets/badges/vscode.svg" alt="Add to VS Code"></a>
</p>

SNIPERP is a market data terminal for crypto perpetual futures, made for short-term trading on 1–5 minute charts. It reads Binance, Bybit, OKX, Bitget, Hyperliquid, MEXC and Gate live.

You can connect the AI you already use. Ask in your own words, and the answer is drawn on your chart.

![A question is typed to Claude beside the chart, SNIPERP draws how much rests in the order book up and down, and Claude answers](assets/demo.webp)

<sub>Demo, shortened. The drawing and its figures are live data: HYPE on Binance, 30 December 2026.</sub>

## The drawings

Each one is made for the question asked, on your own chart, from data the candles do not show.

![Six drawings: what is within reach, where volume changed hands, which coins move together, when the coin is busy, where the money is, and what rests in the order book](assets/drawings.png)

<table>
<tr>
<td width="50%" valign="top"><b>What is within reach?</b><br>Walls, turns and gaps around the price. The rings are how far it gets within 15 minutes, an hour, four hours and a day.</td>
<td width="50%" valign="top"><b>Where did it change hands?</b><br>The bright line holds half of everything that was traded.</td>
</tr>
<tr>
<td width="50%" valign="top"><b>Who moves with whom?</b><br>Each coin is joined to the one it follows most closely.</td>
<td width="50%" valign="top"><b>When is it busy?</b><br>Fourteen days, one ring each, against the usual volume of the day.</td>
</tr>
<tr>
<td width="50%" valign="top"><b>Where is the money now?</b><br>The market by the last hour's volume. Coins that move together lie side by side.</td>
<td width="50%" valign="top"><b>How much stands in the way?</b><br>The order book of the last six hours, up and down from the price.</td>
</tr>
</table>

### An idea, checked

"A large sale comes and the price holds, so it should go up." Every such place is looked up on the busiest coins and set against any other moment.

![Every large sale on the BTC chart, each with a thread to how many coins rose in the same five minutes](assets/idea.png)

The price went up first in 605 of 1,203 cases. That is 50%, the same as after any moment, so the idea has no edge, and the drawing says so. What did set these places apart was the rest of the market: more of the other coins were rising at the same time.

### Whose money it was

Four hours of BTC, from the candles to the exchanges and on to bought or sold. Every thread is the same sum.

![Threads from the BTC candles to seven exchanges and on to bought or sold](assets/whose.png)

Takers bought 73.7 M$ more than they sold. Most of the buying was on Binance, while OKX was selling.

## What you can ask

- What happened inside the last three candles?
- Does it mean anything when a new low is taken out and the candle closes back above it?
- Which exchange is the cheapest for $20,000 of SOL, in and out?
- Check this trade before I take it: long HYPE, $5,000, stop 1% below.
- Every 15 minutes, tell me only about large liquidations and coins that just started moving.

"This" and "here" work too: mark a candle with *Mark for AI*, then ask. More in [docs/examples.md](docs/examples.md).

## Connect your AI

SNIPERP has no AI of its own. Yours connects through MCP, under your own subscription:

```
https://sniperp.com/mcp
```

<details open>
<summary><b>Claude</b></summary>
<br>

On the web and in the desktop app: Customize → Connectors → Add custom connector. Paste the address, then sign in with Google.

</details>

<details>
<summary><b>Claude Code</b></summary>

```bash
claude mcp add --transport http sniperp https://sniperp.com/mcp
```

Then type `/mcp` inside Claude Code to sign in.

</details>

<details>
<summary><b>Codex</b></summary>

```bash
codex mcp add sniperp --url https://sniperp.com/mcp
codex mcp login sniperp
```

</details>

<details>
<summary><b>ChatGPT</b></summary>
<br>

On the web: Plugins → + → Add custom MCP server. Paste the address, then Create as a plugin. Install the plugin and sign in with Google.

</details>

<details>
<summary><b>Gemini, Antigravity, Cursor, VS Code and others</b></summary>
<br>

See [docs/connect.md](docs/connect.md). Any client that speaks MCP over Streamable HTTP works, with OAuth or with a personal key.

</details>

Use the same Google account as on sniperp.com, so that the AI sees your chart. It can also read the market, compare costs, follow funding and liquidations, and set alerts: [all 37 tools](docs/tools.md).

## The rest of the terminal

![The order flow view: order book ladder, footprint candles, volume profile and tape of one coin](assets/flow.png)

The order flow view puts the order book, the footprint, the volume profile and the tape of one coin on one screen. Beside it there are:

- every live perp market of the seven exchanges in one list, ranked by what a trade costs against how much the coin moves
- the chart, with a library of 700 indicators, and a heatmap of the order book
- replay of any past moment, with paper trades
- alerts on price and flow, on the page or through Telegram, Discord or a webhook

The market list and the chart are free without an account. The order flow view, replay and connecting an AI are part of Pro beta, which opens with a Google sign-in.

## Limits

- It places no orders and has no access to your exchange accounts.
- The drawings need a SNIPERP page open in a browser on your computer. The market data tools do not.
- The past of the order book is SNIPERP's own recording. It goes back days to weeks, not years.
- It describes data. It is not financial advice.

## About this repository

This is the public page of SNIPERP, with the documentation of its MCP server. It is also the place for [bug reports and ideas](../../issues/new/choose). The terminal itself is not open source.

[sniperp.com](https://sniperp.com/) · [Privacy](https://sniperp.com/privacy) · support@sniperp.com
