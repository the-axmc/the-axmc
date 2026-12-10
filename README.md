# andlopvic

CTO at GoMarket. Founder of [axmc](https://axmc.xyz).

I build prediction-market infrastructure on Solana: order books, settlement, and the oracles that decide outcomes.

## Current work

### axmc

An oracle for questions a price feed cannot answer: who said what, what happened, what a document says. Anyone, person or AI agent, posts an answer with a bond behind it. If nobody objects within the challenge window, it settles. If someone does, a staked court rules by commit-reveal vote, with appeals to a larger panel.

- Five Solana programs in Rust/Anchor: oracle, staking, court, cross-chain emitter and a reference market
- A `no_std` protocol core with no dependencies, shared by the programs and a WebAssembly build
- An attack simulator that generates the protocol's spec and economics: 13 scenarios, 29 invariants, none open
- Final answers issued as typed receipts over Wormhole, verified on EVM chains by a Solidity contract
- No protocol token

[Site](https://axmc.xyz) · [App](https://app.axmc.xyz) · [Docs](https://docs.axmc.xyz)

### GoMarket

A prediction market on Solana. I lead engineering and the migration from an LMSR automated market maker to a central limit order book: an on-chain exchange program, off-chain matching and settlement services, external security audits, and market-maker onboarding.

- Technical review of every change to the exchange
- A public WebSocket market-data feed, written in Rust
- A market-maker bot, written in Python

## Selected projects

| Project | Description |
| --- | --- |
| [Cairox](https://github.com/the-axmc/Cairox) | Prediction market protocol native to Starknet |
| [conclave](https://github.com/the-axmc/conclave) | Multi-agent decision engine with structured debates, scored plans and probability traces |
| [BarnLend](https://github.com/the-axmc/BarnLend) | Lending against tokenized real-world collateral, with a median oracle and per-asset risk curves |
| [zk-coupon](https://github.com/the-axmc/zk-coupon) | Zero-knowledge proof of allowlist membership, built with Circom and SnarkJS |

## Stack

**Languages:** Rust, TypeScript, Python, Solidity, SQL
**On-chain:** Solana (Anchor), EVM (Foundry), Wormhole
**Off-chain:** Node.js, Django, PostgreSQL, Redis, gRPC, WebSockets, AWS

## Contact

[LinkedIn](https://linkedin.com/in/andlopvic) · [X](https://x.com/andlopvic)
