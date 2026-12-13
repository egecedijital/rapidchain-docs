---
icon: shield-check
---

# ERC-3643 (T-REX) Regulated RWA Tokens & ONCHAINID

Rapid Chain provides a full, MIT-licensed **EIP-3643 (T-REX)**, **ERC-734**, and **ERC-735** institutional tokenization stack — natively integrated with **Rapid Wallet’s optional KYC** and **TokenPilot’s 5-step RWA wizard**.

---

## Live Mainnet Contracts (Chain ID `29250`)

| Contract | Role | Address |
| --- | --- | --- |
| **TokenFactory3643** | Atomic CREATE2 ERC-3643 suite deployer | `0x8BBD459c26c7FcE23a3f57d0C2f0E053FAA12934` |
| **RapidOnchainIDFactory** | Deterministic EIP-1167 ONCHAINID factory | `0x27B52dc0513ef632fB52E8756B6F7728B83FDd34` |
| **RapidClaimIssuer** | ECDSA Claim Issuer with instant revocation | `0x0Fd0302468f76cBFC87Acc3155FbbadEFDB2e399` |
| **Shared IdentityRegistryStorage** | Shared KYC investor registry storage | `0x052e4dbA094B05a128671da1A88A063Ccb219863` |
| **CountryRestrictModule** | ISO-3166 numeric country blocklist module | `0x0D1cea12A9d93dBF34AEa106ad678A42F4233b63` |
| **MaxHoldersModule** | Maximum unique holder cap module | `0x57f0793E27CF26BDE6B7520E80066013E3EBDe8C` |
| **MaxBalanceModule** | Per-wallet maximum balance cap module | `0xa46E014b27f326dBbFCee692295c3e12E28d2264` |
| **LockupModule** | Secondary transfer lock-up timestamp module | `0xFE7462942Fbac1eD0f75188629f4CB55cAFE8557` |

---

## Architecture: Rapid Identity Layer + Modular Compliance

1. **Optional KYC in Rapid Wallet (`https://wallet.rapidchain.io` → Settings):**
   - KYC is completely optional and never required for standard wallet, DEX, MCP, or x402 usage.
   - When a user completes KYC, Rapid Chain’s isolated KYC Relayer deploys a deterministic **ONCHAINID** (`ERC-734/735`), issues an ECDSA-signed **`TOPIC_KYC (1)`** claim via **`RapidClaimIssuer`**, and registers the address in **`Shared IdentityRegistryStorage`**.
   - **Zero PII on-chain:** No names, passports, or ID numbers are ever written to the blockchain.
   - **Instant Revocation:** If a user’s KYC is revoked, expired, or suspended, `RapidClaimIssuer.revokeClaim` invalidates the claim on-chain immediately across all compliant tokens.
2. **Per-Token ERC-3643 Suite (`TokenFactory3643`):**
   - Each ERC-3643 launch deploys its own `TPRC3643` token, `IdentityRegistry`, `ClaimTopicsRegistry`, `TrustedIssuersRegistry`, and `ModularCompliance` atomically in one transaction.
   - Issuers can connect to **Rapid Chain Shared Identity Storage** (so verified Rapid Wallet users work out of the box) or deploy an isolated **Private Identity Storage**.
   - **Operational Role Separation:** Distinct `Owner` (ERC-173 / multisig), `Compliance Agent`, `Identity Agent`, `Mint Agent`, and `Recovery Agent` roles. TokenPilot platform admins have zero authority over issuer tokens.
   - **Regulatory Controls:** Full & partial token freeze, pause/unpause, atomic batch transfers/mints/burns, audited `forcedTransfer`, and ONCHAINID-verified `recoveryAddress`.

---

## Launching an ERC-3643 Token on TokenPilot

1. Open **`https://tokenpilot.online/create`** and select **ERC-3643 (RWA)** (`$79.99` platform fee, paid atomically in RAPID with automatic excess refund).
2. Follow the **5-step institutional wizard**:
   - **Step 1:** Token name, symbol, decimals, asset type (`RWA`, `EQUITY`, `BOND`, `FUND`, `REAL_ESTATE`).
   - **Step 2:** Shared Rapid KYC Storage vs. Private Storage & required Claim Topics (`1 = KYC`, `2 = Accredited`, `3 = Institutional`).
   - **Step 3:** Modular Compliance rules (Country Restrictions, Max Holders, Max Balance, Lock-up Period).
   - **Step 4:** Owner and Agent role addresses.
   - **Step 5:** Review live fee & deploy atomically.

> **Legal Note:** ERC-3643 is a technical compliance standard; deploying an ERC-3643 token does not by itself constitute legal or regulatory authorization in any jurisdiction.
