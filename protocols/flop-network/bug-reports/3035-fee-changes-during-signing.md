# Bug Report — Fee changes during signing and rescue window closes before signing

- **Date:** 2026-12-06
- **Environment:** FLOP Testnet. Polkadot.js Apps, Talisman wallet, Angel FLOP.
- **GitHub issue:** [#3035](https://github.com/flop-labs/network/issues/3035) — "Fee changes during signing and rescue window closes before signing", opened by AngelGuga-web, 2026-12-06.
- **Known state as of 2026-12-08:** Open. No labels at last check. No team response documented. No fix documented.

## Context

On FLOP Testnet, opening a compute channel (`forceOpen`) and recovering a trapped escrow (`expireForceOpen` / `timeout`) are separate signed transactions. The fee for each is estimated before signing and charged at execution. During 2026-12-04 to 2026-12-06, fees were highly volatile, and the window in which a recovery was affordable could close between the estimate and the signature.

## Expected behaviour

- The fee shown before signing should predict, within a narrow range, the fee actually charged.
- A recovery that is affordable at the time it is prepared should remain affordable long enough for the user to sign it.

## Observed behaviour

- **2026-12-06, inference #26 (edge-39, escrow 4.4 FLOP):** the Polkadot.js modal showed a fee of 4.9623 FLOP; Talisman showed an estimated fee of 3.543 FLOP for the same transaction. The inference settled, but the fee actually paid was not recorded as a single verified figure in the master registry; the discrepancy between the two displays is the documented fact.
- **2026-12-04, inference #24 (edge-40, intended escrow 2.5 FLOP):** the fee rose during signing; ~1.53 FLOP was charged, the transaction failed, and no channel was created. Balance after: 2.1288 FLOP, nonce 49.
- **2026-12-05, m3 attempt (escrow 3.5 FLOP):** the first signing screen showed a fee of 5.7667 FLOP and was cancelled before signing; the second showed 1.4464 FLOP and was signed. The miner never acknowledged the channel.
- **Recovery windows closing:** the fee to recover the m3 escrow (3.5 FLOP) was 0.655 FLOP at block 880097 (below the free balance of 0.671 FLOP, above the 0.60 FLOP alert threshold), then rose to 2.73 FLOP. Overnight it fell below 0.60 FLOP twice (0.533 at block 885542, 0.512 at block 898385) and had already risen to ~0.78 and ~0.865 FLOP by the time of re-check. No recovery was signed. On 2026-12-06 at block 961170 the estimated recovery fee was 4.90 FLOP, above the escrow and the free balance (0.9726 FLOP).
- **Recovery fees exceeding the escrow, generally:** on 2026-12-04 the estimated fee to recover the #21 escrow (0.5 FLOP) reached ~12.39 FLOP and the Radar channel (0.1 FLOP) ~13.04 FLOP.

## Reproduction steps

1. Prepare a `forceOpen` or `expireForceOpen` transaction on FLOP Testnet during a period of high fee volatility.
2. Note the fee estimate shown in Polkadot.js Apps and in Talisman.
3. Sign the transaction.
4. Compare the fee charged on-chain with both estimates, and re-check the recovery fee estimate a few blocks later.

Reproduction depends on network fee conditions at the time; on 2026-12-07 fees collapsed to ~0.007–0.014 FLOP and the same recoveries executed cheaply, which is consistent with a fee-multiplier problem rather than a constant fee.

## Evidence

- Inference #26 settlement: block 960430, tx `0xb2518f575bf210d25578fd94d2096eef32974a4cc55a05ee013210c7536bec1a`, miner paid 3.74 FLOP, burned 0, vouchers 29.3 → 33.7.
- Inference #24: no channel created; ~1.53 FLOP charged; balance 2.1288 FLOP, nonce 49, 2026-12-04.
- m3 channel: `0xe7a02734b7f3011d20ec16013b8afb3885093c5b0354636015d6cc14628749a0`, opened block 874271, never acknowledged, recovered 2026-12-07 for 0.0074 FLOP.
- Related comment on #2766, 2026-12-04: fee variation during signing prevented continuity despite optimized miner selection.

![Talisman approval screen for a ComputeChannel force_open, showing an estimated fee of 3.543 FLOP, with Cancel and Approve buttons.](../evidence/screenshots/talisman-force-open-estimated-fee-3-543-flop-undated.png)
*Figure: Talisman approval screen, date not confirmed. The image shows an estimated fee of 3.543 FLOP for a ComputeChannel force_open. The image alone does not prove which transaction was approved or that the fee changed; the 3.543 FLOP figure matches the Talisman display recorded for inference #26 on 2026-12-06 in the Observed behaviour section, where Polkadot.js showed 4.9623 FLOP for the same transaction.*

## Impact for the user

- A user can lose the fee for a failed opening and receive nothing in return.
- A recovery that is affordable for minutes can become unaffordable before the user can sign, leaving the escrow trapped for days. The m3 escrow (3.5 FLOP) and the #21 escrow (0.5 FLOP) were trapped from 2026-12-05 and 2026-12-02 respectively until 2026-12-07.
- The user cannot plan a purchase: the cost is not known until after signing.

## Possible causes

Hypothesis, not proven: the fee multiplier reacts to congestion and changes faster than the signing flow, and the estimates shown by different interfaces are computed at different times or with different assumptions. This was not established by the investigation.

## Suggestions

- Hold the displayed fee for the duration of the signing flow, or cap the fee and abort the transaction if the cap is exceeded.
- Show a single fee figure, consistent between Polkadot.js Apps and the wallet.
- Do not charge a fee for a failed channel opening, or refund it.
- Give the user a visible, time-bounded recovery window with the fee locked for that window.

## Known state

Open as of 2026-12-08. No team response or fix documented.

## Update — 2026-12-22

This historical report remains tied to its original period. Later opening-fee evidence, including the 2026-12-22 comment, is indexed in technical-contributions.md and discussed in #4089.

## Document control

- Period analysed: historical content above through its original cutoff; update verified through 2026-12-22
- Updated: 2026-12-22
- Last verified: 2026-12-22
- Sources: public GitHub API records for AngelGuga-web; linked public issues and comments; this document's historical sections, preserved with their original periods.
