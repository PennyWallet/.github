# Penny: give your agent a budget it can't exceed

Penny is a wallet that pays **HTTP 402** requests (**x402** and **MPP** charges) in **USDC** on **Stellar testnet**, from a script or AI agent, a web app or a Chrome extension. You control it with a passkey instead of a seed phrase. Each device gets its own key and its own daily limit, **enforced on-chain** by your smart account. You can also limit a terminal to the sellers you approve.

**[Try it live](https://penny-wallet-app.vercel.app)** · **[Watch the demo video](https://github.com/PennyWallet/Penny/releases/tag/demo-video)** (2:18) · [Demo shops](https://penny-shops.vercel.app) · [Install the terminal](https://github.com/PennyWallet/Penny/releases/tag/stellar-pay-testnet) · [Chrome extension](https://github.com/PennyWallet/Penny/releases/tag/extension-testnet) · [Accept Penny in your shop](https://github.com/PennyWallet/Penny/blob/main/docs/accept-penny.md)

> Built for Stellar Hacks: Full Orbit. Testnet only, and unaudited: nobody has audited Penny, its contract or the library versions it uses.

## Repositories

| Repo | What it holds |
|---|---|
| [**Penny**](https://github.com/PennyWallet/Penny) | Start here: docs, roadmap, setup and test scripts, the `stellar-pay` terminal program and our Rust contract |
| [Penny-core](https://github.com/PennyWallet/Penny-core) | `@penny/core` (reading prices, deciding, signing, pairing) and `@penny/ui` |
| [Penny-web](https://github.com/PennyWallet/Penny-web) | The web app: passkey wallet, pay links, approvals, devices |
| [Penny-extension](https://github.com/PennyWallet/Penny-extension) | The Chrome extension, which pays when a page asks |
| [Penny-merchants](https://github.com/PennyWallet/Penny-merchants) | Demo shops (x402 and MPP), x402 facilitator, testnet faucet, fee sponsor |

## Get it running

You need git, Node 22.13+ and pnpm 11. You don't need accounts or API keys.

```bash
git clone --recurse-submodules https://github.com/PennyWallet/Penny.git
cd Penny
pnpm install
pnpm run setup
pnpm demo
```

To watch a tricked agent get stopped by the chain, run `pnpm demo:agent` after `pnpm install`. It uses the live site and needs no setup. The full steps are in [How to run](https://github.com/PennyWallet/Penny#how-to-run), and progress, with evidence, is in the [roadmap](https://github.com/PennyWallet/Penny/blob/main/ROADMAP.md).

Payments on Stellar are public.
