---
icon: landmark
---

# ERC-4626 & ERC-7540 RWA Vaults Guide

TokenPilot on **Rapid Chain (Chain ID `29250`)** lets institutions deploy **EIP-4626** (instant) and **EIP-7540** (asynchronous) tokenized investment vaults directly wired to **SETUSD (USDT, 18 decimals)** and Rapid Chain's shared **ONCHAINID KYC** layer.

## Live Mainnet Contracts (Chain ID `29250`)

| Component | Contract Address |
| :--- | :--- |
| **VaultFactory4626** (`CREATE2` + EIP-1167) | `0x88f767159D5AcB0E6983fCFd4E3fa0DC445c66F1` |
| **TPRCVault4626 Implementation** | `0x5b8c48290DcB410c85e1880ABDBd9A380BAf2eE2` |
| **TPRCVault7540 Implementation** | `0x8bF3852BBBf8577fE9319a751f29A9f19bFf6884` |
| **Default Underlying Asset (SETUSD / USDT)** | `0x6934a22c9734211e4Bf45551c48720CF37623Db2` |
| **Shared ONCHAINID IdentityRegistryStorage** | `0x052e4dbA094B05a128671da1A88A063Ccb219863` |

## Choosing Between ERC-4626 and ERC-7540

- **ERC-4626 Instant Vault ($79.99):** Synchronous `deposit` / `mint` / `withdraw` / `redeem` with virtual-share inflation attack mitigation (`_decimalsOffset = 3`), optional ONCHAINID KYC gating, configurable `depositCap`, yield distribution (`distributeYield`), and up to 5% performance fee on yield only.
- **ERC-7540 Async RWA Fund ($99.99):** Full asynchronous lifecycle (`requestDeposit` → manager `fulfillDeposit` → investor `deposit` claim; `requestRedeem` → manager `fulfillRedeem` → investor `redeem` claim) with isolated NAV accounting (pending deposits and reserved redemptions never dilute active `totalAssets()`). Ideal for real estate, private credit, gold, and treasury funds.

## Launching a Vault Without Code

1. Open [tokenpilot.online/create](https://tokenpilot.online/create) and click **ERC-4626 / 7540 RWA Vault →**.
2. Choose **ERC-4626 Instant Vault** or **ERC-7540 Async RWA Fund**, select **USDT (SETUSD)** or a custom ERC-20/ERC-3643 asset.
3. Configure **ONCHAINID KYC** (Rapid Chain Shared Registry or Private Registry), **Max TVL Cap**, and **Yield Performance Fee (0%–5%)**.
4. Deploy atomically on Rapid Chain and manage NAV, yield distribution, and ERC-7540 queues from your TokenPilot dashboard.
