# Usability Review — FLOP Network

FLOP Testnet, as experienced by Angel, 2026-11-22 to 2026-12-07. This review covers the whole user journey — faucet, miner selection, channel opening, signing, inference, settlement, recovery and chat — and records what worked as well as what did not.

## What worked well

- **Direct inference end to end.** Opening a channel, sending a turn and settling cooperatively worked repeatedly, across several miners and models, with a verifiable receipt for each settled turn.
- **Cooperative settlement.** When a miner acknowledged and served the turn, settlement was clean: miner paid 85% of the escrow, 0 burned, voucher minted for the full escrow.
- **Escrow recovery, when affordable.** `expireForceOpen` and `timeout` returned trapped escrow in full apart from the recovery fee, once fees fell.
- **Faucet credits did arrive.** 10 FLOP grants were credited on 2026-11-30, 2026-12-01, 2026-12-04, 2026-12-05, 2026-12-06 and 2026-12-07, including through FLOP Chat.
- **FLOP Chat answers.** Wallet-paid chat turns produced correct, on-topic answers with a verified miner receipt.
- **Miner information was usable.** TrackingPort success rates, calibration status and preflight checks gave a workable basis for choosing a miner, and the cheapest viable miners could be identified before spending.
- **Signing flow.** Talisman signing from Polkadot.js Apps was familiar and repeatable once the form was filled correctly.

## Ease of use

- The core flow — fund, open a channel, send a turn, settle — is understandable in outline, but it is not a single flow in the product. It spans the faucet, the chat or a script, Polkadot.js Apps for signing, and an explorer for verification. A user must assemble the journey herself.
- Each inference required preparation before signing: miner research, preflight, calibration, fee estimation and parameter checks. That preparation was done with AI-agent support; without it, the flow would not have been usable by a non-developer at the same pace.
- The session-key model is invisible to the user until it fails. A channel opened by the CLI without a persisted session seed could never receive a turn — a failure mode the user cannot see in the interface.

## Clarity of interfaces

- **Flopscan displayed the wrong balance.** The account page repeatedly showed balance 0.0000 and nonce 0 while the chain showed the true state. The chain, not the explorer, had to be trusted.
- **Talisman often showed no confirmation** even when a transaction had executed on-chain. The user had to verify on-chain and resist resubmitting. Absence of a confirmation in the interface is recorded here as an interface observation; it does not by itself prove that a transaction failed — in these cases the transaction had in fact executed.
- **Fee display was inconsistent.** The same transaction showed 4.9623 FLOP in Polkadot.js and 3.543 FLOP in Talisman on 2026-12-06. Fee estimates also erred in both directions on other days.
- **The 85/15 split was not surfaced** at the time of `forceOpen`. The user only learned the split from the settlement.
- **Miner minimum escrow was not published or stable.** It changed without notice (edge-15: 0.9 FLOP in the morning, 3.5 FLOP in the afternoon of 2026-12-01) and was discovered only when a turn was refused with HTTP 402.

## Transparency of costs

- The fee shown before signing did not reliably predict the fee charged. On 2026-12-04, inference #24 charged ~1.53 FLOP and failed with no channel created. On 2026-12-05, a first signing screen showed 5.7667 FLOP and had to be cancelled; a second showed 1.4464 FLOP.
- Recovery cost was the sharpest transparency failure: on several days the fee to reclaim a trapped escrow was several times the escrow itself (up to ~12–13 FLOP to recover 0.5 FLOP), and the user had no way to know in advance when, or whether, the fee would fall.
- Voucher rules were not visible in the product. The fact that a voucher mints only on settlement — so an answered but unsettled chat turn earns nothing — had to be established by research and on-chain checks.

## Accessibility

- The product assumes familiarity with wallets, signing, channels, escrows and explorers. A persistent user can learn it, but a first-time user has no guided path from faucet to settled inference.
- Error messages were often technical codes (`faucet_busy`, HTTP 402 `min_escrow`, `MeasuredRootRejected`, `BLOCKED_STATE_PENDINGACK`) with no plain-language explanation or next step.
- The faucet page reused a single nonce across repeated clicks, so clicking repeatedly was not retrying — a behaviour no user would infer from the interface.

## Journey: buying compute

1. Obtain testnet funds from the faucet — the most fragile step, repeatedly blocked by queue rejections and by a page that reported success without an on-chain transfer.
2. Choose a miner — research required, because published success rates did not predict acknowledgement for a single channel.
3. Open a channel and sign — fee shown at signing could differ from the estimate and from the fee shown in the wallet.
4. Wait for acknowledgement — no acknowledgement, no turn, and no progress shown beyond the channel state.
5. Send the turn and settle — worked reliably once the channel was open.
6. Recover, if needed — possible, but only when the fee allowed it, and only through a separate extrinsic the user had to know about.

## Error communication and feedback

- **Faucet:** `faucet_busy` ("claim queue is full") was accurate as a symptom but gave no indication of when to retry, and the page's "finalized" message was false on three occasions.
- **Miner acknowledgement:** no acknowledgement produced no error at all — only a channel that stayed PendingAck past its deadline, and a turn that was blocked without explanation in the interface.
- **FLOP Chat:** turns answered normally while the underlying channel did not settle in the observed turns (still Open at the last check at block 1042191; state after that not verified). Nothing in the chat told the user that no voucher would mint, and the chat offered no timeout or recovery path.
- **Positive feedback:** when settlement happened, the receipt and the on-chain event gave clear, verifiable confirmation.

## Divergences between interface and on-chain state

- Faucet page "delivered" / "finalized" with no on-chain transfer (2026-12-01, 2026-12-03, 2026-12-06).
- Flopscan balance 0.0000 / nonce 0 vs true on-chain balance.
- Talisman showing no confirmation for executed transactions.
- FLOP Chat showing answered turns with verified receipts while the channel stayed Open and unsettled.

## Barriers to adoption

- Fee volatility and recovery cost made small, honest participation uneconomic on many days: a 0.5 FLOP escrow could cost several FLOP to open or recover.
- Faucet access was unpredictable in practice: identical requests could succeed or be refused with faucet_busy at different times, with no reliable grant and no conclusive reason given at the claim instant.
- No in-product recovery path for a chat channel that does not settle.
- Minimum escrow was unpublished and dynamic, so a user could not plan a purchase in advance.

## Opportunities for improvement

- Hold the displayed fee through signing, or cap it and abort if exceeded.
- Publish miner minimum escrow and keep it stable.
- Surface the 85/15 split, the voucher rule and the recovery cost before the user commits.
- Add a timeout / recovery action inside FLOP Chat.
- Make "finalized" in the faucet mean an on-chain transfer, and use a fresh nonce per attempt.
- Give plain-language errors with a next step, not only codes.
- Show channel state and acknowledgement progress in the product, not only in an explorer.
