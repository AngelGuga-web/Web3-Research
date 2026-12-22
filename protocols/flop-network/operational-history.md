# Operational History — FLOP Network

Verifiable chronology of participation on FLOP Testnet, 2026-11-22 to 2026-12-07. This is a chronology, not a dump of private operational logs. Only dates, tests, miners, models, costs, escrows, fees, vouchers, failures, recoveries and their evidence are listed. Session seeds, private keys and internal journals are not included.

The 2026-11-20 to 2026-11-30 development stage is documented separately in [radar-web3-development.md](radar-web3-development.md); it is summarised here only where it intersects the operational chronology, to avoid duplicating its full content.

Wallet: Angel FLOP, `5GYPzZiCtabH27jEdmewKnmBb41UYGmg53A74MZJxpyvXU6x` (test wallet, published in full for independent verification). Identity: `did:key:z6MktNat7CTCQtzCKG75HmqZ1iqqqyP88SGkjUFsEiyxe1Lj`.

**Proof levels in this chronology:** 18 voucher-earning settlements were verified on-chain at the stated blocks. The 2 earlier Radar sessions of 2026-11-28 have responses, receipts, verified turns and locally recorded settlements; their independent on-chain confirmation is still pending. The total is 20 operations classified as settled in the master registry, not 20 settlements all verified on-chain. Channel states are stated as at the last verification noted; a historical state is not presented as necessarily current.

## 2026-11-22 — Access request

- Issue #584 opened: restoration of gateway allowance for an existing Devnet wallet.

## 2026-11-26 — Access request

- Issue #1559 opened: Testnet gateway allowance, Radar Web3 / Qwen3-14B. It contains a "DID identity reconciliation" section: a divergent DID reference found in the project memory, against the original operational DID `did:key:z6MktNat7CTCQtzCKG75HmqZ1iqqqyP88SGkjUFsEiyxe1Lj`. Full investigation: [radar/did-reconciliation.md](radar/did-reconciliation.md). The divergent reference was first provably recorded in the comparison of 2026-11-26 and then in the issue; its exact origin remains unknown, no second identity was shown to have been created or used, and no causal relation to HTTP 402 is established. The original identity, the Talisman wallet and the existing records were preserved. (Earlier in the chronology: on 2026-11-21 the original DID was required to be preserved exactly; on 2026-11-24 the DID was omitted from a faucet request because of a perceived divergence.)

## 2026-11-28 — First settlements, via Radar Web3

- Two local sessions, **A and B**, through Radar Web3, miner m16, Qwen3-8B, escrow 3.5 FLOP each. Both predate the voucher cutoff (block 448897) and earned no vouchers. Full reconciliation: [radar/testnet-session-reconciliation.md](radar/testnet-session-reconciliation.md).
  - **Session A** started 21:19:10 UTC, channel `0xebe224…`. Settlement matches channel A; a transaction hash and a miner amount are recorded; **no `block` field in its final event**.
  - **Session B** started 21:42:38 UTC, channel `0xdcd68…`. Settlement matches channel B; another transaction; state `Closed`; **`block: 359183`**.
  - Both final events record a `minerPaid` equivalent to 2.975 FLOP **if the unit has 18 decimals**; each preparation records escrow integer `3500000000000000000`. Check the scale against the protocol/extract before publishing definitive values.
  - **Block 357914 — not verified in the audited files:** no explicit reference to it was found in the two diaries. It remains mentioned in the request and in the master registry, but it is not proven by the files located.
  - **Filename divergence, partially clarified:** session B's file uses channel A's prefix in its name, but its events are internally coherent for B, and the pre-consolidation backup already contained channel B. Treat the filename as incorrect labelling; do not alter or rename the originals.
  - On-chain finalisation and receipt authenticity were **not** verified in the 2026-12-08 audit.
- Caveat: channel settlement is not, by itself, full proof of a validated inference response; see [radar-web3-development.md](radar-web3-development.md), section 13, for the distinction and for the materials still to be reconciled.

## 2026-11-30 — First direct inferences

- Faucet: 10 FLOP credited by manual browser request, block 461394, tx `0x7b9f76b9544f648a50fdbfa66cda7190ad41e6ccb55e84793548fc7434d6c1d9`. Balance after credit: 12.8601 FLOP.
- Inference #1, m16, Qwen3-14B, escrow 3.5, settled block 476652, tx `0x7983835bc425643d717fd6beca48ace92d3fa9d43b63d9a6eec0f25d2065c76a`, miner paid 2.975, voucher 3.5.
- Inference #2, m16, Qwen3-14B, escrow 3.5, settled block 478912, tx `0xacf1af5f60d56911cefb527b93505133fb363d4f2f832584d03d3c82d649842c`, miner paid 2.975, voucher 3.5.
- Inference #3, m16, Qwen3-14B, escrow 3.5, settled block 481324, tx `0x94a6648210723b5cfd58da682be5c24d297fb64f22b5d1f163e929be72474f7f`, miner paid 2.975, voucher 3.5.
- A Radar channel (escrow 0.1 FLOP, channel `0x0b5f22953d9785b7cf21e80a980041452306e2ba44c78ddc438d076e1e0f09e4`, opened block 456796) remained open without a validated turn. It was left parked; it was still Open at the last check on 2026-12-07. No later state was verified for this record.

## 2026-12-01 — Six settlements, faucet failures

- Inference #4, ada-02, Qwen3-14B, escrow 0.8, settled block 528990, tx `0xaf1a72a8cc51df89b94121a1ce19f9348c41e70ddd1b81f146dd0e2983d0dec6`, miner paid 0.68, voucher 0.8. First settlement below 3.5 FLOP.
- Failed attempts, escrow recovered: edge-15 (1.0 FLOP, turn refused, HTTP 402 `min_escrow`, minimum had risen to 3.5); q4b-01 (0.5 FLOP, never acknowledged); ada-02 second attempt (0.8 FLOP, never acknowledged).
- Inference #5, novo 8B, Qwen3-8B, escrow 0.5, settled block 541240, tx `0xd6c773735ec48ef9429c4f7535c1ebf6d8a6ffaa342aa745243593559d4ab0a1`, miner paid 0.425, voucher 0.5. First settlement for this miner, which had zero settlements before.
- Inference #6, novo 8B, Qwen3-8B, escrow 0.5, settled block 542323, tx `0x6d5475177933b76e21f5e45714f93d84a930d870386f91530b63bfe66448cd64`, miner paid 0.425, voucher 0.5.
- Inference #8, novo 8B, Qwen3-8B, escrow 0.5, settled block 554348, tx `0xffffb68feab282afa1f51ad623324a5330ab7a28f557112b68daf18d09e1b560`, miner paid 0.425, voucher 0.5. Vouchers 12.3 → 12.8.
- Inference #9, novo 8B, Qwen3-8B, escrow 0.5, settled block 555122, tx `0xcf89ec1c8ba169e416dd839e6933094c01300c9e19839ba72214a7ba301cd85b`, miner paid 0.425, voucher 0.5. Vouchers 12.8 → 13.3.
- Inference #10, lafourb, Qwen3-14B, escrow 0.5, settled block 556477, tx `0x4000107059cc5a9a6ac6f9238a1401794259f582effffc5c6029753804b8ba27`, miner paid 0.425, voucher 0.5. Vouchers 13.3 → 13.8. The first forceOpen attempt failed with `MeasuredRootRejected` because `measuredRoot` was sent as zero; only the fee (0.0116 FLOP) was charged.
- Faucet: signed API claims #1–#12 and a batch of 10 signed claims were all refused with HTTP 503 `faucet_busy`. The faucet page showed "delivered" without transferring anything, then a JSON error. A 10 FLOP refill was credited at ~19:15 (balance 10.0240 FLOP, nonce 21, block 552269); the exact mechanism of that credit was not established.
- Vouchers at end of day: 13.8.

## 2026-12-02 — Top-1000 threshold reached

- Failed attempts, escrow recovered: ada-01 (0.5 FLOP, never acknowledged); m16 (3.5 FLOP, turn refused repeatedly); novo 8B #14 (3.5 FLOP, never acknowledged); edge-08 (3.5 FLOP, turn refused); edge-12 (0.75 FLOP, turn refused); lafourb #18 (0.5 FLOP, never acknowledged); m36 (0.5 FLOP, never acknowledged).
- Inference #13, novo 8B, Qwen3-8B, escrow 3.5, settled block 590383, miner paid 2.975, voucher 3.5. Vouchers 13.8 → 17.3. Settlement transaction hash was not preserved in the master registry; see [evidence/README.md](evidence/README.md).
- Inference #16, technocore-01, Qwen3-14B, escrow 3.5, settled block 595096, tx `0x2d77f18ed6fefdb88037c6337ebb27f5713ebfb8de24c2e493ce22de25a5d89d`, miner paid 2.975, voucher 3.5. Vouchers 17.3 → 20.8, above the then top-1000 line of 20.0.
- Inference #21, miner07, Qwen3-8B, escrow 0.5: channel opened block 614363 and acknowledged, but the turn was refused — the miner required a minimum escrow of 8.5 FLOP. The 0.5 FLOP escrow stayed trapped in the expired channel; recovery attempts did not execute. Free balance at end of day: 0.0425 FLOP, nonce 45.
- FLOP Chat launched and tested: connection took 4 attempts; messages did not send; no model ready for wallet payment. Nothing charged.

## 2026-12-03 — Faucet, no credit

- Faucet page showed "Testnet claim finalized. View transaction" at ~06:29; on-chain balance checked twice, one minute apart, stayed 0.0425 FLOP, nonce 45. No credit.
- Comment published on #2203 documenting the above.
- FLOP Chat retested: no model ready for wallet payment; miners unavailable or busy. Nothing sent, nothing charged.
- Recurring faucet automation was cancelled at ~15:41.

## 2026-12-04 — Refill through FLOP Chat, inference #22

- Faucet: 10 FLOP credited through a ready-made FLOP Chat trigger, block 755491, tx `0xe68cfb2a08c653f42cc45de313504f16bcfa25902d0607128a20839774c1df08`. Balance 10.0425 FLOP, nonce 45.
- Inference #22, edge-37, Qwen3-8B, escrow 3.5, settled block 756726, tx `0x71e52a8373b28733763da83963386a81a8e968d67f43e2676c847e19ee6c0dad`, miner paid 2.975, voucher 3.5. Vouchers 20.8 → 24.3.
- Failed attempt: edge-23 (1.0 FLOP, never acknowledged); escrow recovered.
- Inference #24, edge-40, intended escrow 2.5: fee rose during signing; ~1.53 FLOP charged, transaction failed, no channel created. Balance after: 2.1288 FLOP, nonce 49.
- Comment published on #2766. Recovery fees for #21 (0.5 FLOP) and the Radar channel (0.1 FLOP) were repeatedly above the trapped amounts (up to ~12–13 FLOP estimated); no recovery attempted.

## 2026-12-05 — Inference #25, m3 trapped

- Faucet: 10 FLOP credited; balance 12.1288 FLOP, nonce 49. The exact mechanism of this credit was not established.
- Inference #25, edge-39, Qwen3-8B, escrow 5.0, settled block 872079, tx `0x8790e56c72f2fbefa8a236d142725f24c30273e6f0c6dcd7b1ec4d82e1118482`, miner paid 4.25, voucher 5.0. Vouchers 24.3 → 29.3.
- Attempt m3, Qwen3-8B, escrow 3.5, opened block 874271, never acknowledged by deadline 874871. Escrow trapped; recovery fee estimated up to 3.548 FLOP, above the escrow. Free balance after: 0.6707 FLOP, nonce 51.
- Comment published on #2675.

## 2026-12-06 — Inference #26, issue #3035

- Faucet: portal showed green without crediting; 10 FLOP were obtained through FLOP Chat on the third attempt. Credit confirmed on-chain, block 955357. Balance 10.6707 FLOP, nonce 51.
- Inference #26, edge-39, Qwen3-8B, escrow 4.4, settled block 960430, tx `0xb2518f575bf210d25578fd94d2096eef32974a4cc55a05ee013210c7536bec1a`, miner paid 3.74, burned 0, voucher 4.4. Vouchers 29.3 → 33.7. Free balance after: 0.9726 FLOP, nonce 52. Fee shown was 4.9623 FLOP in Polkadot.js and 3.543 FLOP in Talisman for the same transaction.
- Ranking measured on-chain, block 961225: position 7,061–7,066 of 237,830 accounts, 33.7 vouchers; top-1000 cutoff 137.8.
- Issue #3035 published.
- Recovery of the m3 escrow (3.5 FLOP) was still not viable: estimated fee 4.90 FLOP at block 961170.

## 2026-12-07 — Rescues, four settlements, FLOP Chat bug

- **Rescue m3:** fee collapsed to 0.0073719357 FLOP. The rescue was signed; channel `0xe7a02734b7f3011d20ec16013b8afb3885093c5b0354636015d6cc14628749a0` closed, block 1031033, fee paid 0.0074 FLOP. Free balance 0.9726 → 4.4652 FLOP, nonce 53.
- **Rescue #21:** fee 0.0140329057 FLOP. The rescue was signed; channel `0x9d9f05af57fb916ded2e3394b559448985c00997652f7a3e58f82bf383572a5a` closed, block 1031189, fee paid ~0.01 FLOP. Free balance 4.9512 FLOP, nonce 54.
- The Radar channel (0.1 FLOP) was left parked; Radar was not being used operationally at that time.
- Agent wallet top-up: 0.1 FLOP transferred from the agent wallet to Angel FLOP, fee 0.002724 FLOP, tx `0x92229e42639ce691c98055b5555ede84aa4e213ca8e4bad297177180dbba592b`. Returned the same day after the faucet credit.
- Inference #27, technocore-01, Qwen3-14B, escrow 2.5, settled block 1032585, tx `0xf410c77e2276f23a53de80764fbff04a84d867facd07c2cd9063339185b87d2d`, miner paid 2.125, voucher 2.5. Vouchers 33.7 → 36.2.
- Inference #28, technocore-01, Qwen3-14B, escrow 2.5, settled block 1033751, tx `0xf57d4b3be8948d3b382e4ad6f1c77b4163dd87a6e5639cdda41ee44ca7946b09`, miner paid 2.125, voucher 2.5. Vouchers 36.2 → 38.7.
- Faucet: 10 FLOP credited through FLOP Chat, tx `0x5a89cb4a4d2b108b85546d7d783c50afc12f467d4cda2572a93958343bd9e683`, block 1039097. About 0.98 FLOP held as chat inference funding. Free balance 9.049 FLOP, then 8.9463 FLOP after the 0.1 FLOP return, nonce 58.
- FLOP Chat test: two messages answered (Qwen3-4B), vouchers stayed 38.7, checked at blocks ~1039278 and ~1039460. Channel `0x04fc8490685884db5542a15ef854b6b93f4364b0cefaa9f938136390cf5eab5d`, escrow 0.5 FLOP, opened block 1039136, still Open at block 1042191, no settlement. Issue #3158 published 2026-12-07.
- Inference #29, flopturnriver, Qwen3-8B, escrow 4.4, opened block 1043016, never acknowledged by deadline 1043616 despite a network success rate of 0.94–0.95 that day. Escrow recovered via `expireForceOpen`, fee 0.0073719 FLOP; channel closed, free balance 8.93 FLOP, nonce 60.
- Inference #30, technocore-01, Qwen3-14B, escrow 4.4, settled block 1044598, tx `0x4640c69459438b59b609ceb2a09bbf6745eca61950f9d1be597c1bcc22d2078f`, miner paid 3.74, voucher 4.4. Vouchers 38.7 → 43.1.
- Inference #31, technocore-01, Qwen3-14B, escrow 4.4, opened block 1045689 (`openedAt`, not the forceOpen block), settled block 1046294, tx `0x8984e0fd1b86f743afd808d6e0b4486189077685018d57cd29d26af53be54554`, miner paid 3.74, voucher 4.4. Vouchers 43.1 → 47.5. Free balance 0.112 FLOP, nonce 62.
- Day total: 4 settlements, 13.8 vouchers (33.7 → 47.5).

## Totals

- Settled inferences: 20 as recorded in the master registry (18 earning vouchers, 2 pre-cutoff Radar settlements earning none). Of the two 2026-11-28 Radar sessions, session B (block 359183) is locally documented and session A has no block field in its final event; block 357914 is not verified in the audited files; on-chain reconciliation of both is still pending.
- Vouchers: 47.5 as of 2026-12-07.
- Free balance as of 2026-12-07: 0.112 FLOP, nonce 62.
- Open channels as of 2026-12-07: the FLOP Chat channel (0.5 FLOP, channel `0x04fc8490685884db5542a15ef854b6b93f4364b0cefaa9f938136390cf5eab5d`, opened 1039136, Open at last check block 1042191) and the parked Radar channel (0.1 FLOP, channel `0x0b5f22953d9785b7cf21e80a980041452306e2ba44c78ddc438d076e1e0f09e4`, Open at last check 2026-12-07). No later state was verified for this record.

## Update — 2026-12-22

The history above is preserved through its original cutoff. Later public evidence is indexed chronologically in technical-contributions.md and synthesized in case-study.md, including the 2026-12-22 comments on #4102, #3580 and #4089.

## Document control

- Period analysed: historical content above through its original cutoff; update verified through 2026-12-22
- Updated: 2026-12-22
- Last verified: 2026-12-22
- Sources: public GitHub API records for AngelGuga-web; linked public issues and comments; this document's historical sections, preserved with their original periods.
