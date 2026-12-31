<p align="center"><a href="https://sniperp.com/"><picture><source media="(prefers-reduced-motion: reduce)" srcset="assets/banner.png"><img src="assets/banner.webp" alt="SNIPERP. A live scalping terminal for crypto perps. Seven exchanges on one screen. Free beta, no sign-up." width="100%"></picture></a></p>

<p align="center">
  <a href="https://sniperp.com/"><picture><source media="(prefers-color-scheme: light)" srcset="assets/badges/open-light.svg"><img src="assets/badges/open-dark.svg" alt="Try it"></picture></a>
  &nbsp;&nbsp;
  <a href="https://t.me/sniperpterminal"><picture><source media="(prefers-color-scheme: light)" srcset="assets/badges/telegram-light.svg"><img src="assets/badges/telegram-dark.svg" alt="Telegram feed"></picture></a>
  &nbsp;&nbsp;
  <a href="https://cursor.com/en/install-mcp?name=sniperp&config=eyJ1cmwiOiJodHRwczovL3NuaXBlcnAuY29tL21jcCJ9"><picture><source media="(prefers-color-scheme: light)" srcset="assets/badges/cursor-light.svg"><img src="assets/badges/cursor-dark.svg" alt="Add to Cursor"></picture></a>
  &nbsp;&nbsp;
  <a href="https://vscode.dev/redirect/mcp/install?name=sniperp&config=%7B%22type%22%3A%22http%22%2C%22url%22%3A%22https%3A%2F%2Fsniperp.com%2Fmcp%22%7D"><picture><source media="(prefers-color-scheme: light)" srcset="assets/badges/vscode-light.svg"><img src="assets/badges/vscode-dark.svg" alt="Add to VS Code"></picture></a>
</p>

<br>

SNIPERP is a market data terminal for crypto perpetual futures, made for short-term trading on 1–5 minute charts. It reads Binance, Bybit, OKX, Bitget, Hyperliquid, MEXC and Gate live.

You can connect the AI you already use. Ask it anything, in your own words, and the answer is drawn on your chart.

<br>

![A question is typed to Claude beside the chart, SNIPERP draws how much rests in the order book up and down, and Claude answers with the size of the sample. Then an earlier moment is brought to the front, and the drawing is enlarged and turned](assets/demo.webp)

<sub>Demo, shortened. The drawing and its figures are live data: HYPE on Binance, 30 December 2026.</sub>

<br>

<h3><picture><source media="(max-width: 700px) and (prefers-color-scheme: light)" srcset="assets/heads/the-drawings-light-small.svg"><source media="(max-width: 700px)" srcset="assets/heads/the-drawings-dark-small.svg"><source media="(prefers-color-scheme: light)" srcset="assets/heads/the-drawings-light.svg"><img src="assets/heads/the-drawings-dark.svg" alt="The drawings"></picture></h3>

Each one is made for the question asked, on your own chart, from data the candles do not show.

<picture><source media="(max-width: 700px)" srcset="assets/drawings-narrow.png"><img src="assets/drawings.png" alt="Six drawings. What is within reach? Walls, turns and gaps around the price. The rings are how far it gets within 15 minutes, an hour, four hours and a day. Where did it change hands? The bright line holds half of everything that was traded. Who moves with whom? Each coin is joined to the one it follows most closely. When is it busy? Fourteen days, one ring each, against the usual volume of the day. Where is the money now? The market by the volume of the last five minutes. Coins that move together lie side by side. How much stands in the way? The order book of the last six hours, up and down from the price. You can turn it, go nearer, and bring any moment to the front." width="100%"></picture>

<h3><picture><source media="(max-width: 700px) and (prefers-color-scheme: light)" srcset="assets/heads/an-idea-checked-light-small.svg"><source media="(max-width: 700px)" srcset="assets/heads/an-idea-checked-dark-small.svg"><source media="(prefers-color-scheme: light)" srcset="assets/heads/an-idea-checked-light.svg"><img src="assets/heads/an-idea-checked-dark.svg" alt="An idea, checked"></picture></h3>

"A large sale comes and the price holds, so it should go up." Every such place is looked up on the busiest coins and set against any other moment.

![Every large sale on the BTC chart, each with a thread to how many coins rose in the same five minutes](assets/idea.png)

The price went up first in 605 of 1,203 cases. That is 50%, the same as after any moment, so the idea has no edge, and the drawing says so. What did set these places apart was the rest of the market: more of the other coins were rising at the same time.

<h3><picture><source media="(max-width: 700px) and (prefers-color-scheme: light)" srcset="assets/heads/whose-money-it-was-light-small.svg"><source media="(max-width: 700px)" srcset="assets/heads/whose-money-it-was-dark-small.svg"><source media="(prefers-color-scheme: light)" srcset="assets/heads/whose-money-it-was-light.svg"><img src="assets/heads/whose-money-it-was-dark.svg" alt="Whose money it was"></picture></h3>

Four hours of BTC, from the candles to the exchanges and on to bought or sold. Every thread is the same sum.

![Threads from the BTC candles to seven exchanges and on to bought or sold](assets/whose.png)

Takers bought 73.7 M$ more than they sold. Most of the buying was on Binance, while OKX was selling.

<br>

<h3><picture><source media="(max-width: 700px) and (prefers-color-scheme: light)" srcset="assets/heads/connect-your-ai-light-small.svg"><source media="(max-width: 700px)" srcset="assets/heads/connect-your-ai-dark-small.svg"><source media="(prefers-color-scheme: light)" srcset="assets/heads/connect-your-ai-light.svg"><img src="assets/heads/connect-your-ai-dark.svg" alt="Connect your AI"></picture></h3>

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

Use the same Google account as on sniperp.com, so that the AI sees your chart. It can also read the market, compare costs, follow funding and liquidations, and set alerts: [all 40 tools](docs/tools.md), [examples](docs/examples.md).

<br>

<h3><picture><source media="(max-width: 700px) and (prefers-color-scheme: light)" srcset="assets/heads/the-rest-of-the-terminal-light-small.svg"><source media="(max-width: 700px)" srcset="assets/heads/the-rest-of-the-terminal-dark-small.svg"><source media="(prefers-color-scheme: light)" srcset="assets/heads/the-rest-of-the-terminal-light.svg"><img src="assets/heads/the-rest-of-the-terminal-dark.svg" alt="The rest of the terminal"></picture></h3>

![The order flow view: order book ladder, footprint candles, volume profile and tape of one coin](assets/flow.png)

The order flow view puts the order book, the footprint, the volume profile and the tape of one coin on one screen. Beside it there are:

- every live perp market of the seven exchanges in one list, ranked by what a trade costs against how much the coin moves
- the chart, with a library of 700 indicators, and a heatmap of the order book
- replay of any past moment, with paper trades
- alerts on price and flow, on the page or through Telegram, Discord or a webhook

The market list and the chart are free without an account. The order flow view, replay and connecting an AI are part of Pro beta, which opens with a Google sign-in.

<br>

<h3><picture><source media="(max-width: 700px) and (prefers-color-scheme: light)" srcset="assets/heads/limits-light-small.svg"><source media="(max-width: 700px)" srcset="assets/heads/limits-dark-small.svg"><source media="(prefers-color-scheme: light)" srcset="assets/heads/limits-light.svg"><img src="assets/heads/limits-dark.svg" alt="Limits"></picture></h3>

- It places no orders and has no access to your exchange accounts.
- The drawings need a SNIPERP page open in a browser on your computer. The market data tools do not.
- The past of the order book is SNIPERP's own recording. It goes back days to weeks, not years.
- It describes data. It is not financial advice.

<br>

<h3><picture><source media="(max-width: 700px) and (prefers-color-scheme: light)" srcset="assets/heads/about-this-repository-light-small.svg"><source media="(max-width: 700px)" srcset="assets/heads/about-this-repository-dark-small.svg"><source media="(prefers-color-scheme: light)" srcset="assets/heads/about-this-repository-light.svg"><img src="assets/heads/about-this-repository-dark.svg" alt="About this repository"></picture></h3>

This is the public page of SNIPERP, with the documentation of its MCP server. It is also the place for [bug reports and ideas](../../issues/new/choose). The terminal itself is not open source.

[sniperp.com](https://sniperp.com/) · [Telegram](https://t.me/sniperpterminal) · [Privacy](https://sniperp.com/privacy) · support@sniperp.com
