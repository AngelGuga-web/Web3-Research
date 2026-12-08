# Web3 Research

Public research record of Angel — Web3 & DeFi | Product Research · User Experience · Functional Testing · Protocol Analysis · Technical Documentation

Profile: [AngelGuga-web](https://github.com/AngelGuga-web)

## About this repository

This repository is the working record for investigations, functional tests, usability analyses and technical contributions in Web3.

It is updated as new investigations are documented. Contributions are grouped by protocol, so new protocols can be added without reorganizing the structure.

## Research & Testing Methodology

- Testing under real-world usage conditions.
- Usability and user experience evaluation.
- Investigation of operating mechanisms.
- Comparison between expected and observed behavior.
- Identification and reproduction of failures.
- Collection of evidence and operational metrics.
- On-chain validation of results, when applicable.
- Documentation of successful and unsuccessful operations.
- Identification of opportunities for functional and operational improvements.

## Protocols

### FLOP Network — Decentralized AI Infrastructure

November 2026 – present.

- Procurement and validation of decentralized artificial intelligence compute.
- Functional testing of payment channels, escrows and settlements.
- Investigation of fees and operational costs.
- Analysis of resource distribution mechanisms.
- Investigation of inconsistencies between interfaces and blockchain.
- Validation of transactions and on-chain results.
- Documentation of failures and improvement suggestions.

#### Technical investigation issues

- [#3035 — Fee changes during signing and rescue window closes before signing](https://github.com/flop-labs/network/issues/3035) — 2026-12-06. Fee variation between estimate and signing, with the rescue window closing before signing.
- [#3158 — FLOP Chat: wallet-paid turns answer but never settle, so no Agent vouchers mint](https://github.com/flop-labs/network/issues/3158) — 2026-12-07. Wallet-paid turns in FLOP Chat answer but never settle, with no voucher minting.

#### Contributions to existing issues

- [#1338](https://github.com/flop-labs/network/issues/1338#issuecomment-7253770875) — Direct inference with cooperative settlement, 2026-11-29.
- [#1338](https://github.com/flop-labs/network/issues/1338#issuecomment-7281151545) — Channels opened without miner acknowledgement, 2026-11-30.
- [#1338](https://github.com/flop-labs/network/issues/1338#issuecomment-7315535816) — First settlement below 3.5 FLOP, 2026-12-01.
- [#2203](https://github.com/flop-labs/network/issues/2203#issuecomment-7327521137) — Measured `faucet_busy` rejection pattern, 2026-12-01.
- [#2203](https://github.com/flop-labs/network/issues/2203#issuecomment-7373913652) — Faucet page showing a finalized claim, with no on-chain credit, 2026-12-03.
- [#2766](https://github.com/flop-labs/network/issues/2766#issuecomment-7410180214) — High fees and variation during signing, 2026-12-04.
- [#2675](https://github.com/flop-labs/network/issues/2675#issuecomment-7437536078) — Demand blocked by fees, faucet queue and chat error, 2026-12-05.

#### Complementary operational records

- [#584 — access: Existing Devnet wallet, gateway allowance restoration](https://github.com/flop-labs/network/issues/584) — 2026-11-22.
- [#1559 — access: Testnet gateway allowance, Radar Web3 / Qwen3-14B](https://github.com/flop-labs/network/issues/1559) — 2026-11-26.

## Structure

- `README.md` — index of this research record.
- Future protocols, case studies and investigations will be added under their own sections, grouped by protocol.
