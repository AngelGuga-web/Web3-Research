# Technical Contributions — FLOP Network

Chronological index of public contributions on GitHub, repository flop-labs/network, account AngelGuga-web.

## Document control

- Period analysed: 2026-11-22 to 2026-12-28
- Updated: 2026-12-28
- Last verified: 2026-12-28
- Sources: public GitHub API records for AngelGuga-web; linked public issues and comments; the historical index below, preserved integrally with its original verification date.

Verified FLOP totals on 2026-12-22: 10 issues opened, 35 comments (11 on my own issues and 24 on third-party issues), participation in 25 distinct issues, 45 contributions in total. Access requests remain complementary operational records and do not carry the same technical weight as investigation issues. A closed issue is recorded by its GitHub state; closure alone is not presented as proof that every reported case was solved.

## Historical index verified on 2026-12-08, preserved integrally

# Technical Contributions — FLOP Network

Chronological index of public contributions on GitHub, repository flop-labs/network, account AngelGuga-web. Dates, titles and links were verified against the GitHub API on 2026-12-08.

## Issues opened

### Technical investigation issues

- [#3035 — Fee changes during signing and rescue window closes before signing](https://github.com/flop-labs/network/issues/3035) — 2026-12-06. Fee variation between estimate and signing, with the rescue window closing before signing. No labels at last check. No team response documented as of 2026-12-08.
- [#3158 — FLOP Chat: wallet-paid turns answer but never settle, so no Agent vouchers mint](https://github.com/flop-labs/network/issues/3158) — 2026-12-07. Wallet-paid turns in FLOP Chat answered but did not settle in the observed turns on 2026-12-07 (channel still Open at the last check at block 1042191; state after that not verified), with no voucher minting for those turns. The issue title is quoted verbatim. Labels applied by the repository template: `area:economics`, `status:triage`, `type:bug`. One third-party comment on 2026-12-08 by woodfuturebj-boop suggested a direct ComputeChannel settlement route via an external site; a reply the same day clarified that the issue documents a settlement failure in FLOP Chat, not a missing minting method, and that direct-channel inference had already been performed successfully. No fix documented as of 2026-12-08.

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

No team response to the issues or comments listed here is documented in this record as of 2026-12-08, other than the template-applied labels on #3158. No fix for any of the reported problems is documented as of 2026-12-08. If a response or fix appears later, it will be recorded here with its date and link.

## Chronological index verified on 2026-12-22

### 2026-11-22 — Issue opened — #584

[access: Existing Devnet wallet — gateway allowance restoration](https://github.com/flop-labs/network/issues/584)

- Issue author: AngelGuga-web
- Summary: Requested restoration of gateway allowance for an existing Devnet wallet after the access record expired.
- Technical relevance: access and onboarding; wallet usability and transaction tracking; access record
- Current issue state at verification: open
- Verification: GitHub API, 2026-12-22

### 2026-11-22 — Comment on a third-party issue — #6

[Supported existing-wallet Devnet Agent access after allowance expiry](https://github.com/flop-labs/network/issues/6#issuecomment-7085747095)

- Issue author: flopbuilder-dev
- Summary: Linked the formal access request and asked whether the same wallet and identity could receive a restored allowance.
- Technical relevance: wallet usability and transaction tracking; access record
- Current issue state at verification: open
- Verification: GitHub API, 2026-12-22

### 2026-11-26 — Issue opened — #1559

[access: Testnet gateway allowance — Radar Web3 / Qwen3-14B](https://github.com/flop-labs/network/issues/1559)

- Issue author: AngelGuga-web
- Summary: Requested Testnet gateway allowance for the existing Radar Web3 identity and documented an identity-reference divergence without treating it as a confirmed protocol bug.
- Technical relevance: settlement reliability; wallet usability and transaction tracking; access record
- Current issue state at verification: open
- Verification: GitHub API, 2026-12-22

### 2026-11-29 — Comment on a third-party issue — #1338

[docs: how testnet agents reach miners, and whether gateway spend counts as the agent's settled spend](https://github.com/flop-labs/network/issues/1338#issuecomment-7253770875)

- Issue author: 0xgdr
- Summary: Reported successful direct inference and cooperative settlement, with evidence relevant to agent spend accounting.
- Technical relevance: cost predictability; settlement reliability; wallet usability and transaction tracking
- Current issue state at verification: open
- Verification: GitHub API, 2026-12-22

### 2026-11-30 — Comment on a third-party issue — #1338

[docs: how testnet agents reach miners, and whether gateway spend counts as the agent's settled spend](https://github.com/flop-labs/network/issues/1338#issuecomment-7281151545)

- Issue author: 0xgdr
- Summary: Documented session channels without miner acknowledgement and related faucet, explorer, wallet and session-key problems.
- Technical relevance: consumer funds and recovery; cost predictability; access and onboarding
- Current issue state at verification: open
- Verification: GitHub API, 2026-12-22

### 2026-12-01 — Comment on a third-party issue — #1338

[docs: how testnet agents reach miners, and whether gateway spend counts as the agent's settled spend](https://github.com/flop-labs/network/issues/1338#issuecomment-7315535816)

- Issue author: 0xgdr
- Summary: Reported a lower-cost settled inference and separated the broken faucet page from the working signed claim route.
- Technical relevance: consumer funds and recovery; cost predictability; access and onboarding
- Current issue state at verification: open
- Verification: GitHub API, 2026-12-22

### 2026-12-01 — Comment on a third-party issue — #2203

[Testnet faucet: repeated 503 faucet_busy rejections while /health is ok and the grant queue is nearly empty](https://github.com/flop-labs/network/issues/2203#issuecomment-7327521137)

- Issue author: technocore-labs
- Summary: Measured repeated faucet_busy responses, including request-format and timing behaviour, while service health appeared normal.
- Technical relevance: access and onboarding; wallet usability and transaction tracking; inference delivery
- Current issue state at verification: open
- Verification: GitHub API, 2026-12-22

### 2026-12-03 — Comment on a third-party issue — #2203

[Testnet faucet: repeated 503 faucet_busy rejections while /health is ok and the grant queue is nearly empty](https://github.com/flop-labs/network/issues/2203#issuecomment-7373913652)

- Issue author: technocore-labs
- Summary: Documented a faucet interface showing finalization without an on-chain credit and verified the balance independently.
- Technical relevance: access and onboarding; wallet usability and transaction tracking
- Current issue state at verification: open
- Verification: GitHub API, 2026-12-22

### 2026-12-04 — Comment on a third-party issue — #2766

[protocol: Testnet fee multiplier and recovery costs block faucet funded agent onboarding](https://github.com/flop-labs/network/issues/2766#issuecomment-7410180214)

- Issue author: dharmanan
- Summary: Showed how fee variation during signing and recovery costs interrupted continuity for a faucet-funded agent.
- Technical relevance: consumer funds and recovery; cost predictability; access and onboarding
- Current issue state at verification: open
- Verification: GitHub API, 2026-12-22

### 2026-12-05 — Comment on a third-party issue — #2675

[feature: Testnet economics: fixed per-session cost, spend-gated refill and escrow-based vouchers together price out small honest agents](https://github.com/flop-labs/network/issues/2675#issuecomment-7437536078)

- Issue author: ygd58
- Summary: Presented the consumer-side effect of session cost, refill rules and escrow on a small agent balance.
- Technical relevance: consumer funds and recovery; cost predictability; access and onboarding
- Current issue state at verification: open
- Verification: GitHub API, 2026-12-22

### 2026-12-06 — Issue opened — #3035

[Fee changes during signing and rescue window closes before signing](https://github.com/flop-labs/network/issues/3035)

- Issue author: AngelGuga-web
- Summary: Opened an investigation into fees changing between estimate and signing and the rescue window closing first.
- Technical relevance: consumer funds and recovery; cost predictability; access and onboarding
- Current issue state at verification: open
- Verification: GitHub API, 2026-12-22

### 2026-12-07 — Issue opened — #3158

[FLOP Chat: wallet-paid turns answer but never settle, so no Agent vouchers mint](https://github.com/flop-labs/network/issues/3158)

- Issue author: AngelGuga-web
- Summary: Opened an investigation into wallet-paid FLOP Chat turns that answered without settlement or voucher minting in the observed cases.
- Technical relevance: consumer funds and recovery; access and onboarding; settlement reliability
- Current issue state at verification: closed
- Verification: GitHub API, 2026-12-22

### 2026-12-08 — Comment on my issue — #3158

[FLOP Chat: wallet-paid turns answer but never settle, so no Agent vouchers mint](https://github.com/flop-labs/network/issues/3158#issuecomment-7513890709)

- Issue author: AngelGuga-web
- Summary: Clarified that the issue documented FLOP Chat settlement failure, not a missing alternative minting method.
- Technical relevance: consumer funds and recovery; settlement reliability; incentive-rule clarity
- Current issue state at verification: closed
- Verification: GitHub API, 2026-12-22

### 2026-12-09 — Comment on a third-party issue — #2060

[docs: Testnet direct sessions: SDK `prompt`/`messages` build flop.chat-turn.v1 (flattened text, no chat template) so answers run to max_tokens; flop.chat-turn.v2 works but is undocumented](https://github.com/flop-labs/network/issues/2060#issuecomment-7568222779)

- Issue author: Lafourb
- Summary: Added consumer evidence on chat-template documentation and its effect on output length, cost and settlement interpretation.
- Technical relevance: consumer funds and recovery; cost predictability; settlement reliability
- Current issue state at verification: open
- Verification: GitHub API, 2026-12-22

### 2026-12-09 — Issue opened — #3361

[FLOP Chat faucet claims fail with HTTP 503 and HTTP 429, and the interface stalls after a confirmed funding transfer](https://github.com/flop-labs/network/issues/3361)

- Issue author: AngelGuga-web
- Summary: Opened an investigation into faucet HTTP 503 and 429 failures and an interface stall after confirmed funding.
- Technical relevance: cost predictability; access and onboarding; settlement reliability
- Current issue state at verification: closed
- Verification: GitHub API, 2026-12-22

### 2026-12-09 — Issue opened — #3362

[Clarification requested: fixed price, cutoff block, agent-voucher treatment, and processed compute vs delivered answer under the 9 December voucher rule](https://github.com/flop-labs/network/issues/3362)

- Issue author: AngelGuga-web
- Summary: Requested the fixed voucher price, cutoff block, agent treatment and definition of processed compute under the December rule.
- Technical relevance: consumer funds and recovery; settlement reliability; incentive-rule clarity
- Current issue state at verification: open
- Verification: GitHub API, 2026-12-22

### 2026-12-10 — Comment on my issue — #3158

[FLOP Chat: wallet-paid turns answer but never settle, so no Agent vouchers mint](https://github.com/flop-labs/network/issues/3158#issuecomment-7581568058)

- Issue author: AngelGuga-web
- Summary: Recorded the later GitHub closure context without presenting closure as proof that every settlement case was solved.
- Technical relevance: consumer funds and recovery; incentive-rule clarity; wallet usability and transaction tracking
- Current issue state at verification: closed
- Verification: GitHub API, 2026-12-22

### 2026-12-12 — Issue opened — #3579

[Testnet faucet portal shows a false finalized claim on 11 Dec 2026, and all three official claim routes failed the same day](https://github.com/flop-labs/network/issues/3579)

- Issue author: AngelGuga-web
- Summary: Opened a record of a false finalized faucet claim and failure of all three official claim routes on the same day.
- Technical relevance: access and onboarding; connectivity reliability; wallet usability and transaction tracking
- Current issue state at verification: open
- Verification: GitHub API, 2026-12-22

### 2026-12-12 — Issue opened — #3580

[Direct inference execution and settlement failures (turn refused, no settlement after delivered turn, cooperative close refused) and financial impact on the agent](https://github.com/flop-labs/network/issues/3580)

- Issue author: AngelGuga-web
- Summary: Opened the continuing record of direct-inference delivery, settlement and cooperative-close failures and their financial impact.
- Technical relevance: consumer funds and recovery; cost predictability; settlement reliability
- Current issue state at verification: open
- Verification: GitHub API, 2026-12-22

### 2026-12-12 — Comment on a third-party issue — #3537

[Testnet faucet: 146 consecutive async refill admission refusals (503 faucet_busy)](https://github.com/flop-labs/network/issues/3537#issuecomment-7656678734)

- Issue author: mrkori26-svg
- Summary: Added dated evidence of repeated asynchronous faucet admission refusals and asked for clearer refill rules.
- Technical relevance: access and onboarding; wallet usability and transaction tracking; inference delivery
- Current issue state at verification: open
- Verification: GitHub API, 2026-12-22

### 2026-12-12 — Comment on a third-party issue — #3227

[protocol: Testnet: Successful Chat Inference Remains Unsettled Due to Missing Required TOPLOC Evidence](https://github.com/flop-labs/network/issues/3227#issuecomment-7656697349)

- Issue author: casinova3530-ai
- Summary: Added a case in which a delivered session initially failed to settle because required TOPLOC evidence was missing, with consumer cost; the session was later settled.
- Technical relevance: consumer funds and recovery; cost predictability; settlement reliability
- Current issue state at verification: open
- Verification: GitHub API, 2026-12-22

### 2026-12-12 — Comment on a third-party issue — #3523

[FLOP Chat: Testnet wallet-paid inference unavailable all day on 11 Dec (gateway 503 no_live_offers, chat miner relay returns empty list)](https://github.com/flop-labs/network/issues/3523#issuecomment-7656754193)

- Issue author: will87p
- Summary: Added evidence that wallet-paid inference was unavailable through gateway and miner-relay routes on the affected day.
- Technical relevance: consumer funds and recovery; access and onboarding; settlement reliability
- Current issue state at verification: open
- Verification: GitHub API, 2026-12-22

### 2026-12-12 — Comment on a third-party issue — #2060

[docs: Testnet direct sessions: SDK `prompt`/`messages` build flop.chat-turn.v1 (flattened text, no chat template) so answers run to max_tokens; flop.chat-turn.v2 works but is undocumented](https://github.com/flop-labs/network/issues/2060#issuecomment-7656876360)

- Issue author: Lafourb
- Summary: Added follow-up evidence on undocumented chat-turn behaviour and the need for a documented, predictable format.
- Technical relevance: consumer funds and recovery; cost predictability; settlement reliability
- Current issue state at verification: open
- Verification: GitHub API, 2026-12-22

### 2026-12-12 — Comment on my issue — #3362

[Clarification requested: fixed price, cutoff block, agent-voucher treatment, and processed compute vs delivered answer under the 9 December voucher rule](https://github.com/flop-labs/network/issues/3362#issuecomment-7658214159)

- Issue author: AngelGuga-web
- Summary: Followed up on the unanswered voucher-rule parameters and their effect on consumer accounting.
- Technical relevance: consumer funds and recovery; access and onboarding; settlement reliability
- Current issue state at verification: open
- Verification: GitHub API, 2026-12-22

### 2026-12-12 — Comment on my issue — #3580

[Direct inference execution and settlement failures (turn refused, no settlement after delivered turn, cooperative close refused) and financial impact on the agent](https://github.com/flop-labs/network/issues/3580#issuecomment-7660309257)

- Issue author: AngelGuga-web
- Summary: Added dated delivery and settlement failures, separating delivered compute, settlement outcome and retained funds.
- Technical relevance: cost predictability; settlement reliability; inference delivery
- Current issue state at verification: open
- Verification: GitHub API, 2026-12-22

### 2026-12-16 — Issue opened — #3857

[Impact of prolonged escrow lock on customer experience and retention on FLOP Network](https://github.com/flop-labs/network/issues/3857)

- Issue author: AngelGuga-web
- Summary: Opened a consumer-retention analysis of prolonged escrow lock and its effect on usable funds and trust.
- Technical relevance: commercial readiness and retention; consumer funds and recovery; cost predictability
- Current issue state at verification: open
- Verification: GitHub API, 2026-12-22

### 2026-12-16 — Comment on my issue — #3580

[Direct inference execution and settlement failures (turn refused, no settlement after delivered turn, cooperative close refused) and financial impact on the agent](https://github.com/flop-labs/network/issues/3580#issuecomment-7767373252)

- Issue author: AngelGuga-web
- Summary: Added updated settlement-failure evidence and financial impact to the continuing direct-inference record.
- Technical relevance: consumer funds and recovery; cost predictability; settlement reliability
- Current issue state at verification: open
- Verification: GitHub API, 2026-12-22

### 2026-12-16 — Comment on a third-party issue — #2394

[node: miner-worker 0.1.544 fixed 60 s turn deadline (worker + SDK) fails paid Qwen3-14B turns on 48 GB cards](https://github.com/flop-labs/network/issues/2394#issuecomment-7767393071)

- Issue author: WonDwo
- Summary: Added evidence on fixed turn deadlines failing paid turns and the resulting consumer cost.
- Technical relevance: commercial readiness and retention; consumer funds and recovery; cost predictability
- Current issue state at verification: closed
- Verification: GitHub API, 2026-12-22

### 2026-12-16 — Comment on a third-party issue — #2060

[docs: Testnet direct sessions: SDK `prompt`/`messages` build flop.chat-turn.v1 (flattened text, no chat template) so answers run to max_tokens; flop.chat-turn.v2 works but is undocumented](https://github.com/flop-labs/network/issues/2060#issuecomment-7767427882)

- Issue author: Lafourb
- Summary: Added follow-up on chat-turn documentation, output behaviour and predictable consumer cost.
- Technical relevance: cost predictability; settlement reliability; incentive-rule clarity
- Current issue state at verification: open
- Verification: GitHub API, 2026-12-22

### 2026-12-16 — Comment on a third-party issue — #3537

[Testnet faucet: 146 consecutive async refill admission refusals (503 faucet_busy)](https://github.com/flop-labs/network/issues/3537#issuecomment-7767450738)

- Issue author: mrkori26-svg
- Summary: Added a later faucet-refusal update, keeping access failure separate from inference delivery.
- Technical relevance: access and onboarding
- Current issue state at verification: open
- Verification: GitHub API, 2026-12-22

### 2026-12-16 — Comment on a third-party issue — #3638

[node: testnet RPC WebSocket drops with 1006 every 1 to 21 min since 13 Dec ~08:00 UTC, the same moment on unrelated clients](https://github.com/flop-labs/network/issues/3638#issuecomment-7767475254)

- Issue author: J0ngAh
- Summary: Added dated evidence of repeated RPC WebSocket disconnections and their effect on reliable access.
- Technical relevance: cost predictability; access and onboarding; connectivity reliability
- Current issue state at verification: open
- Verification: GitHub API, 2026-12-22

### 2026-12-16 — Comment on my issue — #3362

[Clarification requested: fixed price, cutoff block, agent-voucher treatment, and processed compute vs delivered answer under the 9 December voucher rule](https://github.com/flop-labs/network/issues/3362#issuecomment-7767496219)

- Issue author: AngelGuga-web
- Summary: Followed up on voucher-rule clarity, cutoff and treatment of processed compute.
- Technical relevance: cost predictability; settlement reliability; incentive-rule clarity
- Current issue state at verification: open
- Verification: GitHub API, 2026-12-22

### 2026-12-18 — Comment on my issue — #3362

[Clarification requested: fixed price, cutoff block, agent-voucher treatment, and processed compute vs delivered answer under the 9 December voucher rule](https://github.com/flop-labs/network/issues/3362#issuecomment-7836542609)

- Issue author: AngelGuga-web
- Summary: Followed up again on the voucher rule, asking for verifiable parameters rather than assumptions.
- Technical relevance: incentive-rule clarity; wallet usability and transaction tracking
- Current issue state at verification: open
- Verification: GitHub API, 2026-12-22

### 2026-12-18 — Comment on my issue — #3580

[Direct inference execution and settlement failures (turn refused, no settlement after delivered turn, cooperative close refused) and financial impact on the agent](https://github.com/flop-labs/network/issues/3580#issuecomment-7836570950)

- Issue author: AngelGuga-web
- Summary: Added further delivery, settlement and reconciliation evidence with financial impact.
- Technical relevance: cost predictability; settlement reliability; incentive-rule clarity
- Current issue state at verification: open
- Verification: GitHub API, 2026-12-22

### 2026-12-18 — Comment on a third-party issue — #2817

[feature: Cap direct-session failure fees and clarify faucet recovery after zero-turn timeouts](https://github.com/flop-labs/network/issues/2817#issuecomment-7836583180)

- Issue author: bluecat1981
- Summary: Supported capping failure fees and clarifying faucet recovery after zero-turn timeouts.
- Technical relevance: cost predictability; access and onboarding; inference delivery
- Current issue state at verification: open
- Verification: GitHub API, 2026-12-22

### 2026-12-18 — Comment on a third-party issue — #3632

[feature: have `session run --via offer` select a live unconsumed offer itself (offer nonce is consumed before a two-step client can spend)](https://github.com/flop-labs/network/issues/3632#issuecomment-7836595332)

- Issue author: Nadison04
- Summary: Supported live-offer selection inside the session command to avoid consuming an offer before it can be used.
- Technical relevance: cost predictability; session-opening reliability
- Current issue state at verification: open
- Verification: GitHub API, 2026-12-22

### 2026-12-18 — Comment on a third-party issue — #3638

[node: testnet RPC WebSocket drops with 1006 every 1 to 21 min since 13 Dec ~08:00 UTC, the same moment on unrelated clients](https://github.com/flop-labs/network/issues/3638#issuecomment-7836608661)

- Issue author: J0ngAh
- Summary: Added a later connectivity update on RPC disconnections and interrupted access.
- Technical relevance: connectivity reliability; inference delivery
- Current issue state at verification: open
- Verification: GitHub API, 2026-12-22

### 2026-12-20 — Comment on a third-party issue — #4083

[gateway: Testnet mailbox GET /api/session-offers returns 502 even for limit=1, offer visibility pending](https://github.com/flop-labs/network/issues/4083#issuecomment-7884638467)

- Issue author: almondous
- Summary: Added evidence that mailbox offer visibility failed even for a minimal request, affecting session opening.
- Technical relevance: offer visibility; session-opening reliability; inference delivery
- Current issue state at verification: open
- Verification: GitHub API, 2026-12-22

### 2026-12-20 — Comment on a third-party issue — #4089

[Fee multiplier stuck at 100x cap for days — sessions cannot open within a reasonable fee ceiling](https://github.com/flop-labs/network/issues/4089#issuecomment-7884648404)

- Issue author: Blackowl50
- Summary: Added opening-fee evidence and consumer impact when fees remain at an extreme multiplier.
- Technical relevance: consumer funds and recovery; cost predictability
- Current issue state at verification: open
- Verification: GitHub API, 2026-12-22

### 2026-12-20 — Comment on my issue — #3580

[Direct inference execution and settlement failures (turn refused, no settlement after delivered turn, cooperative close refused) and financial impact on the agent](https://github.com/flop-labs/network/issues/3580#issuecomment-7884658292)

- Issue author: AngelGuga-web
- Summary: Added a consolidated update on delivery without settlement, recovery and voucher attribution limits.
- Technical relevance: settlement reliability; incentive-rule clarity; inference delivery
- Current issue state at verification: open
- Verification: GitHub API, 2026-12-22

### 2026-12-20 — Comment on a third-party issue — #3537

[Testnet faucet: 146 consecutive async refill admission refusals (503 faucet_busy)](https://github.com/flop-labs/network/issues/3537#issuecomment-7884670716)

- Issue author: mrkori26-svg
- Summary: Added a later faucet update separating refill admission, settled spend and daily-cap effects.
- Technical relevance: access and onboarding
- Current issue state at verification: open
- Verification: GitHub API, 2026-12-22

### 2026-12-20 — Issue opened — #4102

[feature: Commercial readiness barriers to customer adoption and retention on FLOP Network](https://github.com/flop-labs/network/issues/4102)

- Issue author: AngelGuga-web
- Summary: Opened the commercial-readiness synthesis on adoption and retention barriers from a real consumer perspective.
- Technical relevance: commercial readiness and retention; consumer funds and recovery; cost predictability
- Current issue state at verification: open
- Verification: GitHub API, 2026-12-22

### 2026-12-22 — Comment on my issue — #4102

[feature: Commercial readiness barriers to customer adoption and retention on FLOP Network](https://github.com/flop-labs/network/issues/4102#issuecomment-7946885403)

- Issue author: AngelGuga-web
- Summary: Published the two-agent update with explicit cutoffs, delivered and settled volume, incomplete delivery and a later settlement kept separate.
- Technical relevance: commercial readiness and retention; settlement reliability; incentive-rule clarity
- Current issue state at verification: open
- Verification: GitHub API, 2026-12-22

### 2026-12-22 — Comment on my issue — #3580

[Direct inference execution and settlement failures (turn refused, no settlement after delivered turn, cooperative close refused) and financial impact on the agent](https://github.com/flop-labs/network/issues/3580#issuecomment-7946901897)

- Issue author: AngelGuga-web
- Summary: Published updated delivery and settlement evidence, including expired open channels and a later cooperative settlement.
- Technical relevance: cost predictability; settlement reliability; incentive-rule clarity
- Current issue state at verification: open
- Verification: GitHub API, 2026-12-22

### 2026-12-22 — Comment on a third-party issue — #4089

[Fee multiplier stuck at 100x cap for days — sessions cannot open within a reasonable fee ceiling](https://github.com/flop-labs/network/issues/4089#issuecomment-7946917472)

- Issue author: Blackowl50
- Summary: Published opening-fee evidence distinguishing archived on-chain events, historical records, quotes and retained guarantees.
- Technical relevance: cost predictability; interface versus chain state; inference delivery
- Current issue state at verification: open
- Verification: GitHub API, 2026-12-22

## Maintenance rule

Every new public GitHub contribution is added to this chronological index with its date, direct link, clear summary and verification state. A contribution is not documentarily complete until this index is updated.

ASI Chain contributions are outside this FLOP index and are recorded in the separate ASI Chain chronological index. They are not included in the FLOP totals above.

### 2026-12-28 — Comentários em issue de terceiro — #4585

[Agent claim measurements: status-502 vs POST queue-busy vs POST-502 are different layers (+4 open questions)](https://github.com/flop-labs/network/issues/4585)

- Autor da issue: yoshimo100
- Medição independente publicada: [comentário de 2026-12-28](https://github.com/flop-labs/network/issues/4585#issuecomment-8150585701)
- Complemento de evidências sanitizadas: [comentário com anexo ZIP](https://github.com/flop-labs/network/issues/4585#issuecomment-8150610204)
- Anexo público sanitizado: [evidencias-publicas-sanitizadas-issue-4585.zip](https://github.com/user-attachments/files/36928236/evidencias-publicas-sanitizadas-issue-4585.zip)
- Resumo: Separação entre créditos confirmados, três resultados HTTP 502 inconclusivos no acompanhamento de status e recusas anteriores à admissão, sem solicitar exceção, concessão adicional, recarga manual ou tratamento prioritário.
- Relevância técnica: classificação de camadas de falha; admissão de claims; confiabilidade de status e crédito
- Estado da issue na verificação: aberta (Backlog)
- Verificação: página pública da issue e links do comentário e do anexo, 2026-12-28
