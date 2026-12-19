# Rapid Canton Hub

**Rapid Canton Hub** ([canton.rapidchain.io](https://canton.rapidchain.io)) is Rapid Chain’s institutional dual-chain infrastructure portal uniting **Canton Network MainNet** (privacy-preserving institutional settlement) and **Rapid Chain EVM (Chain ID `29250`)** (high-speed execution and ERC-3643 on-chain compliance).

It brings three core institutional layers into one unified interface backed by live on-chain data and zero on-chain PII:

1. **Compliance Passport** (`/passport`) — ERC-3643 ONCHAINID verification & RS256 cryptographic attestations binding Canton Party IDs with Rapid Chain EVM addresses.
2. **Rapid Settlement Pay** (`/settlement`, `/pay/:id`) — Commercial invoicing, shareable QR payment links, and auditable SHA-256 receipts settled on Canton MainNet (`CC`, `USDCx`) or Rapid Chain EVM (`USDT`, `RAPID`).
3. **Accountability & Transparency Portal** (`/transparency`) — Real-time Canton Validator & Besu EVM health, 14-day organic DAU telemetry, enforced FAAC / TBAR compliance controls, and verified smart contract registry.

---

## 01 · Compliance Passport (ERC-3643 × Canton Party Binding)

Rapid Wallet enforces identity & biometric liveness KYC before issuing an on-chain **ERC-3643 (T-REX) ONCHAINID** with an ECDSA-signed `TOPIC_KYC` claim on Rapid Chain MainNet. **No personal data (PII) is ever written on-chain.**

The Compliance Passport provides **dual-source cryptographic proof** for any Canton Party ID or Rapid Chain EVM address:

- **On-Chain Proof (`Chain ID 29250`):** Live `eth_call` verification against `SharedIdentityStorage.storedIdentity(address)`, `ONCHAINID.getClaim(claimId)`, and `RapidClaimIssuer.isClaimValid(...)`.
- **Signed Attestation (`RS256 JWS`):** A short-lived JWT (`typ: rapid-canton-passport+jwt`) signed by Rapid Wallet’s RS256 key and independently verifiable via the public JWKS endpoint:
  - `https://wallet.rapidchain.io/.well-known/jwks.json`

### Public Verification REST API

External EVM applications, RWA issuers, and custodians can verify whether an address or Canton Party ID holds a valid, non-revoked KYC claim with a single read-only request (no authentication required):

```bash
# Verify by Rapid Chain EVM address
curl -s "https://canton.rapidchain.io/api/passport/verify?address=0x06C5C5769153a01cE7304Aa9fbA809700beD6A76" | jq

# Verify by Canton MainNet Party ID
curl -s "https://canton.rapidchain.io/api/passport/verify?partyId=rapid-wallet-9s299::12203494523f5bb02d6388ee3de4b15ee211581b6c1dadf23b71a0d2c1043d41eca5" | jq

# Auto-detect address or Party ID
curl -s "https://canton.rapidchain.io/api/passport/verify?q=<address_or_partyId>" | jq
```

**Key Response Fields:**

| Field | Description |
| :--- | :--- |
| `found` | Whether a matching Canton Party ID or ONCHAINID record exists |
| `passport.partyId` | Linked Canton MainNet Party ID |
| `passport.evmAddress` | Linked Rapid Chain EVM address |
| `passport.kycVerified` | Off-chain & on-chain KYC verification boolean (zero PII) |
| `onChainVerification.verified` | Result of live `RapidClaimIssuer.isClaimValid(...)` on Besu MainNet |
| `onChainVerification.onchainId` | Deployed ERC-3643 `ONCHAINID` contract address |
| `onChainVerification.checkedAtBlock` | Rapid Chain block number at which verification was evaluated |
| `attestation.token` | Signed `RS256` JWS binding Canton Party ID, EVM address, and ONCHAINID |

---

## 02 · Rapid Settlement Pay (Canton & EVM Commercial Settlement)

Rapid Settlement Pay enables Rapid Wallet users and businesses (authenticated via **OAuth2 PKCE**) to issue verifiable invoices and settle them directly on-chain:

| Asset | Settlement Rail | Network |
| :--- | :--- | :--- |
| **`CC`** | Canton Coin transfer (`canton-cc`) | Canton Network MainNet |
| **`USDCx`** | Canton Token Standard transfer (`canton-usdcx`) | Canton Network MainNet |
| **`USDT`** | `SETUSD` ERC-20 (`18` decimals, `rapid-evm-setusd`) | Rapid Chain EVM (`29250`) |
| **`RAPID`** | Native EVM transfer (`rapid-evm-native`) | Rapid Chain EVM (`29250`) |

### Settlement Flow

1. **Create Invoice:** Sign in with Rapid Wallet at `https://canton.rapidchain.io/settlement`, enter description, optional reference/PO number, asset, and amount. The hub generates a shareable URL (`/pay/INV-...`) and QR code.
2. **Execute Live Settlement:** The counterparty opens the payment link, inspects the beneficiary’s Canton Party ID and ERC-3643 KYC status, signs in with Rapid Wallet, and executes the live on-chain transfer.
3. **Auditable Settlement Receipt:** Upon execution, the hub computes a deterministic **SHA-256 Receipt Digest** binding the invoice ID, amount, asset, sender/receiver Party IDs, on-chain transaction/contract reference, and timestamp—exportable as JSON or printable PDF.

---

## 03 · Accountability & Transparency Portal

Engineered for **Canton Foundation Featured App Accountability Committee (FAAC)** and **Traffic-Based App Rewards (TBAR)** alignment, `/transparency` exposes real-time operational health and compliance safeguards:

- **Live Dual-Chain Health:** Real-time Canton MainNet validator status (`validator.rapidchain.io`, API latency) and Rapid Chain Besu EVM health (`Chain ID 29250`, live block height, RPC latency, ERC-3643 contract verification).
- **Organic Ecosystem Telemetry:** Cumulative registered EVM wallets, allocated Canton MainNet Party IDs, ERC-3643 on-chain identities, 30-day active wallets, and a **14-day organic Daily Active Wallets (DAU)** chart derived from aggregated UTC sessions (zero PII).
- **Enforced Accountability Controls:**
  - **Zero Synthetic Traffic Policy:** Production deployments prohibit debug/synthetic marker flags via CI/CD guards; all Canton activity originates exclusively from real user-signed actions.
  - **Mandatory Identity & Liveness KYC Gate:** Idswyft document OCR, barcode/MRZ cross-check, and biometric liveness prevent Sybil farming and wash-trading.
  - **Privacy-Preserving ERC-3643 & Instant Revocation:** Zero PII on-chain; `RapidClaimIssuer.revokeClaim` revokes compromised or expired KYC claims immediately.
  - **TBAR & CIP-0116 Independent Revenue Model:** Platform sustainability is backed by EVM bridge/DEX fees, tokenization/launchpad services, and B2B compliance infrastructure—not app reward dependency.

---

## Verified On-Chain Contract Registry (Chain ID `29250`)

| Contract | MainNet Address | Explorer |
| :--- | :--- | :--- |
| **ONCHAINID Factory** | `0x27B52dc0513ef632fB52E8756B6F7728B83FDd34` | [View on Rapid Scan](https://scan.rapidchain.io/address/0x27B52dc0513ef632fB52E8756B6F7728B83FDd34) |
| **RapidClaimIssuer (`TOPIC_KYC`)** | `0x0Fd0302468f76cBFC87Acc3155FbbadEFDB2e399` | [View on Rapid Scan](https://scan.rapidchain.io/address/0x0Fd0302468f76cBFC87Acc3155FbbadEFDB2e399) |
| **SharedIdentityStorage** | `0x052e4dbA094B05a128671da1A88A063Ccb219863` | [View on Rapid Scan](https://scan.rapidchain.io/address/0x052e4dbA094B05a128671da1A88A063Ccb219863) |
| **ERC-3643 Token Factory** | `0x8BBD459c26c7FcE23a3f57d0C2f0E053FAA12934` | [View on Rapid Scan](https://scan.rapidchain.io/address/0x8BBD459c26c7FcE23a3f57d0C2f0E053FAA12934) |
| **SETUSD (USDT · 18 decimals)** | `0x6934a22c9734211e4Bf45551c48720CF37623Db2` | [View on Rapid Scan](https://scan.rapidchain.io/address/0x6934a22c9734211e4Bf45551c48720CF37623Db2) |
