# andlopvic

CTO at GoMarket. Founder of [axmc](https://axmc.xyz).

I build prediction-market infrastructure on Solana: order books, settlement, and the oracles that decide outcomes. I care most about the parts where a mistake costs someone money, so I spend as much time trying to break a design as building it.

## Current work

**[axmc](https://axmc.xyz)** is an oracle for questions a price feed cannot answer. Answers are posted with a bond, and disputes go to a staked court.
- Five Solana programs in Rust/Anchor, with a Solidity verifier for EVM chains
- Every economic parameter is tested by an attack simulator: 13 scenarios, 29 invariants, none open
- No protocol token

**GoMarket** is a prediction market on Solana. I lead engineering and its move from an automated market maker to an on-chain order book, including the security audits and market-maker integrations.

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
