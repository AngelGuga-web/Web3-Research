# Technical Contributions — FLOP Network

Chronological index of Angel's public contributions on GitHub, repository flop-labs/network, account AngelGuga-web. All authorship, dates, titles and links were verified against the GitHub API on 2026-12-08.

## Issues opened by Angel

### Technical investigation issues

- [#3035 — Fee changes during signing and rescue window closes before signing](https://github.com/flop-labs/network/issues/3035) — 2026-12-06. Fee variation between estimate and signing, with the rescue window closing before signing. No labels at last check. No team response documented as of 2026-12-08.
- [#3158 — FLOP Chat: wallet-paid turns answer but never settle, so no Agent vouchers mint](https://github.com/flop-labs/network/issues/3158) — 2026-12-07. Wallet-paid turns in FLOP Chat answered but did not settle in the observed turns on 2026-12-07 (channel still Open at the last check at block 1042191; state after that not verified), with no voucher minting for those turns. The issue title is quoted verbatim. Labels applied by the repository template: `area:economics`, `status:triage`, `type:bug`. One third-party comment on 2026-12-08 by woodfuturebj-boop suggested a direct ComputeChannel settlement route via an external site; Angel replied the same day clarifying that the issue documents a settlement failure in FLOP Chat, not a missing minting method, and that direct-channel inference had already been performed successfully. No fix documented as of 2026-12-08.

### Complementary operational records

Access requests. They are part of the public record but do not carry the same technical weight as the investigation issues above.

- [#584 — access: Existing Devnet wallet, gateway allowance restoration](https://github.com/flop-labs/network/issues/584) — 2026-11-22.
- [#1559 — access: Testnet gateway allowance, Radar Web3 / Qwen3-14B](https://github.com/flop-labs/network/issues/1559) — 2026-11-26. The issue contains a specific section, "DID identity reconciliation", recording a divergent DID reference found in the project memory against the original operational DID. Full investigation: [radar/did-reconciliation.md](radar/did-reconciliation.md). The DID investigation is part of this existing contribution, not a new issue; it is not classified as a confirmed FLOP bug, and no second identity was shown to have been created or used.

## Contributions to existing issues

Technical comments on issues opened by third parties. Links point directly to each comment.

### #1338 — docs: how testnet agents reach miners, and whether gateway spend counts as the agent's settled spend

Opened by 0xgdr, 2026-11-25.

- [2026-11-29](https://github.com/flop-labs/network/issues/1338#issuecomment-7253770875) — Successful agent-initiated direct inference and cooperative settlement on FLOP Testnet, following the m16 operator information in the thread.
- [2026-11-30](https://github.com/flop-labs/network/issues/1338#issuecomment-7281151545) — Testnet session-run findings: channels opened but no miner acknowledgement; faucet, explorer, Talisman and session-key issues.
- [2026-12-01](https://github.com/flop-labs/network/issues/1338#issuecomment-7315535816) — Fourth inference settled on ada-02 (0.8 FLOP); faucet page broken, signed API claim is the working path.

### #2203 — Testnet faucet: repeated 503 faucet_busy rejections while /health is ok and the grant queue is nearly empty

Opened by technocore-labs, 2026-11-30.

- [2026-12-01](https://github.com/flop-labs/network/issues/2203#issuecomment-7327521137) — Measured `faucet_busy` pattern: nonce as a JSON number returns 401 with a valid signature; the claim window is under one second; local signing and repeated attempts.
- [2026-12-03](https://github.com/flop-labs/network/issues/2203#issuecomment-7373913652) — Faucet page shows a finalized claim, but nothing lands on chain. Balance checked directly on-chain twice, one minute apart.

### #2766 — protocol: Testnet fee multiplier and recovery costs block faucet funded agent onboarding

Opened by dharmanan, 2026-12-04.

- [2026-12-04](https://github.com/flop-labs/network/issues/2766#issuecomment-7410180214) — Network update and very high fees returning: miner selection optimized with recent settlements, active calibration and live preflight, yet fee variation during signing prevented continuity; 10 FLOP refill received through FLOP Chat, block 755491.

### #2675 — feature: Testnet economics: fixed per-session cost, spend-gated refill and escrow-based vouchers together price out small honest agents

Opened by ygd58, 2026-12-03.

- [2026-12-05](https://github.com/flop-labs/network/issues/2675#issuecomment-7437536078) — Demand side blocked by fees, faucet queue and chat runtime error: an inference settled with 3.5 FLOP escrow the previous day, reaching 24.3 vouchers; the next day the balance was 2.1288 FLOP and no new inference purchase could be completed. Measured opening fee estimate 4.76 FLOP.

## Team responses and fixes

No team response to Angel's issues or comments is documented in this record as of 2026-12-08, other than the template-applied labels on #3158. No fix for any of the reported problems is documented as of 2026-12-08. If a response or fix appears later, it will be recorded here with its date and link.

## Context

This record describes Angel's contributions on their own merits: the investigations, measurements and evidence in each issue and comment. It makes no comparison of quality, relevance, competence or performance between Angel and other participants, and no claim that her reports are superior to anyone else's. Technical comparisons between protocols, products, interfaces, models, features, costs and operational results are a separate matter and remain part of the investigation where they are relevant.
