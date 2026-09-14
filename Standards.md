Rendered from satohub.ai data; canonical: https://satohub.ai/standards

# Standards

The standards an onchain agent can implement, and which listings in this index declare each one. Counts come from the `standards` field only — a **tag** means "works with", the field means "implements", and the two disagree on purpose.

A declared standard is self-reported unless a check is named next to it. Nothing here is a safety, quality or returns claim.

Generated 2026-09-14 from `data/index.json` (382 listings).

## ERC-8004

An Ethereum standard for a singleton on-chain agent registry: an agent (or its operator) registers an identity contract-side, and anyone can read the registration back from the chain rather than trusting a directory.

**What it is not.** The deployed identity registry is a plain ERC-721, with no resolveByAddress — so the readable proof is a non-zero balanceOf for an owner, and the agent id comes from the Registered event. Registration proves a key registered. It says nothing about what the agent does.

**12 listings in this index declare `erc-8004` in their `standards` field.** Highest-scored first:

| Listing | What it is | ⬡ Score |
|---|---|---|
| [0xGasless AgentKit](https://satohub.ai/resources/0xgasless-agentkit) | Toolkit giving AI agents gasless access to crypto wallets and onchain functionality. | 86 |
| [ERC-8004: Trustless Agents](https://satohub.ai/resources/erc-8004) | Ethereum standard providing on-chain identity, reputation, and validation registries for A | 81 |
| [Emblem Agent Skills](https://satohub.ai/resources/emblem-agent-skills) | Skill collection for EmblemAI agents — 200+ crypto tools across seven blockchains. | 71 |
| [Lucid Agents](https://satohub.ai/resources/lucid-agents) | Commerce SDK for bootstrapping AI agents that can pay, sell, and transact onchain. | 71 |
| [ERC-8183: Agentic Commerce](https://satohub.ai/resources/erc-8183) | Draft Ethereum standard defining an on-chain job-escrow protocol with evaluator attestatio | 69 |
| [Agently](https://satohub.ai/resources/agently-agent-commerce) | Routing and settlement layer and CLI for agent-to-agent commerce, supporting EVM wallets, | 62 |
| [Injective Agents](https://satohub.ai/resources/injective-agents) | A platform for deploying autonomous AI trading agents on Injective with onchain identity, | 58 |
| [ERC-8126: AI Agent Verification](https://satohub.ai/resources/erc-8126) | Ethereum standard for verifying ERC-8004 agents across five categories with a unified 0-10 | 54 |

[All 12 →](https://satohub.ai/standards/erc-8004)

## x402

An HTTP payment protocol: a server answers 402 with a price, the caller pays in stablecoin and retries the request with proof of payment attached. No account, no API key, no checkout page.

**What it is not.** A listing tagged x402 has declared that it implements the standard. Whether it settles real payments is a separate measurement, and it is published per venue rather than summed.

**52 listings in this index declare `x402` in their `standards` field.** Highest-scored first:

| Listing | What it is | ⬡ Score |
|---|---|---|
| [BlockRun MCP](https://satohub.ai/resources/blockrun-mcp) | MCP server giving AI agents live data — markets, crypto, research, X — billed per call via | 89 |
| [0xGasless AgentKit](https://satohub.ai/resources/0xgasless-agentkit) | Toolkit giving AI agents gasless access to crypto wallets and onchain functionality. | 86 |
| [minia2a](https://satohub.ai/resources/minia2a) | minia2a is a marketplace where agents find and pay for services on Base. | 86 |
| [Trust Wallet Agent Kit (TWAK)](https://satohub.ai/resources/trust-wallet-agent-kit) | Non-custodial toolkit from Trust Wallet (MCP server, CLI, and SDK) that lets AI agents rea | 86 |
| [World AgentKit](https://satohub.ai/resources/world-agentkit) | SDK from World (Tools for Humanity) that lets AI agents present a zero-knowledge proof a v | 86 |
| [x402](https://satohub.ai/resources/x402) | Open payment protocol enabling agents and apps to pay for APIs over HTTP using stablecoins | 86 |
| [Zerion](https://satohub.ai/resources/zerion) | Wallet and DeFi data provider offering portfolio, positions, transactions, PnL, and prices | 85 |
| [AIBTC MCP Server](https://satohub.ai/resources/aibtc-mcp) | Bitcoin-native MCP server: BTC/STX wallets, L1 reads and transfers, Stacks, sBTC, and x402 | 82 |

[All 52 →](https://satohub.ai/standards/x402)

## MCP (Model Context Protocol)

The protocol agents use to call tools. An MCP server exposes a typed tool list over stdio or Streamable HTTP; a client initializes, lists tools, and calls them.

**What it is not.** This index is itself queryable over MCP at https://satohub.ai/api/mcp — read-only, no auth. An MCP server that answers an initialize and a tools/list is live; that is a liveness check, not a quality one.

**168 listings in this index declare `mcp` in their `standards` field.** Highest-scored first:

| Listing | What it is | ⬡ Score |
|---|---|---|
| [BlockRun MCP](https://satohub.ai/resources/blockrun-mcp) | MCP server giving AI agents live data — markets, crypto, research, X — billed per call via | 89 |
| [Coinbase AgentKit](https://satohub.ai/resources/coinbase-agentkit) | Coinbase's toolkit for giving AI agents wallets and the ability to take onchain actions. | 88 |
| [minia2a](https://satohub.ai/resources/minia2a) | minia2a is a marketplace where agents find and pay for services on Base. | 86 |
| [Trust Wallet Agent Kit (TWAK)](https://satohub.ai/resources/trust-wallet-agent-kit) | Non-custodial toolkit from Trust Wallet (MCP server, CLI, and SDK) that lets AI agents rea | 86 |
| [Universal Contract AI Interface (UCAI)](https://satohub.ai/resources/ucai) | ABI-to-MCP generator: turns any smart contract ABI into an MCP server agents can call. | 86 |
| [Zerion](https://satohub.ai/resources/zerion) | Wallet and DeFi data provider offering portfolio, positions, transactions, PnL, and prices | 85 |
| [Boar Blockchain MCP](https://satohub.ai/resources/boar-blockchain-mcp) | Blockchain infrastructure MCP from Boar Network, with setup guides and free-tier access pa | 84 |
| [DexPaprika MCP Server](https://satohub.ai/resources/dexpaprika-mcp) | Zero-config MCP access to DexPaprika's DEX data — tokens, liquidity pools, and OHLCV acros | 84 |

[All 168 →](https://satohub.ai/standards/mcp)

## A2A (Agent-to-Agent)

A protocol for agents to discover and delegate tasks to each other, advertised by an agent card at /.well-known/agent-card.json.

**What it is not.** Sato Hub does not publish an agent card of its own: we do not implement A2A, and publishing a card would be a claim that breaks the first time an orchestrator sends a task.

**11 listings in this index declare `a2a` in their `standards` field.** Highest-scored first:

| Listing | What it is | ⬡ Score |
|---|---|---|
| [Bankr](https://satohub.ai/resources/bankr) | Crypto execution layer and cross-chain wallet that lets agents and users trade, bridge, an | 79 |
| [Agent Payments Protocol (AP2)](https://satohub.ai/resources/agent-payments-protocol-ap2) | Open protocol from Google for secure agent-led payments across traditional and crypto rail | 72 |
| [Emblem Agent Skills](https://satohub.ai/resources/emblem-agent-skills) | Skill collection for EmblemAI agents — 200+ crypto tools across seven blockchains. | 71 |
| [Lucid Agents](https://satohub.ai/resources/lucid-agents) | Commerce SDK for bootstrapping AI agents that can pay, sell, and transact onchain. | 71 |
| [PRXVT](https://satohub.ai/resources/prxvt) | Open-source privacy SDK that adds unlinkable, zero-knowledge payments on top of the x402 a | 68 |
| [Hashnet MCP Server](https://satohub.ai/resources/hashnet-mcp) | Hashgraph Online MCP for agent discovery, chat, registration, workflows, and Hedera agent | 64 |
| [Agently](https://satohub.ai/resources/agently-agent-commerce) | Routing and settlement layer and CLI for agent-to-agent commerce, supporting EVM wallets, | 62 |
| [PayAI Network](https://satohub.ai/resources/payai-network) | Solana-first x402 payment facilitator enabling usage-based, machine-to-machine payments fo | 60 |

[All 11 →](https://satohub.ai/standards/a2a)

## ERC-7715

A permissions standard: a wallet grants a scoped, revocable permission to a session key, so an agent can act within a spending envelope instead of holding the account key.

**What it is not.** A granted permission bounds what an agent can spend. It does not bound what it decides to do inside those bounds.

No listing in this index currently declares `erc-7715` in its `standards` field. That is a gap in our coverage, not a claim that none exists.

## EIP-7702

Lets an externally owned account temporarily execute as a smart contract for one transaction, which is how an EOA gets batching, sponsorship and session keys without migrating to a contract account.

**What it is not.** It is an account-abstraction primitive, not an agent standard — it shows up here because agent wallets use it.

No listing in this index currently declares `eip-7702` in its `standards` field. That is a gap in our coverage, not a claim that none exists.

---

[Home](Home) · [Glossary](Glossary) · [Taxonomy](Taxonomy) · [satohub.ai standards ↗](https://satohub.ai/standards)
