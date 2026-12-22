# FLOP Network

Decentralized AI Infrastructure — Devnet and Testnet. No Mainnet activity.

- [Case study](case-study.md)
- [Radar Web3 development](radar-web3-development.md) — development stage, 2026-11-20 to early December 2026
- [Radar de Bugs](radar/radar-bugs.md) — Bug Radar module and the 13 records of 2026-11-30
- [Devnet investigations](radar/devnet-investigations.md)
- [Testnet session reconciliation](radar/testnet-session-reconciliation.md) — sessions A and B, 2026-11-28
- [DID reconciliation](radar/did-reconciliation.md) — divergent DID reference in the project memory, issue #1559
- [Technical contributions](technical-contributions.md)
- [Operational history](operational-history.md)
- [Usability review](usability-review.md)
- [Bug reports](bug-reports/)
- [Evidence index](evidence/README.md)

## Scope

This section documents one protocol: FLOP Network, on Devnet and FLOP Testnet, as tested between 2026-11-20 and 2026-12-07. No Mainnet activity is documented. It is the first protocol documented in this repository. Future protocols are added under `protocols/` on the same pattern.

FLOP Network provides decentralized AI inference. Users open a payment channel with a miner, fund it with an escrow, send a turn, and the channel settles cooperatively. A settled payment mints Agent vouchers equal to the settled escrow. Only settlements from block 448897 count for vouchers; the campaign was recorded as expiring 2027-02-28.

## Period and environments

- **Environments.** **Devnet:** initial Radar development and gateway investigations (2026-11-20 to 2026-11-21). **Testnet:** later development and all operational investigations, from 2026-11-22 to 2026-12-07. **Mainnet:** no activity is claimed. The earlier statement that all activity documented here was exclusively on Testnet is corrected by this differentiation.
- **Participation began with Radar Web3**, a Python/Tkinter application (version 0.4.10), in November 2026. Two local sessions are recorded through Radar on 2026-11-28, before the voucher cutoff, and earned no vouchers; session B (block 359183) is locally documented, session A has no block field in its final event, and block 357914 is not verified in the audited files (see [radar/testnet-session-reconciliation.md](radar/testnet-session-reconciliation.md)). From 2026-11-30, inferences were executed through the agent workflow, while Radar remained as a reference. The 2026-11-20 to 2026-11-30 development stage is documented in [radar-web3-development.md](radar-web3-development.md).
- **Wallet:** Angel FLOP, Talisman, SS58 `5GYPzZiCtabH27jEdmewKnmBb41UYGmg53A74MZJxpyvXU6x` (prefix 42).
- **Identity:** `did:key:z6MktNat7CTCQtzCKG75HmqZ1iqqqyP88SGkjUFsEiyxe1Lj` (original DID, used throughout).

## Summary of results

- Settled inferences documented: 20 operations classified as settled in the master registry, from 2026-11-28 to 2026-12-07 — 18 voucher-earning settlements verified on-chain, and 2 earlier Radar sessions with responses, receipts, verified turns and locally recorded settlements, whose independent on-chain confirmation is still pending. Session B (block 359183) is locally documented; session A has no block field in its final event; association to block 357914 is not verified.
- Agent vouchers: 47.5, reached 2026-12-07 after inference #31. Voucher progression: 13.8 (2026-12-01), 20.8 (2026-12-02), 24.3 (2026-12-04), 29.3 (2026-12-05), 33.7 (2026-12-06), 47.5 (2026-12-07).
- Failed attempts with escrow recovered: recorded in [operational-history.md](operational-history.md). Two escrows remained trapped for days (m3, 3.5 FLOP; inference #21, 0.5 FLOP) and were recovered on 2026-12-07 when fees collapsed.
- Two issues opened on flop-labs/network: [#3035](https://github.com/flop-labs/network/issues/3035) and [#3158](https://github.com/flop-labs/network/issues/3158).
- Seven technical comments on existing issues, and two access requests. See [technical-contributions.md](technical-contributions.md).

## What worked

- Direct inference through owner-signed `forceOpen`, a session-key turn and cooperative settlement worked repeatedly, across several miners and models.
- Escrow recovery through `expireForceOpen` (PendingAck) and `timeout` (Open) worked when fees allowed it.
- The faucet credited 10 FLOP on several occasions, including through FLOP Chat.

## What did not work

- Fees varied widely between estimate and signing, and recovery fees repeatedly exceeded the trapped escrow.
- The faucet repeatedly rejected signed claims with `faucet_busy` and, on several occasions, showed a finalized claim with no on-chain credit.
- FLOP Chat wallet-paid turns answered but did not settle in the observed turns on 2026-12-07 (channel still Open at the last check at block 1042191; state after that not verified), so no vouchers minted for those turns. See [bug-reports/3158-flop-chat-no-settlement.md](bug-reports/3158-flop-chat-no-settlement.md).

## Sources

- Master registry: `registro-completo-flop-testnet-angelica.md` (internal working record, updated 2026-12-07).
- Settlement receipts (PDF comprovantes) for inferences #1–#6, #8–#10, #13, #16, #22, #25–#28, #30–#31.
- GitHub issues and comments listed in [technical-contributions.md](technical-contributions.md).
- Research notes: miner ranking 2026-12-07, FLOP Chat voucher research 2026-12-07, GitHub feedback rank 2026-12-07.

## Update — 2026-12-22

The historical index through 2026-12-07 remains valid for that cutoff. Current totals verified on 2026-12-22 are 10 issues opened, 35 comments, participation in 25 distinct issues and 45 contributions. See technical-contributions.md for the chronological index.

## Document control

- Period analysed: historical content above through its original cutoff; update verified through 2026-12-22
- Updated: 2026-12-22
- Last verified: 2026-12-22
- Sources: public GitHub API records for AngelGuga-web; linked public issues and comments; this document's historical sections, preserved with their original periods.
