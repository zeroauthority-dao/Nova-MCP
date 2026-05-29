# How to Set Up Nova MCP

Nova is a remote (hosted) Model Context Protocol server that exposes Bitcoin and Stacks blockchain intelligence — token prices, wallet lookups, whale tracking, DeFi pools, contract scanning, and more — to any MCP-compatible client. Because it's hosted, there's nothing to install or run locally; you just point your client at the endpoint.

## Endpoint

```
https://nova.zeroauthoritydao.com/mcp
```

Transport: streamable HTTP. Same endpoint works across all clients below.

## Prerequisites

- An MCP-capable client (Claude.ai web/desktop, Claude Code, Cursor, or any MCP client supporting remote HTTP servers).
- Network access to `nova.zeroauthoritydao.com`.
- Auth credentials **only if** your Nova instance requires them (see step 3 in each section). The public read intelligence tools generally don't; write/wallet actions may.

---

## Option A — Claude.ai (web or desktop)

1. Open **Settings → Connectors**.
2. Click **Add custom connector**.
3. Fill in:
   - **Name:** `Nova`
   - **URL:** `https://nova.zeroauthoritydao.com/mcp`
4. Click **Add**, then complete any auth prompt if one appears.
5. In a chat, open the tools menu and toggle **Nova** on. Nova tools (prefixed `nova_`) are now callable.

## Option B — Claude Code (CLI)

Add the server with a single command:

```bash
claude mcp add --transport http nova https://nova.zeroauthoritydao.com/mcp
```

Then verify and, if needed, authenticate:

```bash
claude mcp list      # confirm "nova" is registered
/mcp                 # inside Claude Code: check status / run OAuth if prompted
```

Restart the session if tools don't appear immediately.

## Option C — Cursor / IDEs (JSON config)

Add Nova to your MCP config (e.g. `~/.cursor/mcp.json` or the project `.cursor/mcp.json`):

```json
{
  "mcpServers": {
    "nova": {
      "url": "https://nova.zeroauthoritydao.com/mcp"
    }
  }
}
```

Reload the MCP servers (or restart the IDE). Nova appears in the available tools list.

## Option D — Generic MCP client

Point any remote-capable MCP client at the endpoint using HTTP transport:

```json
{
  "type": "url",
  "url": "https://nova.zeroauthoritydao.com/mcp",
  "name": "nova"
}
```

---

## Verify it works

Ask the client a simple Nova query, e.g.:

- "What's the current STX network status?" → `nova_stx_network`
- "Get the price of <token>." → `nova_token_price`
- "Show the Stacks DeFi market overview." → `nova_market_overview`

A successful tool call confirms the connection.

## Available tools

| Tool | Purpose |
|------|---------|
| `nova_token_price` | Real-time price, market cap, volume, liquidity, holders |
| `nova_token_analytics` | Full token analysis incl. holder distribution |
| `nova_token_holders` | Holder distribution and top wallets |
| `nova_market_overview` | Stacks DeFi dashboard — TVL, 24h volume, activity |
| `nova_defi_pools` | DEX liquidity pools, filter/sort by token or TVL |
| `nova_whale_watch` | Large whale trades across Stacks DEXes |
| `nova_wallet_lookup` | STX balance, holdings, trading P&L for an address |
| `nova_address_activity` | Decoded transaction history for a Stacks address |
| `nova_bitcoin_address` | BTC balance, tx count, Ordinals/inscriptions |
| `nova_bns_resolver` | Resolve a Stacks address to its BNS identity |
| `nova_tx_decoder` | Human-readable breakdown of a Stacks transaction |
| `nova_contract_reader` | Explore a Clarity contract's functions |
| `nova_contract_scanner` | AI security audit of a Clarity contract |
| `nova_stacking_info` | Current PoX stacking cycle data |
| `nova_stx_network` | Live network dashboard — block height, mempool |
| `nova_btc_fees` | Current Bitcoin mempool fee rates |
| `nova_stacks_digest` | Daily Stacks ecosystem digest |
| `nova_stealth_buy` | Anonymous split token purchases via temp wallets |

## Troubleshooting

- **Server not connecting:** confirm the URL is exact (`/mcp` suffix, no trailing slash) and that the client supports remote HTTP MCP servers.
- **Tools not showing:** restart the client/session; ensure the connector is toggled on for the active chat.
- **Auth errors:** re-run the OAuth/credential step for your client; confirm credentials if your Nova instance gates write actions.
- **Testnet:** use the Chronosagora endpoint (`https://chronosagora.com/mcp`) for testnet equivalents.
