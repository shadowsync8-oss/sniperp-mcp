# Connect your AI

Address: `https://sniperp.com/mcp`

- Protocol: MCP over Streamable HTTP
- Sign-in: OAuth 2.1 with a Google account, or a personal key sent as `Authorization: Bearer snp_...`
- Part of Pro beta, which opens with a Google sign-in

Sign in with the same Google account as on sniperp.com. The AI then sees your chart, watchlist, alerts and settings.

## The short way

For programs such as Codex, Claude Code, Antigravity or Cursor: open the AI panel on [sniperp.com](https://sniperp.com/), pick the program and press **Make the message**. Paste that message into the program's chat. It sets itself up with your personal key and makes a test call, and the panel shows when the connection works.

That message contains your key. Do not post it anywhere else.

## By hand

### Claude (web and desktop)

Customize → Connectors → Add custom connector. Paste the address, then sign in with Google.

### Claude Code

```bash
claude mcp add --transport http sniperp https://sniperp.com/mcp
```

Then type `/mcp` inside Claude Code to sign in.

### Codex

In a terminal:

```bash
codex mcp add sniperp --url https://sniperp.com/mcp
codex mcp login sniperp
```

In the desktop app: Settings → MCP servers → Add server → Streamable HTTP. Paste the address, save, restart, then press Authenticate next to the server. The app and the terminal share this setting, so once is enough.

### ChatGPT (web)

Plugins → + → Add custom MCP server. Paste the address, then Create as a plugin. Install the plugin and sign in with Google.

### Gemini

On gemini.google.com: Settings → Connected Apps → Add a custom app. Paste the address, then sign in with Google. For now this is only available in the US, in English.

### Gemini CLI

Needs a work licence or a paid API key. With a personal account use Antigravity instead.

```bash
gemini mcp add --transport http sniperp https://sniperp.com/mcp
```

Then type `/mcp auth sniperp` inside Gemini CLI.

### Antigravity

Plugins → Installed → MCP Servers. In the IDE: … → MCP Servers → Manage MCP Servers → View raw config. Put this into `mcp_config.json`, then refresh:

```json
{
  "mcpServers": {
    "sniperp": {
      "serverUrl": "https://sniperp.com/mcp",
      "headers": { "Authorization": "Bearer snp_..." }
    }
  }
}
```

### Cursor and VS Code

The AI panel on sniperp.com has one-click links for both.

### Any other client, agent or bot

Add `https://sniperp.com/mcp` as a Streamable HTTP server, with OAuth or with the header `Authorization: Bearer snp_...`.

## If it does not work

- **It is connected, but cannot see your chart.** Check that sniperp.com is open and signed in with the same Google account.
- **It was connected, and now it is refused.** Sign in again from your AI. If you use a key, make a new one in the AI panel.
- **Something else.** [Open an issue](../../../issues/new/choose) or write to support@sniperp.com. Leave your key out of both.
