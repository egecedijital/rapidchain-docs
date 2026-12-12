---
icon: bolt
---

# x402 HTTP Micropayments (USDT / Permit2)

**x402** brings native HTTP `402 Payment Required` pay-per-request micropayments to **Rapid Chain (Chain ID `29250`)**. Any API, data feed, or AI agent service can charge micro-amounts in **USDT** (`SETUSD`, 18 decimals) per HTTP request — with no subscriptions, API keys, or credit cards, and ~2-second QBFT single-block finality.

---

## Live Facilitator Endpoints

- **Base URL:** `https://x402.rapidchain.io`
- **Health:** `GET https://x402.rapidchain.io/health`
- **Supported Schemes & Contracts:** `GET https://x402.rapidchain.io/supported`
- **Verify Payment Header:** `POST https://x402.rapidchain.io/verify`
- **Settle Payment On-Chain:** `POST https://x402.rapidchain.io/settle`
- **Live Paid Demo (`0.01 USDT`):** `GET https://x402.rapidchain.io/demo/market-brief`

## Network & Contract Parameters

| Parameter | Value |
| --- | --- |
| Network (CAIP-2) | `eip155:29250` |
| Scheme | `permit2` (`SignatureTransfer.permitTransferFrom`) |
| Payment Asset | `SETUSD` (displayed as **USDT**) — `0x6934a22c9734211e4Bf45551c48720CF37623Db2` |
| Asset Decimals | `18` (`0.01 USDT` = `10000000000000000` raw) |
| Permit2 Contract | `0x95067FdFA638BFeB0d3BE976F518E9AB301dA441` |
| Facilitator Gas Relayer | `0xF071f78AFAa238330860db59ef660c1e5b93E679` |

---

## How the x402 Flow Works

1. **Client / AI Agent** sends a normal HTTPS request to a paid endpoint (for example, `GET https://x402.rapidchain.io/demo/market-brief`).
2. **Server** responds with `HTTP 402 Payment Required` and a JSON `accepts` array specifying `scheme: "permit2"`, `network: "eip155:29250"`, `asset`, `maxAmountRequired`, `payTo`, and `facilitatorAddress`.
3. **Payer / Rapid Wallet** signs an off-chain **EIP-712 `PermitTransferFrom`** message (if it is the wallet's first Permit2 payment, a one-time `SETUSD.approve(Permit2, MaxUint256)` is executed automatically).
4. **Client** retries the same request with the base64-encoded JSON payload in the `X-PAYMENT` HTTP header.
5. **Server** forwards the payload to `POST https://x402.rapidchain.io/settle`. The Facilitator verifies the signature, balance, allowance, and nonce, submits `permitTransferFrom` on Rapid Chain (paying gas), and returns the confirmed `txHash`.
6. **Server** returns `HTTP 200 OK` with the paid data and an `X-PAYMENT-RESPONSE` receipt header.

---

## Using x402 with AI Agents (Rapid Chain MCP)

If you use **Rapid Chain MCP** (`https://mcp.rapidchain.io/mcp/auth`) with Gemini, Claude, ChatGPT, or Cursor, you can pay x402 APIs automatically using the built-in **`wallet_x402_fetch`** tool:

- **Parameters:** `url` (HTTPS only, SSRF-protected), `method` (`GET`/`POST`), `maxPriceUsdt` (default `1` USDT), `dryRun` (`true` to inspect price & limits without paying).
- **Security Controls:** Every x402 payment obeys your **Rapid Wallet → Settings → AI Agent / MCP Limits** (`x402 Micropayments` toggle, per-transaction cap, and daily USDT cap) as well as the platform Admin ceiling.

---

## Protecting Your Own API in 10 Lines (Node.js / Express)

```ts
app.get('/api/premium-data', async (req, res) => {
  const paymentRequirements = {
    scheme: 'permit2',
    network: 'eip155:29250',
    asset: '0x6934a22c9734211e4Bf45551c48720CF37623Db2',
    maxAmountRequired: '10000000000000000', // 0.01 USDT (18 decimals)
    payTo: '0xYOUR_RECEIVER_ADDRESS',
    permit2: '0x95067FdFA638BFeB0d3BE976F518E9AB301dA441',
    facilitatorAddress: '0xF071f78AFAa238330860db59ef660c1e5b93E679',
  };

  const xPayment = req.header('X-PAYMENT');
  if (!xPayment) {
    return res.status(402).json({ x402Version: 1, error: 'Payment Required', accepts: [paymentRequirements] });
  }

  const paymentPayload = JSON.parse(Buffer.from(xPayment, 'base64').toString('utf8'));
  const settle = await fetch('https://x402.rapidchain.io/settle', {
    method: 'POST',
    headers: { 'Content-Type': 'application/json' },
    body: JSON.stringify({ paymentPayload, paymentRequirements }),
  }).then((r) => r.json());

  if (!settle.settled) return res.status(402).json({ error: 'Settlement failed', details: settle });
  res.setHeader('X-PAYMENT-RESPONSE', Buffer.from(JSON.stringify(settle)).toString('base64'));
  return res.json({ paid: true, txHash: settle.txHash, data: { signal: 'BULLISH' } });
});
```
