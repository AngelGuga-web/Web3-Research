# Bug Report — Faucet page shows a finalized claim with no on-chain credit

- **Date:** 2026-12-01, 2026-12-03, 2026-12-06.
- **Environment:** FLOP Testnet faucet web page, `https://faucet.flop.network`, and FLOP Chat faucet flow.
- **GitHub issue:** [#2203](https://github.com/flop-labs/network/issues/2203). A measurement was added as a comment on 2026-12-03.
- **Known state as of 2026-12-08:** Open. No fix documented.

## Context

The faucet web page reports the state of a claim to the user. A message such as "delivered" or "Testnet claim finalized. View transaction" is understood by the user to mean that the grant has been transferred on-chain.

## Expected behaviour

The page shows "finalized" or "delivered" only after an on-chain transfer to the user's wallet has been confirmed, and the transaction link leads to that transfer.

## Observed behaviour

- **2026-12-01:** the faucet page showed "delivered" without transferring anything on-chain. Later the same day it returned a JSON error: `Unexpected token '<', "<!doctype "... is not valid JSON`.
- **2026-12-03, ~06:29:** the page showed "Testnet claim finalized. View transaction" for the Angel FLOP wallet, with the refill pool showing 49,826,000 of 50,000,000 FLOP remaining. The balance was checked directly on-chain twice, about one minute apart: it stayed **0.0425 FLOP**, nonce 45. No credit. By ~06:34 the "View transaction" link was no longer on the page. A screenshot is the visual record of the message.
- **2026-12-06:** the portal showed green without crediting. The 10 FLOP credit was obtained through FLOP Chat on the third attempt; the credit was confirmed on-chain at block 955357. The portal's green state did not correspond to a credit.
- A related interface behaviour, observed 2026-12-01: the page reuses the same nonce on every click, so clicking 20 times is 20 attempts with the same (already refused) nonce, not 20 retries.

## Reproduction steps

1. Request a claim on the faucet web page.
2. Observe the "finalized" / "delivered" message.
3. Check the wallet balance and nonce directly on-chain, twice, a minute apart.
4. Observe that no transfer has occurred.

Reproduction is intermittent: on other occasions the page and the chain agreed, and credits did arrive.

## Evidence

- Comment on #2203, 2026-12-03: https://github.com/flop-labs/network/issues/2203#issuecomment-7373913652 — page showed a finalized claim; balance checked on-chain twice, one minute apart, unchanged at 0.0425 FLOP, nonce 45.
- 2026-12-06 credit, confirmed on-chain: block 955357, transfer from the faucet signer `5CcDr5BcVWGqdyk7EK3S43PPd4E1yTFHPMGjtjqvRLttgXtw` to Angel FLOP, extrinsic `0xec06cf1e8d6938570194fa7c75b5a919180f9afba69c2d77a549912ee9be96ad`. The portal had shown green without crediting before the Chat attempt succeeded.

![Faucet page on 2026-12-03 showing "Testnet claim finalized", with the refill pool at 49,826,000 of 50,000,000 FLOP remaining.](../evidence/screenshots/flop-faucet-claim-finalized-2026-12-03.png)
*Figure: Faucet page, 2026-12-03, 06:28. The page shows "Testnet claim finalized". The image alone does not prove an on-chain credit; the balance was checked directly on-chain twice, one minute apart, and stayed at 0.0425 FLOP, nonce 45, as recorded in the Observed behaviour section.*
- The exact mechanism of the 2026-12-06 credit is uncertain and is recorded as such: the 12 API attempts all returned 503, and the credit is attributed to the FLOP Chat attempt in the operational record, not proven by the API log.

## Impact for the user

- The user believes the funds have been received, stops trying, and only discovers the failure when a purchase fails for insufficient balance.
- The false confirmation wastes the user's time and undermines trust in the faucet's status display.
- The reused nonce means repeated clicks silently repeat a failed attempt.

## Possible causes

Hypothesis, not proven: the page reports the API's acceptance of the claim, or a cached success state, rather than a confirmed on-chain transfer; the JSON error suggests a proxy or CDN returning HTML instead of the API response after repeated clicks.

## Suggestions

- Show "finalized" only after the transfer is confirmed on-chain, with a working transaction link.
- Use a fresh nonce for each attempt, and show the nonce and the claim state to the user.
- If the claim was not paid, say so explicitly instead of showing a success state.

## Known state

Open as of 2026-12-08. No fix documented.

## Update — 2026-12-22

This historical report remains tied to its original period. Later false-finalization and claim-route evidence is recorded in #3579 and indexed in technical-contributions.md.

## Document control

- Period analysed: historical content above through its original cutoff; update verified through 2026-12-22
- Updated: 2026-12-22
- Last verified: 2026-12-22
- Sources: public GitHub API records for AngelGuga-web; linked public issues and comments; this document's historical sections, preserved with their original periods.
