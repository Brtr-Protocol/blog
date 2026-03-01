---
title: 'Introducing Brtr Protocol'
description: 'Trade any token, on any chain. Zero slippage. No counterparty risk. Meet brtr — the cross-chain peer-to-peer OTC trading protocol built for the omnichain future.'
pubDate: 'Mar 01 2026'
tags: ['announcement', 'protocol']
---

## The Problem with Trading Today

Decentralized trading has come a long way, but the current state of on-chain execution still punishes traders in ways that the industry has quietly accepted as normal.

**Slippage eats into every large trade.** AMMs are elegant for small swaps, but the moment you need to move meaningful size, the math works against you. Price impact scales with order size, and the bigger the trade, the worse the fill. For anyone executing five, six, or seven-figure orders, this is not a rounding error — it is a tax.

**MEV is an invisible cost.** Sandwich attacks and frontrunning extract value from traders on every major chain. Your transaction sits in a public mempool, and sophisticated actors reorder it to profit at your expense. You see a worse price. They pocket the difference.

**Cross-chain trading is fragmented and risky.** Want to trade a token on Base for one on Optimism? Today, that means bridging assets, waiting for confirmations, swapping on the destination chain, and hoping nothing goes wrong along the way. Each step introduces fees, delays, and trust assumptions.

**OTC deals still rely on trust.** Walk into any trading Telegram group and you will find the same primitive setup: two strangers negotiating a price, one side sending first, and both hoping the other follows through. It works until it doesn't. And when it doesn't, there is no recourse.

These are not edge cases. They are structural problems baked into how on-chain trading works today. Brtr was built to fix them.

## What Brtr Is

Brtr is a cross-chain peer-to-peer OTC trading protocol. It lets any two parties trade any ERC-20 token, on any supported chain, at an exact agreed-upon price — with zero slippage, no counterparty risk, and no intermediaries.

Here is how it works at a high level:

1. **A seller creates an order.** They deposit tokens into a smart contract escrow and define their terms: what they are selling, what they want in return, and how much.

2. **A buyer fills the order.** They send the requested payment, and the protocol settles the trade atomically.

3. **Both sides receive exactly what was agreed.** No slippage. No price impact. No surprises.

For same-chain trades, settlement happens in a single transaction. For cross-chain trades, brtr uses [LayerZero V2](https://layerzero.network/) to coordinate a three-step atomic settlement across chains — without either party ever needing to bridge assets manually.

## Why This Matters

**Fixed-price execution.** When you agree on a price, that is the price you get. There is no AMM curve shifting under you, no MEV bot extracting value from your transaction. The price you see is the price you pay.

**Trustless settlement.** Both sides of every trade are secured by smart contract escrow. Neither party needs to trust the other, and neither party can walk away with the other's funds. The protocol enforces honest execution.

**Native cross-chain.** Brtr does not ask you to bridge and swap. You trade directly across chains. A seller on Base and a buyer on Optimism settle natively through LayerZero messaging, with the protocol handling all cross-chain coordination. This is not a wrapper around existing bridges — it is purpose-built omnichain infrastructure.

**Permissionless.** Any ERC-20 token on any supported chain can be traded from day one. There are no listing gates, no governance votes required, no waiting for liquidity pools to form. If the token exists on-chain, it can be traded on brtr.

## How Cross-Chain Settlement Works

Cross-chain is where brtr's architecture is most distinct. When a buyer fills an order that spans two chains, the protocol executes a three-message settlement flow:

1. **Fill Initiate** — The buyer's payment is locked in escrow on the source chain, and a LayerZero message is sent to the destination chain.

2. **Fill Confirmation** — The destination chain receives the message, releases the seller's escrowed tokens to the buyer, and sends a confirmation message back.

3. **Fill Finalization** — The source chain receives the confirmation and releases the buyer's payment to the seller. The trade is complete.

If any step fails or times out, built-in recovery mechanisms ensure both parties can reclaim their funds after a 30-minute timeout window. No assets are ever stuck in limbo.

## The Fee Model

Brtr keeps fees simple and transparent:

- **Sellers pay 0.5%** on the offer tokens
- **Buyers pay 0.3%** on the payment tokens
- **Listing and canceling orders is free**

There are no hidden fees, no gas token requirements beyond standard transaction costs, and no fee-on-withdrawal mechanics. For context, a $50K trade on a $2M AMM pool typically costs $2,500–$5,000 in slippage before MEV. The same trade on Brtr costs $400 total.

## What We Are Building Toward

Brtr is live on testnet today across four networks: Base Sepolia, Optimism Sepolia, Monad Testnet, and MegaETH. The full flow works end-to-end — order creation, same-chain settlement, cross-chain settlement via LayerZero, and order recovery.

Here is what has shipped so far:

- Core OTC smart contracts deployed and operational on testnet
- Pre-market trading contracts for collateral-backed, pre-TGE token trading
- Multi-chain indexer with real-time order tracking
- Full web interface for order creation, discovery, and settlement
- Cross-chain settlement E2E via LayerZero V2
- Documentation site and testnet faucet

Security audit and critical hardening work are underway now. Mainnet deployment on Base and Optimism is targeted for Q2 2026, followed by expansion to additional chains.

The roadmap includes:

- **Mainnet launch** on Base and Optimism
- **Expanded chain support** — Ethereum, Arbitrum, Polygon, Avalanche, and more
- **Pre-market trading** — collateral-backed allocation trading for tokens before TGE, with automatic settlement at launch
- **Governance token** with protocol fee sharing
- **Institutional API** and white-label infrastructure

We are building brtr to be the settlement layer for peer-to-peer trading across every chain. Not a DEX aggregator. Not another AMM. A purpose-built protocol for direct, trustless, cross-chain OTC execution.

## Get Involved

Brtr is live on testnet and open for the community to explore.

- Try the app at [brtr.world](https://brtr.world)
- Follow us on [X](https://x.com/brtrworld) for updates
- Join the [Discord](https://discord.gg/NVAk2aVt) to connect with the team
- Explore the code on [GitHub](https://github.com/brtr-protocol)

We are just getting started. Come trade with us.
