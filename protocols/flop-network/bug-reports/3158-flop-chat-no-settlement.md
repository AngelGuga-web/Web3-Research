# Bug Report — FLOP Chat: wallet-paid turns answer but did not settle in the observed turns, so no Agent vouchers minted

> The GitHub issue title is quoted verbatim below ("never settle"). In this record, the claim is delimited to the turns observed on 2026-12-07 and the last verified check at block 1042191; the channel's state after that block was not verified.

- **Date:** 2026-12-07
- **Environment:** FLOP Testnet, FLOP Chat (chat.flop.network), Angel FLOP wallet via Talisman, model Qwen3-4B.
- **GitHub issue:** [#3158](https://github.com/flop-labs/network/issues/3158) — "FLOP Chat: wallet-paid turns answer but never settle, so no Agent vouchers mint", opened by AngelGuga-web, 2026-12-07.
- **Known state as of 2026-12-08:** Open. Labels applied by the repository template: `area:economics`, `status:triage`, `type:bug`. No fix documented.

## Context

The official announcement of 2026-12-03 stated that FLOP Chat works with the user's own wallet and that the user earns Agent vouchers while chatting. The published voucher rule is that a voucher mints on a settled payment to a miner, equal to the settled amount. A wallet-paid chat turn should therefore settle and mint a voucher.

## Expected behaviour

A wallet-paid turn in FLOP Chat settles on-chain, and the corresponding Agent voucher mints, as in a direct-channel inference.

## Observed behaviour

- On 2026-12-07, a 10 FLOP faucet credit was obtained through FLOP Chat (tx `0x5a89cb4a4d2b108b85546d7d783c50afc12f467d4cda2572a93958343bd9e683`, block 1039097). About 0.98 FLOP was held as chat inference funding; free balance 9.049 FLOP, then 8.9463 FLOP after returning a 0.1 FLOP agent-wallet top-up, nonce 58.
- Two chat messages were answered correctly by Qwen3-4B, with verified miner receipts:
  1. A pre-written explainer about how FLOP Network works.
  2. A message sent during the session: "Answer in Portuguese, in one short sentence: testnet inference ok" — reply: "A inferência no testnet do FLOP Network está ok."
- Vouchers stayed at **38.7** after both messages, checked on-chain at blocks ~1039278 and ~1039460. Free balance unchanged at 8.9463 FLOP, nonce 58.
- The chat channel was `0x04fc8490685884db5542a15ef854b6b93f4364b0cefaa9f938136390cf5eab5d`, escrow **0.5 FLOP**, opened block **1039136**, state **Open** at the check at block **1042191**. No `Settled` event and no voucher were observed up to that check; the channel's state after block 1042191 was not verified for this record.
- The inference account for the chat was `5GpyEP5gAtrteZZCWZfdHxWFapvLxXW2uWK91ADsSJ649gf3`; the miner was `5F4HU25xHdb1ar74JvVnHa3UMBVmF8MBuNcRDq1vg35o9YtR`; model Qwen3-4B, precision BF16, maxTurns 1024, maxDuration 1200.

## Reproduction steps

1. Connect a wallet with testnet FLOP to FLOP Chat and approve inference-account funding (up to 1 FLOP in this case).
2. Send a message and receive an answer with a verified miner receipt.
3. Use "Check receipt" to find the compute channel.
4. Check the channel on-chain and the voucher balance: the channel remains Open, and no voucher mints.

## Evidence

- Faucet credit: tx `0x5a89cb4a4d2b108b85546d7d783c50afc12f467d4cda2572a93958343bd9e683`, block 1039097.
- Chat channel: `0x04fc8490685884db5542a15ef854b6b93f4364b0cefaa9f938136390cf5eab5d`, escrow 0.5 FLOP, opened 1039136, Open at 1042191.
- Voucher balance 38.7 before and after both turns, verified on-chain.
- Related reports with the same shape: #2779 (2026-12-04, 8 FLOP channel, answer received, vouchers stuck at 29.7, channel still open ~36h later) and #3151 (2026-12-07, verified receipt, 0.5 FLOP channel open and locked, no settlement). These are related reports, not duplicates: different wallet, different day, different escrow.
- Direct-channel control: on the same day, four direct inferences (#27, #28, #30, #31) settled through owner-signed `forceOpen` and cooperative settlement, and vouchers rose from 33.7 to 47.5. The settlement mechanism worked; the chat path did not.

![FLOP Chat on 2026-12-02, first test, model Qwen3-4B, showing the message "The wallet fee check timed out. No session funding was requested." and agent vouchers at 17.3.](../evidence/screenshots/flop-chat-first-attempt-2026-12-02.png)
*Figure: FLOP Chat first test, 2026-12-02, 08:11. The image shows the fee check timing out and no session funded. The voucher balance shown is 17.3.*


![FLOP Chat on 2026-12-07 showing two model answers and a verified miner receipt for channel 0x04fc8490...f5eab5d, with agent vouchers at 38.7.](../evidence/screenshots/flop-chat-verified-miner-receipt-2026-12-07.png)
*Figure: FLOP Chat, 2026-12-07, 18:34. The image shows two answers and a verified miner receipt for the channel. A verified miner receipt is not an on-chain settlement; the channel stayed Open at the last check at block 1042191 and vouchers stayed at 38.7, as recorded in the Observed behaviour section.*


![FLOP Chat showing a miner capacity-rate limit message, stating the miner reserves 265 G_n/s per channel, so a 90-block channel settles at most 23,850 G_n against 368,640 G_n needed, with agent vouchers at 20.8.](../evidence/screenshots/flop-chat-miner-capacity-rate-limit-undated.png)
*Figure: FLOP Chat, date not confirmed, approximately early December 2026. The image shows the miner capacity-rate limit. The date is approximate, based on the voucher balance of 20.8 shown in the image; it is not presented as an exact date.*
## Impact for the user

- The user pays for compute (0.5 FLOP escrow locked, ~0.98 FLOP held in the inference account) and receives an answer, but earns no voucher — the stated reward for wallet-paid chat.
- The escrow stays locked in an open channel with no timeout or recovery path offered in the chat interface.
- A user who relies on chat for the faucet refill may then be unable to obtain the next grant, because the refill requires qualifying finalized spend and an unsettled turn does not appear to count. This deadlock was reported by other users (#2779, #3113); that deadlock had not been observed for this wallet as of 2026-12-07, and it is recorded here as a risk, not as an observed outcome.

## Possible causes

Hypothesis, not proven: the chat opens a compute channel from its inference account and the turn is served, but settlement is deferred, batched, or fails silently — for example because the miner no longer settles — and no timeout is offered in the chat UI. The verified miner receipt is not the settlement; the guide itself notes that the channel "shows on-chain settlement when indexed". A long delay was considered unlikely as a rescue, because the related channel in #2779 was still unsettled after ~36 hours, but a delay was not ruled out by the two checks alone (minutes after the replies).

## Suggestions

- Settle wallet-paid chat turns on-chain, or state clearly in the chat that a turn may not settle and may not earn a voucher.
- Offer a timeout / recovery action inside FLOP Chat for channels that do not settle.
- Skip miners with no recent settlement when selecting a miner for chat.
- Show the channel state and the voucher outcome for each turn in the chat interface.

## Update, 2026-12-08

A third-party comment on #3158 by woodfuturebj-boop suggested a direct ComputeChannel settlement route via an external site and script. A reply was published the same day, clarifying that the issue documents a settlement failure in FLOP Chat, not a missing minting method, and that direct-channel inference with cooperative settlement had already been performed successfully on 2026-12-07. The external route was not followed, and no code from it was run.

## Known state

Open as of 2026-12-08. No fix documented. The channel's state after block 1042191 was not verified for this record.

## Update — 2026-12-22

GitHub records issue #3158 as closed on 2026-12-10. Closure is recorded as GitHub state only and is not presented here as proof that every reported settlement case was solved. Later delivery and settlement evidence continues in #3580.

## Document control

- Period analysed: historical content above through its original cutoff; update verified through 2026-12-22
- Updated: 2026-12-22
- Last verified: 2026-12-22
- Sources: public GitHub API records for AngelGuga-web; linked public issues and comments; this document's historical sections, preserved with their original periods.
