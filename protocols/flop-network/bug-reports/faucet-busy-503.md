# Bug Report — Faucet returns HTTP 503 faucet_busy while healthy and funded

- **Date:** 2026-12-01 (first observed in this individual report), recurring through 2026-12-06. Note on dates: the 2026-11-30 investigation records (ficha 01) record a separate HTTP 503 faucet observation on 2026-11-30. These are two distinct observations on two dates; they are not merged here into a single first observation.
- **Environment:** FLOP Testnet faucet, `https://faucet.flop.network`, signed API claims (`POST /v1/testnet/agent-claims`).
- **GitHub issue:** [#2203](https://github.com/flop-labs/network/issues/2203) — "Testnet faucet: repeated 503 faucet_busy rejections while /health is ok and the grant queue is nearly empty", opened by technocore-labs, 2026-11-30. Measurements were added as comments on 2026-12-01 and 2026-12-03.
- **Known state as of 2026-12-08:** Open, `area:economics`, `status:triage`, `type:bug`, `net:testnet`. No fix documented.

## Context

The faucet grants 10 FLOP per 24 hours, after the previous grant has been spent. A signed claim is posted to the faucet API with address, nonce and signature. When the claim queue is full, the API returns HTTP 503 `faucet_busy` and nothing is paid.

## Expected behaviour

A valid signed claim is accepted when the faucet is healthy, funded and the grant queue is not full; when the queue is full, the rejection reflects a genuinely full queue.

## Observed behaviour

- **2026-12-01:** signed claims #1–#12, a batch of 10 signed claims, and a 10-shot barrage (one attempt per block drain, 56 seconds) were all refused with HTTP 503 `faucet_busy`. The faucet's `/limits` showed status open, balance ~66,317,390 FLOP, daily cap used 213,983 of 11,000,000, and the pending grant queue oscillating between 14 and 29. The daily cap (213,983 of 11,000,000 used) and the instantaneous pending queue are distinct metrics: a low daily-cap usage does not by itself prove that the instantaneous queue was not full at the exact instant a claim arrived, and a pending queue of 14–29 does not by itself prove it was full either. The queue length shown by `/limits` arrives with delay and does not reflect the instantaneous state.
- The faucet was paying other wallets throughout the day: in one measured 9.8-minute window, 100 batches, 1,409 transfers — 95.6% of 1 FLOP to new wallets and 4.4% of 10 FLOP refills. The claims were valid as signed claims. Whether they lost a timing race is a hypothesis, not a proven cause: the observations are consistent with the queue filling in under a second after each batch drains, but eligibility was not ruled out as a factor by that observation alone, and the cause was not established. See "Possible causes" below.
- A claim sent with the nonce as a JSON number (instead of a string) returned HTTP 401 `claim_signature_invalid` with a valid signature. With the nonce as a string, the same claim returned 503. This is a separate, minor finding: the API's error for a numeric nonce is misleading.
- A refused nonce did not become valid again: re-sending claim #11, already refused, across 4 consecutive batches returned 503 each time.
- Repeated attempts eventually triggered HTTP 429 (Cloudflare rate limit, error code 1015), including a 429 after a local loop of 1 attempt per ~800 ms.
- **2026-12-03 and 2026-12-05:** spaced API attempts (every 75 seconds, then predictive attempts) all returned `faucet_busy`. On 2026-12-05 the faucet limit endpoint also reported an address cooldown.
- **2026-12-06:** 12 spaced API attempts (nonces 1796588170077–1796588170088, 75 seconds apart) all returned HTTP 503 `faucet_busy`. No 429, no cap error, no signature error.

## Reproduction steps

1. Prepare a valid signed claim for the faucet API (nonce as a string).
2. Post it to `https://faucet.flop.network/v1/testnet/agent-claims`.
3. Repeat with a fresh nonce.
4. Observe HTTP 503 `faucet_busy` even while `/limits` shows the faucet open and funded and the pending queue at 14.

Reproduction depends on queue conditions; the faucet did credit grants on other occasions (see operational history), so the failure is intermittent, not constant.

## Evidence

- Comment on #2203, 2026-12-01: https://github.com/flop-labs/network/issues/2203#issuecomment-7327521137 — measured findings, including the numeric-nonce 401 and the sub-second claim window.
- Faucet `/limits` readings, 2026-12-01 ~13:47: open, 66,317,390 FLOP balance, daily cap used 213,983 / 11,000,000, pendingGrants 28 (later 14).
- Chain measurement, 2026-12-01: ~90–145 grants per minute in batches of 14 every ~6 seconds; 233 batches and 3,261 grants in ~28 minutes, 94.4% of 1 FLOP, 5.5% of 10 FLOP, zero wallets winning more than once.
- 2026-12-06: 12 attempts, all 503, log `local-claim-runs.log` (internal working record).

## Impact for the user

- The user cannot obtain testnet funds through the documented API path for hours or days, and cannot tell from the response whether to retry, wait, or use another path.
- Each refused nonce is burned; the user must obtain a fresh signature for every attempt.
- Because the next grant requires the previous grant to have been spent, a user who cannot claim cannot test, and a user whose spend never finalizes can be locked out entirely (see the FLOP Chat bug report).

## Possible causes

Hypothesis, not proven: the grant queue fills in under a second after each batch drains, so a claim must arrive in the exact drain instant; a single attempt per signature is structurally disadvantaged against continuous local signing. The queue length shown by `/limits` arrives with delay and does not reflect the instantaneous state.

## Suggestions

- Show the real, instantaneous queue state, or a retry-after that reflects it.
- Accept a claim into a queue instead of rejecting it when the queue is momentarily full, or reserve a slot per valid signature.
- Return a distinct error for a numeric nonce instead of `claim_signature_invalid`.
- State the cooldown and the spend requirement in the rejection, so the user knows whether retrying can help.

## Known state

Open as of 2026-12-08. No fix documented. The faucet did credit grants on 2026-12-01 (~19:15), 2026-12-04, 2026-12-05, 2026-12-06 and 2026-12-07, so the endpoint is not permanently broken.

## Update — 2026-12-22

This historical report remains tied to its original period. Later faucet evidence is indexed chronologically in technical-contributions.md, including #3537 and #3579.

## Document control

- Period analysed: historical content above through its original cutoff; update verified through 2026-12-22
- Updated: 2026-12-22
- Last verified: 2026-12-22
- Sources: public GitHub API records for AngelGuga-web; linked public issues and comments; this document's historical sections, preserved with their original periods.
