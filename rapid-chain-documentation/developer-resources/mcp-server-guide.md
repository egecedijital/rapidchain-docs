---
icon: robot
---

# MCP Server & AI Agent Guide

Rapid Chain provides an official **Model Context Protocol (MCP)** server that enables AI assistants and autonomous agents to query on-chain data, inspect Rapid Explorer, read live DEX and orderbook markets, simulate transactions, and execute policy-controlled Rapid Wallet operations.

## Endpoints & Network Details

| Item | Value |
| :--- | :--- |
| **MCP Endpoint (Read-Only + Key)** | `https://mcp.rapidchain.io/mcp` |
| **MCP Endpoint (OAuth 2.1 Auto-Login)** | `https://mcp.rapidchain.io/mcp/auth` |
| **Health Check** | `https://mcp.rapidchain.io/health` |
| **OAuth 2.1 Resource Metadata** | `https://mcp.rapidchain.io/.well-known/oauth-protected-resource` |
| **Network** | Rapid Chain Mainnet (`Chain ID: 29250`) |
| **Native Currency** | `RAPID` (18 decimals) |
| **Stablecoin** | `USDT` (on-chain symbol `SETUSD`, 18 decimals, `0x6934a22c9734211e4Bf45551c48720CF37623Db2`) |
| **Wallet Settings (Agent Limits)** | `https://wallet.rapidchain.io` (Settings -> AI Ajan / MCP Limitleri) |

---

## Quick Connect

### MCP Client Configuration

Add the following Streamable HTTP server entry to your MCP-compatible client (Claude, Codex, Antigravity, or custom agent frameworks).

**Read-only access (no token required):**

```json
{
  "mcpServers": {
    "rapid-chain": {
      "url": "https://mcp.rapidchain.io/mcp"
    }
  }
}
```

**Recommended — OAuth 2.1 Sign-In with Rapid Wallet (Zero Copy-Paste):**

For AI apps that support MCP OAuth 2.1 (Claude, ChatGPT Connectors, Cursor, VS Code, Antigravity), simply add this single URL:

```text
https://mcp.rapidchain.io/mcp/auth
```

Your AI app will automatically open the **Rapid Wallet** sign-in screen, authenticate with OAuth 2.1 + PKCE (`S256`) + Dynamic Client Registration (`client_secret_post` / `refresh_token`), and receive a scoped agent token bound to your USDT spending limits. Compatible with Gemini, Claude, ChatGPT, Cursor, VS Code, and Antigravity.

**Alternative — One-Click Agent Key from Rapid Wallet:**

1. Open `https://wallet.rapidchain.io` -> **Settings** -> **AI Agent / MCP Limits**.
2. Enable AI Agent Transactions and set your own per-transaction and daily **USDT** limits.
3. Click **Generate Agent Key** to create a dedicated `rc_agent_...` key (valid only for policy-limited MCP actions; cannot change passwords, view mnemonics, or raise limits).

**Option A — Single-Line URL (easiest for ChatGPT / Claude Web / URL-only clients):**

```text
https://mcp.rapidchain.io/mcp?key=rc_agent_YOUR_KEY
```

**Option B — Header Config (Claude Desktop, Cursor, Codex, Antigravity):**

```json
{
  "mcpServers": {
    "rapid-chain": {
      "url": "https://mcp.rapidchain.io/mcp",
      "headers": {
        "Authorization": "Bearer rc_agent_YOUR_KEY"
      }
    }
  }
}
```

### Quick Test via `curl`

```bash
curl -s -X POST https://mcp.rapidchain.io/mcp \
  -H "Content-Type: application/json" \
  -H "Accept: application/json, text/event-stream" \
  -d '{"jsonrpc":"2.0","id":1,"method":"tools/list","params":{}}'
```

---

## Security & Spending Limits Model

Rapid Chain MCP separates **read access** from **signing and execution**:

1. **Zero Private Keys on the MCP Server:** The MCP server never stores or sees private keys. All execution requests are forwarded over an encrypted private tunnel to the Rapid Wallet server-side policy engine.
2. **Two-Tier USDT Spending Limits:**
   * **Admin Global Caps:** Platform-wide maximum limits (default: **200 USDT per transaction**, **1,000 USDT per 24 hours**, **2% max slippage**).
   * **User Limits:** Each user configures their own per-transaction limit, daily limit, slippage cap, and enabled modules (**Transfer**, **RapidOrder**, **RocketPad**, **RapidSwap**) directly in **Rapid Wallet Settings**. User limits cannot exceed the Admin global caps.
3. **Prompt-Injection Defense:** Agents can inspect their active limits and remaining daily quota (`wallet_get_agent_profile`), but **cannot modify or raise their own limits**.
4. **Dry-Run & Kill-Switch:** Execution tools support `dryRun: true` for pre-flight validation and simulation. Users can disable agent access at any moment with a single click in Rapid Wallet Settings.
5. **Privacy Filters:** Explorer queries respect `scan.rapidchain.io` privacy rules automatically.

---

## MCP Tool Reference (29 Tools)

### 1. Chain & Simulation Tools (Public Read-Only)

| Tool | Description | Key Parameters |
| :--- | :--- | :--- |
| `rapid_chain_info` | Returns Rapid Chain network metadata, Chain ID (`29250`), latest block header summary, stablecoin metadata, and current gas price. | None |
| `rapid_get_balance` | Returns native `RAPID`, `USDT` (`SETUSD`), and optional custom ERC-20 token balances for an EVM address. | `address` (required), `tokenAddress` (optional) |
| `rapid_get_block` | Fetches block header details and up to 50 transaction hashes for a given block. | `blockTag` (block number, hash, or `"latest"`) |
| `rapid_get_tx` | Fetches transaction details and execution receipt (`status`, `gasUsed`, `logsCount`). | `txHash` (32-byte `0x` hash) |
| `rapid_read_contract` | Executes a read-only smart contract call (`eth_call`) using a human-readable Solidity function signature. | `contractAddress`, `functionSignature`, `args` (array) |
| `rapid_simulate_tx` | Dry-run simulates a transaction using `eth_call` and `eth_estimateGas` without broadcasting or spending funds. | `from`, `to`, `data` (optional), `valueWei` (optional) |

---

### 2. Rapid Explorer Tools (Public Read-Only)

| Tool | Description | Key Parameters |
| :--- | :--- | :--- |
| `explorer_stats` | Returns Rapid Explorer (`scan.rapidchain.io`) total blocks, transactions, addresses, validators, and daily volume. | None |
| `explorer_address` | Returns indexed address summary, token holdings, and recent transactions (privacy-filtered). | `address` |
| `explorer_tx` | Returns indexed transaction details from Rapid Explorer by hash (privacy-filtered). | `txHash` |
| `explorer_tokens` | Lists indexed ERC-20 tokens on Rapid Explorer. | None |
| `explorer_search` | Searches Rapid Explorer by address, transaction hash, block number, or token name/symbol. | `query` |

---

### 3. RapidSwap DEX Read Tools (Public Read-Only)

| Tool | Description | Key Parameters |
| :--- | :--- | :--- |
| `rapidswap_list_pools` | Lists active RapidSwap liquidity pools, fee tiers, TVL, and prices. | None |
| `rapidswap_get_token` | Returns token price, volume, and pool metadata from RapidSwap. | `address` |
| `rapidswap_get_trades` | Fetches recent swaps executed on RapidSwap. | `poolId` (optional), `limit` (1 to 100, default `25`) |
| `rapidswap_get_candles` | Fetches OHLCV price candles for a RapidSwap pool. | `poolId`, `interval` (e.g. `5m`, `1h`, `1d`), `limit` (1 to 200) |

---

### 4. RocketPad Read Tools (Public Read-Only)

| Tool | Description | Key Parameters |
| :--- | :--- | :--- |
| `rocketpad_list_tokens` | Lists launchpad tokens on RocketPad with sorting options. | `sort` (`trending`, `newest`, `mcap`, `volume`), `limit` (1 to 100) |
| `rocketpad_get_token` | Returns RocketPad token details and an optional buy/sell price quote. | `id`, `quoteSide` (`buy`/`sell`, optional), `quoteAmount` (optional) |

---

### 5. RapidOrder Read Tools (Public Read-Only)

| Tool | Description | Key Parameters |
| :--- | :--- | :--- |
| `rapidorder_pairs` | Returns active RapidOrder trading pairs, live `RAPID/USDT` price, 24h change, high/low, and volume. | None |
| `rapidorder_orderbook` | Fetches live orderbook bids and asks for a trading pair. | `pair` (default `RAPID/SETUSD`) |
| `rapidorder_trades` | Fetches recent executed orderbook trades for a trading pair. | `pair` (default `RAPID/SETUSD`) |

---

### 6. Rapid Wallet & Agent Execution Tools (Bearer Auth Required)

All tools below require your Rapid Wallet Agent Key (`?key=rc_agent_...` or `Authorization: Bearer rc_agent_...`). Write operations are validated against both the user policy and the Admin global caps in USDT.

| Tool | Description | Key Parameters |
| :--- | :--- | :--- |
| `wallet_get_agent_profile` | Returns the authenticated wallet address, user-configured limits, Admin global caps, effective limits, live RAPID price, and remaining 24h USDT quota. | None |
| `wallet_get_my_balances` | Returns live `RAPID` (with approximate USDT value) and `USDT` (`SETUSD`) balances for the authenticated wallet. | None |
| `wallet_transfer` | Executes a `RAPID`, `USDT` (`SETUSD`), or ERC-20 transfer within active USDT limits. | `to`, `asset` (`RAPID`, `USDT`, `SETUSD`, `ERC20`), `amount`, `tokenAddress` (if `ERC20`), `dryRun` (default `false`) |
| `wallet_rapidorder_list_orders` | Lists open and recent RapidOrder orders for the authenticated account. | None |
| `wallet_rapidorder_place_order` | Places and funds a `buy` or `sell` order on RapidOrder (handles escrow deposit and confirmation automatically within USDT limits). | `pair` (default `RAPID/SETUSD`), `side` (`buy`/`sell`), `orderType` (`market`/`limit`), `amount` (RAPID) or `quoteAmountUsdt` (USDT), `price` (for limit), `dryRun` |
| `wallet_rapidorder_cancel_order` | Cancels an open RapidOrder order by ID. | `orderId` |
| `wallet_rocketpad_action` | Executes a RocketPad `buy` or `sell` trade (auto-selects bonding curve or AMM and enforces USDT & slippage limits). | `tokenId` or `symbol` (e.g. `GRID`) or `tokenAddress`, `side` (`buy`/`sell`), `amount` (USDT for buy, token units for sell; 18 decimals), `maxSlippageBps` (default `200`), `dryRun` |
| `wallet_rapidswap_execute` | Executes a RapidSwap DEX transaction validated by both the agent limit engine and the RapidSwap contract/selector allowlist. | `to`, `data`, `valueWei` (default `"0"`), `estimatedUsdValue`, `slippageBps` (default `100`), `dryRun` |
| `wallet_x402_fetch` | Call an HTTPS x402 (HTTP 402) pay-per-request API and pay automatically in USDT via Permit2 (SSRF-protected, obeys `maxPriceUsdt` & wallet limits). |
| `wallet_agent_history` | Returns recent agent execution audit logs, statuses (`dry_run`, `submitted`, `executed`, `rejected`), tx hashes, and 24h USDT spend usage. | `limit` (1 to 50, default `20`) |
