# Penny: one wallet for the paid web

Penny pays **HTTP 402** requests (**x402** and **MPP** charges) on **Stellar testnet** in **USDC**, from a script or AI agent, a web app and a browser extension. It uses a passkey instead of a seed phrase, and a daily spending limit for each device that is **enforced on-chain** by a smart account.

> **Status: early build for Stellar Hacks: Full Orbit (deadline 2026-12-29).** Testnet only. Progress, with evidence, is tracked in [`ROADMAP.md`](https://github.com/PennyWallet/Penny/blob/main/ROADMAP.md).

## Repositories

| Repo | What it holds |
|---|---|
| [**Penny**](https://github.com/PennyWallet/Penny) | The hub: docs, roadmap, setup and integration scripts, workspace config. Start here. |
| [Penny-core](https://github.com/PennyWallet/Penny-core) | `@penny/core` (payment pipeline, protocol adapters, the `decide()` money gate, signer, pairing) and `@penny/ui` |
| [Penny-web](https://github.com/PennyWallet/Penny-web) | The PWA: passkey wallet, pay links, approvals, device pairing |
| [Penny-extension](https://github.com/PennyWallet/Penny-extension) | MV3 browser extension: pays 402 pages within its on-chain cap |
| [Penny-merchants](https://github.com/PennyWallet/Penny-merchants) | Demo paid endpoints (x402 and MPP), x402 facilitator, testnet faucet, fee sponsor |

## Get it running

```bash
git clone --recurse-submodules https://github.com/PennyWallet/Penny.git
cd Penny
pnpm install
```

Payments on Stellar are public. The smart-account libraries Penny builds on are unaudited. Testnet only.
