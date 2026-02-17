# CLAUDE.md — Dexscreener Monitor

## Project Overview

Dexscreener-monitor is a tool for monitoring cryptocurrency token activity on decentralized exchanges (DEXes) using the [DexScreener API](https://docs.dexscreener.com/api/reference). It tracks token prices, liquidity, volume, and new pair listings across multiple blockchains.

## Project Status

This project is in its initial setup phase. The repository is being built from scratch.

## Tech Stack

- **Runtime**: Node.js (recommended: v18+)
- **Language**: TypeScript
- **API**: DexScreener public REST API (no API key required)
- **Base URL**: `https://api.dexscreener.com`

## DexScreener API Endpoints

| Endpoint | Description |
|---|---|
| `GET /latest/dex/search?q={query}` | Search pairs by token name/symbol/address |
| `GET /latest/dex/pairs/{chainId}/{pairId}` | Get pair by chain and pair address |
| `GET /token-pairs/v1/{chainId}/{tokenAddress}` | Get pairs for a token (up to 30 addresses, comma-separated) |
| `GET /orders/v1/{chainId}/{tokenAddress}` | Get orders for a token |

Key response fields: `priceUsd`, `priceNative`, `volume`, `liquidity`, `txns`, `fdv`, `marketCap`, `pairCreatedAt`, `priceChange`, `baseToken`, `quoteToken`.

## Project Structure (Target)

```
Dexscreener-monitor/
├── CLAUDE.md              # This file
├── README.md              # User-facing documentation
├── package.json           # Dependencies and scripts
├── tsconfig.json          # TypeScript configuration
├── .env.example           # Environment variable template
├── .gitignore             # Git ignore rules
├── src/
│   ├── index.ts           # Entry point
│   ├── api/               # DexScreener API client
│   ├── monitor/           # Monitoring logic (polling, alerts)
│   ├── config/            # Configuration and env parsing
│   ├── types/             # TypeScript type definitions
│   └── utils/             # Shared utilities
└── tests/                 # Test files
```

## Development Commands

```bash
npm install          # Install dependencies
npm run build        # Compile TypeScript
npm run dev          # Run in development mode (ts-node or tsx)
npm start            # Run compiled output
npm test             # Run tests
npm run lint         # Lint with ESLint
```

## Code Conventions

- Use **TypeScript strict mode** (`"strict": true` in tsconfig.json)
- Use **ES modules** (`"type": "module"` in package.json)
- Prefer `const` over `let`; never use `var`
- Use async/await over raw Promises
- Name files in kebab-case (e.g., `token-monitor.ts`)
- Name types/interfaces in PascalCase, variables/functions in camelCase
- Handle API errors explicitly — DexScreener has rate limits; implement exponential backoff
- Keep API response types aligned with the actual DexScreener API schema
- No API key is required for DexScreener, but respect rate limits

## Environment Variables

Expected `.env` variables (create from `.env.example`):

| Variable | Description | Required |
|---|---|---|
| `MONITOR_INTERVAL_MS` | Polling interval in milliseconds | No (default: 30000) |
| `CHAIN_IDS` | Comma-separated chain IDs to monitor (e.g., `solana,ethereum`) | No |
| `TELEGRAM_BOT_TOKEN` | Telegram bot token for alerts | No |
| `TELEGRAM_CHAT_ID` | Telegram chat ID for alerts | No |
| `DISCORD_WEBHOOK_URL` | Discord webhook for alerts | No |
| `MIN_LIQUIDITY_USD` | Minimum liquidity filter | No |
| `MIN_VOLUME_USD` | Minimum volume filter | No |

## Architecture Notes

- **Polling-based**: The monitor polls DexScreener endpoints at configurable intervals
- **Stateless**: Each poll cycle is independent; no database required for basic operation
- **Extensible alerts**: Notification channels (Telegram, Discord, console) should be pluggable
- **Rate-limit aware**: The API client must handle HTTP 429 responses with backoff

## Guidelines for AI Assistants

1. **Read before editing** — always read existing files before proposing changes
2. **Keep it simple** — avoid over-engineering; this is a monitoring tool, not a trading platform
3. **Type safety** — use proper TypeScript types for all API responses; avoid `any`
4. **No secrets in code** — all credentials go in `.env`, never committed
5. **Error handling at boundaries** — validate API responses, handle network failures gracefully
6. **Minimal dependencies** — prefer built-in `fetch` (Node 18+) over axios; keep the dependency tree small
7. **Test API integration** — mock DexScreener responses in tests, don't call the real API in CI
