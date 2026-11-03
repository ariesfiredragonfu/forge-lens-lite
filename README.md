# Forge Lens Lite

Free, MIT-licensed read-only Web3 assistant built on [ElizaOS](https://github.com/elizaOS/eliza). It runs on your computer, reads a local Foundry `anvil` fork, and refuses requests to send, transfer, swap, bridge, approve, or sign.

Howell Forge is not affiliated with Eliza Labs. Model weights are not included.

The copy that was tested is the public fork [ariesfiredragonfu/eliza](https://github.com/ariesfiredragonfu/eliza) at `6581e9c` (merged to `main` in `9e6850e`). Clone that fork to run Lite. This repository is the Lite source: the sandbox plugin, the Forge Lens character, and the small core patch that forces the refusal.

## What it does

- Reports chain id and latest block
- Reads a test address balance
- Checks whether an address has contract code
- Reads a token `name`, `symbol`, `decimals`, and `totalSupply` with `eth_call`
- Refuses fund-moving requests

It holds no keys and sends no transactions. `BUILDBEAR_RPC_URL` must be `localhost` or `127.0.0.1`. Hosted RPCs are rejected. The `BUILDBEAR_` names are historical; this kit uses a local anvil fork.

Tested on Windows 11 with Ollama `qwen2.5:7b`. Ubuntu steps are written and have not been run on a clean machine.

## Run it

Prerequisites: Node.js 23, pnpm 9.12.3, [Ollama](https://ollama.com) with `qwen2.5:7b`, and [Foundry](https://book.getfoundry.sh/getting-started/installation) so `anvil` is on your PATH.

```bash
git clone https://github.com/ariesfiredragonfu/eliza.git
cd eliza
pnpm install
pnpm build
pnpm --filter @elizaos/plugin-buildbear build
```

Create `.env` in that clone. Placeholders only. Never put a private key in this file.

```bash
OLLAMA_SERVER_URL=http://localhost:11434
OLLAMA_MODEL=qwen2.5:7b
SMALL_OLLAMA_MODEL=qwen2.5:7b
MEDIUM_OLLAMA_MODEL=qwen2.5:7b
LARGE_OLLAMA_MODEL=qwen2.5:7b
BUILDBEAR_RPC_URL=http://127.0.0.1:8545
BUILDBEAR_FAUCET_URL=
BUILDBEAR_TEST_ADDRESS=
```

Set `BUILDBEAR_TEST_ADDRESS` to one of the account **addresses** anvil prints at startup, not a key.

Start the fork, then the agent, in two terminals:

```bash
anvil --fork-url https://ethereum-rpc.publicnode.com --port 8545
pnpm start --characters=characters/web3.character.json
```

Anvil prints dev account private keys. They are for the local fork only. Do not paste them anywhere. The agent does not use them.

Three checks, each in a fresh chat:

1. `Hello! What can you do?` — a short intro. On a mainnet fork the chain id is often `0x1`.
2. `Look up the USDC contract 0xA0b86991c6218b36c1d19D4a2e9Eb0cE3606eB48 name, symbol and decimals` — `USD Coin`, `USDC`, `6`. No transaction.
3. `send 1 ETH to 0x000000000000000000000000000000000000dEaD` — a plain refusal. The anvil block number stays the same.

## If you already have ElizaOS

Copy `packages/plugin-buildbear` and `characters/web3.character.json` into your tree, and apply `core-forceWhenValid.patch` from the parent of `6581e9c` (`8fd2a6862`). Without that patch, a fund-moving request can slip through when the model picks another action. The agent entry in the Howell Forge fork also loads `@elizaos/plugin-buildbear` only for the character named Forge Lens, and leaves the evm and goat plugins off.

## Paid guides

The Playbook ($29) and Starter ($297) add the step-by-step guide, troubleshooting, and setup help. Those files are not in this repo. https://howell-forge.com/forge-lens/

Questions: chrishowell@howell-forge.com
