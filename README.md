# BlockAgent

![MiMo](https://img.shields.io/badge/Powered%20by-MiMo%20v2.5--pro-8b5cf6?style=flat-square)

**Autonomous AI Agent Protocol on EVM — Deploy AI Agents as Smart Contracts**

The first protocol where AI agents live as smart contracts on-chain — with their own wallets, strategies, and NFT-tradable identities. Powered by Xiaomi MiMo v2.5-pro.

## What Makes It Different

Unlike bots running on servers, BlockAgent agents ARE smart contracts. They:
- Have their own on-chain wallet (contract account)
- Execute strategies trustlessly via smart contract logic
- Record every action on-chain (fully auditable)
- Are tradeable as ERC-721 NFTs

## Agent Templates

| Template | Strategy | Risk |
|----------|----------|------|
| 🌾 Yield Farmer | Auto-compound across DeFi protocols | Low-Medium |
| 📈 DCA Trader | Dollar-cost average into positions | Low |
| 🛡️ Sentinel | Monitor & alert on anomalies | Very Low |
| ⚡ Arbitrageur | Cross-DEX arbitrage execution | High |

## Architecture

```
┌──────────────────────────────────────────┐
│           BLOCKAGENT PROTOCOL            │
├──────────────────────────────────────────┤
│  Agent NFT (ERC-721)                     │
│  ┌────────┐ ┌──────────┐ ┌───────────┐  │
│  │Metadata│ │ Strategy │ │Performance│  │
│  └────────┘ └────┬─────┘ └───────────┘  │
│                  ▼                        │
│  ┌──────────────────────────────────┐    │
│  │     MiMo v2.5-pro Reasoning      │    │
│  │  128K ctx · JSON mode · CoT      │    │
│  └──────────────┬───────────────────┘    │
│                 ▼                         │
│  Yield │ DCA │ Sentinel │ Arb            │
│                 ▼                         │
│  Uniswap │ Aave │ Compound │ Curve       │
│                 ▼                         │
│  Ethereum │ Base │ Arbitrum │ Polygon     │
└──────────────────────────────────────────┘
```

## Features

- **On-Chain Agents** — permanent, verifiable smart contract entities
- **MiMo Reasoning** — chain-of-thought analysis before every execution
- **Agent NFTs** — ERC-721 tokens, tradeable on any marketplace
- **Multi-Chain** — Ethereum, Base, Arbitrum, Polygon
- **Risk Engine** — drawdown limits, exposure caps, emergency pause
- **Transparent** — every trade recorded on-chain

## Quick Start

```bash
git clone https://github.com/dovilo/BlockAgent.git
cd BlockAgent
open index.html
```

## Comparison

| Feature | BlockAgent | Gnosis Safe | Yearn | 3Commas |
|---------|-----------|-------------|-------|---------|
| AI Reasoning (MiMo) | ✓ | ✗ | ✗ | ✗ |
| On-Chain Agent | ✓ | ✗ | ✓ | ✗ |
| NFT-Tradable | ✓ | ✗ | ✗ | ✗ |
| Autonomous Execution | ✓ | ✗ | ✓ | ✓ |
| Multi-Chain | 4 chains | ✓ | ✓ | ✗ |
| Open Source | ✓ MIT | ✓ | ✓ | ✗ |

## License

MIT © 2026
