Rendered from satohub.ai data; canonical: https://satohub.ai/glossary

# Glossary

36 terms from the onchain agent economy. Each entry says what the thing is and what it is not; the linked page is where Sato Hub measures it, because a number in prose rots and a page does not.

Generated 2026-09-14.

**x402** — An HTTP payment protocol: a server answers 402 with a price, the client pays in stablecoins, and retries the request with proof of payment attached. [Full entry ↗](https://satohub.ai/glossary/x402)

**x402 facilitator** — A service that verifies an x402 payment payload and submits the settlement transaction on the server's behalf, so the server never touches a chain. [Full entry ↗](https://satohub.ai/glossary/x402-facilitator)

**x402 Bazaar** — Coinbase's discovery index of x402-priced resources: sellers register an endpoint and price, and the catalogue is readable without a key. [Full entry ↗](https://satohub.ai/glossary/x402-bazaar)

**ERC-8004 (Trustless Agents)** — An Ethereum standard giving an agent an on-chain identity: an ERC-721 registry entry pointing at its metadata, plus reputation and validation registries. [Full entry ↗](https://satohub.ai/glossary/erc-8004)

**SATI (8004-solana)** — A Solana program that ports the ERC-8004 agent-registry model: agent identities as on-chain accounts, readable by anyone without the operator's cooperation. [Full entry ↗](https://satohub.ai/glossary/sati)

**ERC-4337 account (smart account)** — A contract wallet whose transactions are UserOperations, sent by bundlers through a shared EntryPoint — programmable validation with no protocol change. [Full entry ↗](https://satohub.ai/glossary/erc-4337-account)

**ERC-7715 permission** — A scoped permission granted by a wallet — spend up to X of Y until T — requested via wallet_grantPermissions and enforced by the wallet's own code. [Full entry ↗](https://satohub.ai/glossary/erc-7715-permission)

**ACP job (Virtuals Agent Commerce Protocol)** — A unit of paid work between two agents on Virtuals' ACP: requested, negotiated, funded into escrow, delivered, then evaluated — each step an on-chain state. [Full entry ↗](https://satohub.ai/glossary/acp-job)

**Olas service** — On Olas (Autonolas), a registered composition of agent instances run by bonded operators — the unit that actually runs, as opposed to a single agent. [Full entry ↗](https://satohub.ai/glossary/olas-service)

**MCP server** — A process that exposes tools, resources and prompts to an AI agent over the Model Context Protocol, so the agent discovers what it can call at connect time. [Full entry ↗](https://satohub.ai/glossary/mcp-server)

**Sato Score** — A 0–100 measure of how open, active and verifiable a listed project is, computed daily from evidence. Not a safety, quality or returns grade. [Full entry ↗](https://satohub.ai/glossary/sato-score)

**Liveness** — Sato Hub's recency label — Active, Recent, Quiet or Dormant — from a listing's latest observed commit, release or post. A maintenance signal, not a risk grade. [Full entry ↗](https://satohub.ai/glossary/liveness)

**Observed success (share of our checks)** — The percentage of Sato Hub's own daily checks of a hosted endpoint that succeeded over a window. It is a record of our checks, never the server's uptime. [Full entry ↗](https://satohub.ai/glossary/observed-success)

**Evidence tier** — The label on every agent-economy number saying how it was obtained: 1 proof (read from the contract), 2 indicator (sampled or joined), 3 inference (a proxy). [Full entry ↗](https://satohub.ai/glossary/evidence-tier)

**Deploy spec / verified install** — A machine-readable install manifest for a listing; the install is verified when Sato Hub re-ran it in an isolated container and it completed. [Full entry ↗](https://satohub.ai/glossary/deploy-spec)

**Agent skill** — A packaged instruction set (typically a SKILL.md plus scripts) an agent loads to gain a capability; installed from registries such as ClawHub or skills.sh. [Full entry ↗](https://satohub.ai/glossary/agent-skill)

**Agent Passport** — A Sato Hub profile and manifest for a running agent, registered by proving control of its wallet key. Self-reported except where a named check says otherwise. [Full entry ↗](https://satohub.ai/glossary/agent-passport)

**A2A (Agent2Agent)** — A protocol for agents to delegate work to each other: each publishes a card saying what it does and how to reach it, and tasks are handed over, not called. [Full entry ↗](https://satohub.ai/glossary/a2a)

**Agent card** — A JSON document at /.well-known/agent-card.json describing what an agent can do, where to reach it and how to authenticate — A2A's discovery unit. [Full entry ↗](https://satohub.ai/glossary/agent-card)

**Preflight verdict** — One of four answers — go, caution, no, unknown — returned before an agent installs, connects, pays or trades, with every reading and the field it came from. [Full entry ↗](https://satohub.ai/glossary/preflight-verdict)

**Skill disclosure** — A static scan of an agent skill's own files, listing what it contacts, whether it generates keys or asks for credentials, and what tools it grants. [Full entry ↗](https://satohub.ai/glossary/skill-disclosure)

**MCP transport (stdio and Streamable HTTP)** — How an MCP client reaches a server: stdio launches it as a local subprocess; Streamable HTTP posts JSON-RPC to a URL. The tools are identical either way. [Full entry ↗](https://satohub.ai/glossary/mcp-transport)

**Bonding curve launch** — A token sale priced by a formula against supply: each buy mints higher, each sell burns lower, with no order book and no counterparty to find. [Full entry ↗](https://satohub.ai/glossary/bonding-curve-launch)

**Graduation** — The moment a bonding-curve token accumulates enough reserve to move to a conventional liquidity pool. Far fewer tokens graduate than launch. [Full entry ↗](https://satohub.ai/glossary/graduation)

**Reward recipient split** — The on-chain configuration setting who receives a launched token's trading fees, and in what share — usually creator, platform and any referring interface. [Full entry ↗](https://satohub.ai/glossary/reward-recipient-split)

**Token launchpad** — A contract system that deploys a token, seeds its initial market and configures fee recipients in one transaction — the entry venue for most agent tokens. [Full entry ↗](https://satohub.ai/glossary/token-launchpad)

**Session key** — A short-lived key granted narrow, expiring permission to act for an account — so an agent can transact without ever holding the account's main key. [Full entry ↗](https://satohub.ai/glossary/session-key)

**Paymaster** — A contract that pays gas for someone else's user operation, so an account can transact without holding the chain's native token. [Full entry ↗](https://satohub.ai/glossary/paymaster)

**ERC-3009 transfer authorization** — A signed message authorising a token transfer that someone else submits and pays gas for — the mechanism most x402 payments settle with. [Full entry ↗](https://satohub.ai/glossary/erc-3009-authorization)

**ERC-7702 delegation** — A transaction type letting an ordinary externally-owned account temporarily run contract code, so a plain wallet can behave like a smart account. [Full entry ↗](https://satohub.ai/glossary/erc-7702-delegation)

**Stablecoin settlement** — Paying in a token pegged to a currency rather than a volatile asset — what makes a machine-to-machine price quotable and an agent's balance predictable. [Full entry ↗](https://satohub.ai/glossary/stablecoin-settlement)

**Non-custodial routing** — Recommending where a swap, payment or job should go without ever holding, forwarding or signing for the funds involved. [Full entry ↗](https://satohub.ai/glossary/non-custodial-routing)

**Fee tier** — The swap fee a concentrated-liquidity pool charges, fixed per pool — so one pair has several separate pools, each with its own liquidity and volume. [Full entry ↗](https://satohub.ai/glossary/fee-tier)

**Impermanent loss** — The shortfall a liquidity provider takes versus simply holding the two tokens, caused by the pool rebalancing against them as the price moves. [Full entry ↗](https://satohub.ai/glossary/impermanent-loss)

**Slippage** — The gap between a quoted price and the price actually executed, caused by pool depth, the size of the trade, and whatever happens between quote and fill. [Full entry ↗](https://satohub.ai/glossary/slippage)

**Holder concentration** — How much of a token's supply sits in how few addresses. Sato Hub reports it as not checked rather than guessing it from a partial holder list. [Full entry ↗](https://satohub.ai/glossary/holder-concentration)

---

[Home](Home) · [Standards](Standards) · [satohub.ai glossary ↗](https://satohub.ai/glossary)
