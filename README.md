# AGNT

AGNT is an agent-native MCP server and web interface for DeFi, prediction markets, and trading automation.

It lets MCP-compatible clients such as Claude, ChatGPT, Codex, Cursor, and other agents use tools for wallet balances, swaps, bridges, Tempo stablecoin actions, Polymarket, Hyperliquid, token safety checks, market data, and automations.

## What Is Included

- `src/mcp` - MCP server, tools, wallet storage, automations, trading integrations
- `src/client` - Vite/React frontend
- `src/server` - local web/API proxy server
- `public` - static assets and agent card
- `bin` - CLI entrypoint

This repository intentionally excludes local secrets and generated runtime data:

- `.env`
- `.agnt`
- `node_modules`
- `dist`
- `docs`
- local logs

## Requirements

- Node.js 20+
- npm

## Install

```bash
npm install
```

## Run Locally

Run the frontend, local server, and MCP server together:

```bash
npm run dev
```

Default local URLs:

- Frontend: `http://localhost:5173`
- MCP HTTP: `http://localhost:3001/mcp`
- Legacy SSE: `http://localhost:3001/sse`
- Health: `http://localhost:3001/health`
- Pricing: `http://localhost:3001/pricing`

Run only the MCP server:

```bash
npm run mcp:serve
```

Run the stdio MCP server:

```bash
npm run mcp
```

## Environment Variables

The project can run locally without paid access keys in hackathon/free mode, but production deployments should set a stable passphrase:

```env
NODE_ENV=production
AGNT_PASSPHRASE=replace-with-a-long-random-secret
```

Useful optional variables:

```env
AGNT_POLYGON_RPC_URL=
DUNE_API_KEY=
TWITTERAPI_IO_KEY=
```

For persistent hosted state, point encrypted stores at persistent disk paths:

```env
AGNT_WALLET_PATH=/data/wallets.enc
AGNT_WALLET_VAULT_PATH=/data/wallet-vault.enc
AGNT_MEMORY_PATH=/data/memory.enc
AGNT_AUTOMATIONS_PATH=/data/automations.enc
AGNT_ACTIVITY_LOG_PATH=/data/activity-log.enc
AGNT_ACCESS_STORE_PATH=/data/access.enc
AGNT_PAYMENTS_PATH=/data/payments.enc
AGNT_LIMITS_PATH=/data/spending-limits.json
AGNT_LEDGER_PATH=/data/spend-ledger.json
```

## Build

```bash
npm run build
```

The frontend build output is written to:

```text
dist/client
```

## MCP Client URLs

For hosted or local MCP clients:

```text
Streamable HTTP: /mcp
Legacy SSE:      /sse
Agent card:      /agent-card
```

Example local MCP URL:

```text
http://localhost:3001/mcp
```

## Safety Notes

- Do not commit `.env`.
- Do not commit `.agnt` wallet stores.
- Live transaction tools use the active AGNT wallet only.
- Normal swaps should use the hardened `jumper` aggregator route.
- Direct Uniswap/Pancake live swap execution is disabled until quoter-backed minimum received and gas-aware routing are implemented.

