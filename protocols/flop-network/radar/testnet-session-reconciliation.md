# Testnet Session Reconciliation — 2026-11-28

Companion document to [radar-web3-development.md](../radar-web3-development.md). This document reconciles, from the local diaries only, the two Testnet sessions of 2026-11-28. It is **not** an on-chain confirmation.

## Proof level

Labels used here: **projected**, **implemented in code**, **tested locally**, **observed on FLOP**. The diaries below are local documentary evidence. On-chain finalisation and receipt authenticity were **not** verified in the 2026-12-08 audit.

## The two sessions

Both sessions used model `qwen/qwen3-8b`. Both record the phases `initialized` → `prepared` → `signature_received` → `output_verified` → `settled`, one verified turn each, a receipt, and a response present in the final event. Their session, channel, receipt and transaction identifiers differ, although the preserved response text is identical. **Identical responses do not prove they are the same session, and do not justify merging them.** No proof was found that one session is a re-execution of the other.

| | Session A | Session B |
|---|---|---|
| Started | 2026-11-28, 21:19:10 UTC | 2026-11-28, 21:42:38 UTC |
| Channel (truncated) | `0xebe224…` | `0xdcd68…` |
| Model | `qwen/qwen3-8b` | `qwen/qwen3-8b` |
| Phases | All five, through `settled` | All five, through `settled` |
| Verified turn | One, in `output_verified` | One, in `output_verified` |
| Settlement | `settlement.channelId` matches channel A; a transaction hash and a miner amount are recorded. **No `block` field in that final event.** | `settlement.channelId` matches channel B; another transaction; state `Closed`; **`block: 359183`**. |

![Compute Channels table on 2026-11-30 showing the parked channel Open and two channels settled at 2.9750 FLOP paid to the miner each, with status "Witness only, not verified".](../evidence/screenshots/flop-compute-channels-settled-2026-11-30.png)
*Figure: Compute Channels table, 2026-11-30, 10:02. The image shows the parked channel Open and two channels settled at 2.9750 FLOP each. The settled rows carry the original status "Witness only, not verified"; this image does not by itself confirm those settlements on-chain, and the on-chain confirmation of the 2026-11-28 sessions is still pending, as stated in the Proof level section.*

## Amounts — conditional

Both final events record a `minerPaid` amount equivalent to **2.975 FLOP if the unit has 18 decimals**. Each preparation records an escrow integer of `3500000000000000000`. The scale and accounting interpretation must be checked against the protocol/extract before publishing definitive values. The values are therefore recorded here as conditional, not as final accounting.

## Filename divergence — partially clarified

The file for session B uses the channel prefix of **session A** in its name, but its `prepared`, `output_verified` and `settled` events are internally coherent for **session B**, and the pre-consolidation backup already contained channel B. This supports treating the filename as **incorrect labelling**, without altering or renaming the originals. The cause of the labelling cannot be demonstrated from the diaries.

Earlier, the divergence was recorded only as unresolved: a diary whose filename ends with one channel ID contains another channel ID in its own lines. That description is superseded by the clarification above as to *which* association the events support, but the underlying identification problem is not closed: the full channel identifiers are not published here as confirmed, and the association must still be reconciled on-chain.

## Block 357914 — not verified in the audited files

No explicit reference to block **357914** was found in the two diaries. Block 357914 remains mentioned in the request and in the master registry, but it is **not proven by the files located** in the 2026-12-08 audit. It must not be presented as equally documented to 359183, and no session in the diaries is associated with it by the audit.

## What the diaries support

The diaries support the statement: the client recorded **two responses, two verified turns and two local settlements** on 2026-11-28, and **359183 belongs to session B's final event in content**, despite the misleading filename.

They do **not** support, without further checks: finalisation of either transaction on the finalised chain, authenticity of the receipts on-chain, a definitive "first settlement" claim, or the association of the first session with block 357914.

## What remains pending

- Independent on-chain confirmation of both settlements (channel, values, receipts, finalised-chain confirmation), in an authorised separate check.
- Reconciliation of the session names with their channels, without altering the originals.
- Recovery of the complete operational diary from the original Windows environment, and of the 2026-11-28 captures/exports, receipts and transaction identifiers.
