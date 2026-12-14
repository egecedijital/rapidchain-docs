---
icon: key
---

# ERC-4337 Smart Accounts & USDT Gas Paymaster

Rapid Chain natively supports **ERC-4337 v0.7 Account Abstraction** with a **USDT (`SETUSD`) Gas Paymaster** and **modular Post-Quantum Cryptography (PQC)-ready validators**. Users can execute transactions with **`0 RAPID`** by paying gas in USDT (~$0.02 per transfer).

## Live Mainnet Contracts & Bundler (Chain ID `29250`)

| Component | Address / Endpoint |
| :--- | :--- |
| **Public ERC-4337 Bundler & Paymaster RPC** | `https://rpc1.rapidchain.io/aa` |
| **Bundler Info & Live USDT Gas Quote** | `https://rpc1.rapidchain.io/aa/info` |
| **RapidEntryPoint (ERC-4337 v0.7)** | `0x8dCB17211726Ea9CB3536606572A9973Fc70F9d1` |
| **RapidAccountFactory (`CREATE2`)** | `0xF3D63A8177F331ec6244b74821DDD7BcD4973776` |
| **RapidSmartAccount Implementation** | `0x73FdB93A23916dA1eFafdc80a825ee16d7e0d647` |
| **RapidUsdtPaymaster** | `0x275dD098F5417e0cFebb7351F458d4eA1542d94F` |
| **ECDSAValidator (Default Module)** | `0x485ac1Ea0bCdd46FA347722Ce2f15ECbBb4d301f` |

## Supported JSON-RPC Methods (`POST https://rpc1.rapidchain.io/aa`)

- `eth_chainId` → `0x7242` (`29250`)
- `eth_supportedEntryPoints` → `["0x8dCB17211726Ea9CB3536606572A9973Fc70F9d1"]`
- `eth_estimateUserOperationGas`
- `pm_getPaymasterStubData` & `pm_getPaymasterData` (signed live RAPID/USDT quote + 5% buffer)
- `eth_sendUserOperation`
- `eth_getUserOperationByHash` & `eth_getUserOperationReceipt`

## Modular PQC (Post-Quantum) Upgrade Path

`RapidSmartAccount` delegates signature verification to pluggable `IValidator` modules:
- **65-byte signatures** route to `ECDSAValidator`.
- **>65-byte signatures** use `[20-byte validatorAddress][innerSignature]`, enabling future **ML-DSA (Dilithium) / Falcon** post-quantum validators to be attached via `addValidator()` without changing the user's Smart Account address.

## Using USDT Gas in Rapid Wallet

Open [wallet.rapidchain.io](https://wallet.rapidchain.io) → **Settings → Smart Account & USDT Gas (ERC-4337)** to inspect your deterministic Smart Account address, enable default USDT gas, or send USDT with `0 RAPID`. You can also switch gas currency to **USDT** directly inside the **Send** modal.
