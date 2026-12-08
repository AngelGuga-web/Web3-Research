# FLOP Network — Case Study

Decentralized AI Infrastructure, FLOP Testnet. Period analysed: 2026-11-22 to 2026-12-07. **Scope of this case study:** Testnet only. Devnet work is documented separately in [Radar Web3 development](radar-web3-development.md) and [Devnet investigations](radar/devnet-investigations.md); no mainnet activity is claimed.

## Protocol description

FLOP Network is a decentralized AI inference network. A user (or their agent) buys compute from a miner by opening a payment channel, locking an escrow, sending an inference turn, and settling the channel cooperatively. The miner receives 85% of the escrow; 15% goes to validators, as observed in the settlement receipts in this record (miner paid 85% of each escrow, 0 burned, in every settled inference listed in the evidence index). A settled payment mints Agent vouchers equal to the settled escrow, for settlements from block 448897, as stated in the published voucher rule. The campaign was recorded as expiring 2027-02-28. These rules are stated as observed in the period 2026-11-28 to 2026-12-07; they are not claimed to apply unchanged outside that period.

Access to testnet funds is through a faucet: 10 FLOP per 24 hours, after the previous grant has been spent. FLOP Chat (chat.flop.network) is a chat interface that can request the faucet grant and run wallet-paid inference turns.

![FLOP Testnet faucet page on 2026-11-30, showing the claim included, a 10 FLOP refill grant, a 24-hour cap of 10 FLOP and operator limits.](evidence/screenshots/flop-faucet-claim-included-2026-11-30.png)
*Figure: FLOP Testnet faucet, 2026-11-30, 09:20. The image shows the faucet interface state at that time. Whether a claim shown on the page reached the chain was checked separately on-chain and is recorded in the evidence index.*
## Objectives of the investigation

- Test whether a persistent, hands-on user could buy inference directly, settle it, and earn vouchers, using the product's own interfaces and the faucet.
- Measure the real cost of an inference: escrow, opening fee, recovery cost when a miner does not acknowledge, and the gap between fee estimates and fees charged.
- Identify where the user journey breaks: faucet, miner acknowledgement, settlement, and voucher minting.
- Document both working paths and failures, with on-chain evidence.

## Context and environments

- **Network:** FLOP Testnet only. Genesis `0x918abd58fb16306b30ef3886514cfaebffecb4de43e82b6f8ec4795c43cfd800`. RPC `wss://testnet.flop.network`. Explorer: Flopscan (`testnet.flopscan.io`).
- **Wallet:** Angel FLOP, Talisman, SS58 `5GYPzZiCtabH27jEdmewKnmBb41UYGmg53A74MZJxpyvXU6x` (prefix 42).
- **Tools used:** Talisman, Polkadot.js Apps, Flopscan, FLOP Chat, GitHub, Radar Web3 (application, v0.4.10 as the documented base, with sources modified until 2026-11-30, used for the first settlements on 2026-11-28 and as a reference thereafter); on-chain queries, miner preflight checks, parameter preparation, SDK session handling (`@flop-labs/sdk` 0.13.1), and drafting. Every transaction was signed in Talisman.
- **Models tested:** Qwen3-4B, Qwen3-8B, Qwen3-14B.

## Methodology applied

The [research and testing methodology](../../methodology/research-and-testing.md) was applied: real-world usage conditions, expected vs observed behaviour, measurements at the time of the test, and on-chain verification of every settlement, balance and channel state. Facts, hypotheses and interpretations are kept apart in this document.

## Tests performed

- **Direct inference (conventional flow):** owner-signed `forceOpen`, turn sent with a journaled session key, cooperative settlement. 18 voucher-earning settled inferences documented, verified on-chain (see [operational-history.md](operational-history.md)). Two earlier Radar sessions are counted separately below; their independent on-chain confirmation is still pending.
- **Miner selection research:** before each attempt, recent settlements, calibration, readiness and minimum escrow were checked; cheaper and new miners were tried when viable.
- **Faucet claims:** signed API claims, the faucet web page, and FLOP Chat, across 2026-11-30 to 2026-12-07.
- **FLOP Chat test:** wallet-paid turns on 2026-12-07, with voucher balance checked on-chain before and after.
- **Escrow recovery:** `expireForceOpen` for channels past their acknowledgement deadline, and `timeout` for expired open channels.

## Results obtained

- **Settlements:** 20 operations classified as settled in the master registry, 2026-11-28 to 2026-12-07 — 18 voucher-earning settlements verified on-chain, and 2 earlier Radar sessions with responses, receipts, verified turns and locally recorded settlements, whose independent on-chain confirmation is still pending. The two Radar sessions of 2026-11-28 predate the voucher cutoff (block 448897) and earned none. Session B (block 359183) is locally documented; session A has no block field in its final event; association to block 357914 is not verified in the audited files (see [radar/testnet-session-reconciliation.md](radar/testnet-session-reconciliation.md)). MinerPaid for the 2026-11-28 sessions is 2.975 FLOP only if the diary unit has 18 decimals. No generic claim is made here that all 20 settlements were verified on-chain.
- **Vouchers:** 47.5 by 2026-12-07, after inference #31. Progression: 13.8 (2026-12-01), 20.8 (2026-12-02), 24.3 (2026-12-04), 29.3 (2026-12-05), 33.7 (2026-12-06), 47.5 (2026-12-07).
- **Most reliable miner in the recorded operations:** technocore-01 (Qwen3-14B), 5 settled out of 5 attempts (#16, #27, #28, #30, #31), minimum escrow proved at 2.5 FLOP.
- **Other settled miners:** m16 (3 of 3 settled direct inferences on 2026-11-30, #1–#3, Qwen3-14B; a later m16 attempt on 2026-12-02 had its turn refused repeatedly and its escrow recovered, so m16 is not 3 of 3 across all attempts), novo 8B (5 settled, then stopped acknowledging), edge-39 (2 of 2 settled attempts), ada-02 (1 of 3 attempts), lafourb (1 of 3), edge-37 (1 of 1).
- **Model replies:** Qwen3-14B replies were repeatedly garbled or off-prompt (an "OKX" pattern unrelated to the prompt); Qwen3-8B replies were coherent Portuguese but also off-prompt, and deterministic — the same prompt produced the same reply word for word across inferences #5, #6, #8 and #9. This is an observed fact about the replies received; it is not a claim about the models in general.
## Difficulties encountered

- **Fee volatility.** Opening fees estimated at ~0.009 FLOP on 2026-12-07 were, on other days, estimated at 1–7 FLOP and charged at 1.5–5 FLOP, sometimes exceeding the escrow. Inference #24 (2026-12-04) charged ~1.53 FLOP and failed with no channel created. Inference #26 (2026-12-06): the fee shown at signing was 4.9623 FLOP in Polkadot.js and 3.543 FLOP in Talisman for the same transaction. Those are two different displayed figures; the fee actually paid was not recorded as a single verified figure in the master registry, so no single fee-paid figure is claimed here. Estimated fee, fee shown at signing, and fee actually paid are three distinct values and are kept distinct in this record.
- **Miner acknowledgement failures.** A green preflight did not guarantee acknowledgement. Miners that failed to acknowledge included q4b-01, ada-02 (twice), m36, lafourb, edge-23, m3 and flopturnriver (#29, despite a 0.94–0.95 network success rate that day).
- **Trapped escrows.** The m3 escrow (3.5 FLOP, from 2026-12-05) and the #21 escrow (0.5 FLOP, from 2026-12-02) could not be recovered for days because recovery fees exceeded the escrow (up to ~12–13 FLOP estimated on 2026-12-04). Both were recovered on 2026-12-07 when fees collapsed to ~0.0074 and ~0.01 FLOP.
- **Faucet access.** Repeated `faucet_busy` rejections (HTTP 503) while the faucet showed funds and a nearly empty grant queue; a finalized claim shown on the page with no on-chain credit, on 2026-12-01, 2026-12-03 and 2026-12-06.
- **FLOP Chat settlement failure.** Two wallet-paid turns answered on 2026-12-07 but did not settle in the observed turns; the channel was still Open at the last check at block 1042191 and its state after that was not verified; vouchers stayed at 38.7. See the bug report.

## Problems identified

Documented individually in [bug-reports/](bug-reports/):

1. Fee changes during signing, and the rescue window closing before signing ([#3035](https://github.com/flop-labs/network/issues/3035)).
2. FLOP Chat wallet-paid turns answer but did not settle in the observed turns on 2026-12-07, so no Agent vouchers minted for those turns ([#3158](https://github.com/flop-labs/network/issues/3158) — the issue title is quoted verbatim).
3. Faucet returns HTTP 503 `faucet_busy` while healthy and funded (reported in [#2203](https://github.com/flop-labs/network/issues/2203)).
4. Faucet page shows a finalized claim with no on-chain credit (reported in [#2203](https://github.com/flop-labs/network/issues/2203)).

## Successful experiences

- Direct inference worked end to end, repeatedly, with cooperative settlement and a verifiable receipt.
- Escrow recovery worked when fees allowed it, and recovered funds returned to the wallet in full apart from the recovery fee.
- The faucet did credit 10 FLOP on several occasions, including through FLOP Chat on 2026-12-04 and 2026-12-07.
- Miner selection research, preflight checks and calibration checks gave a usable basis for choosing miners, even though they could not guarantee acknowledgement.

## Suggestions for improvement

- Show the fee that will actually be charged before signing, and hold it for the duration of the signing flow, or cap the fee and abort the transaction if it is exceeded.
- Surface the 85/15 escrow split at the time of `forceOpen`.
- Publish each miner's minimum escrow, and keep it stable or versioned, instead of changing it without notice.
- Give the user a timeout or recovery path inside FLOP Chat for channels that do not settle.
- Make the faucet page's "finalized" state reflect an on-chain transfer, and do not reuse a nonce across repeated clicks.
- Show the voucher rule in the product: a voucher mints only on settlement, so an answered but unsettled turn earns nothing.

## Limitations

- Single-user, single-wallet study, on testnet, over 16 days. The results reflect that single-user scope, not a network-wide measurement.
- Network success rates quoted for miners are 24-hour aggregates from TrackingPort; they are averages, not guarantees for a single channel.
- The cause of the FLOP Chat non-settlement was not established; the mechanism described in the bug report is a hypothesis, not a proven cause.
- No team response or fix is documented for any of the four bugs as of 2026-12-08. Known states are recorded in each bug report.
- Ranking position after 47.5 vouchers was not measured. The last measured ranking was 2026-12-06: position 7,061–7,066 of 237,830 accounts, with 33.7 vouchers; top-1000 cutoff 137.8. This measurement is retained as an operational record.

## References

- [Technical contributions](technical-contributions.md)
- [Radar Web3 development](radar-web3-development.md) — development stage, including the 2026-11-28 settlements and the Devnet investigation
- [Radar de Bugs](radar/radar-bugs.md) — Bug Radar module and the 13 investigation records of 2026-11-30 (13 editorial records, not 13 independent bugs)
- [Devnet investigations](radar/devnet-investigations.md) — dated HTTP 429/402/524/401/404 errors
- [Testnet session reconciliation](radar/testnet-session-reconciliation.md) — sessions A and B, 2026-11-28
- [Operational history](operational-history.md)
- [Usability review](usability-review.md)
- [Evidence index](evidence/README.md)
- GitHub: flop-labs/network issues #3035, #3158, #2203, #1338, #2766, #2675.
