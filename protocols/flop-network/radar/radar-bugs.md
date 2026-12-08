# Radar de Bugs — Radar Web3

Companion document to [radar-web3-development.md](../radar-web3-development.md). This document covers the Bug Radar module and the 13 investigation records of 2026-11-30. It is not a list of 13 independent bugs.

## Proof level

Labels used here: **projected**, **implemented in code**, **tested locally**, **observed on FLOP**. Code presence does not prove a button was used successfully. A `Publicado` state in an index is editorial metadata, not a publication receipt.

## The Bug Radar module

**Implemented in code.** Files identified in the audited tree: `radar_bugs.py`, `evidencia_flop.py`, `evidencia_png.py`.

Implemented functionality, as identified in the code:

- Aggregation of operational diaries (Devnet, Testnet, manual observations).
- Identification of HTTP responses >= 400, uncertain states, released reservations and inconclusive sessions.
- Grouping by service and reference; duplicate prevention.
- Manual observation entry: service, title, description, reference, severity, safety flag. Records were to be written to `radar-bugs-observacoes.jsonl` with file locking, duplicate checking and disk synchronisation.
- Severity classification.
- Review of reports: title, type, situation, destination, team response, severity. Reviews were to be appended to `radar-bugs-revisoes.jsonl`; an earlier `radar-bugs.json` was also read.
- Preparation of technical reports, X post drafts, Portuguese/English materials, and PNG evidence export (`evidencia_png.py` renders text to PNG using Windows graphics resources, no external service).
- Restrictions on disclosure of possible vulnerabilities: such reports block public post/PNG and require a private destination. Filters exist for some secret patterns.
- Private TechnoCore drafts in `technocore/feedback.jsonl`.
- Distinction between current configuration and historical identity, and a statement that settled cost is unconfirmed when proof is missing.

**Not proven by code alone.** The manual-observations file `radar-bugs-observacoes.jsonl` and the review files `radar-bugs-revisoes.jsonl` were **not located** in the audited environment, and the active review files expected under the Radar preferences folder were not accessible there. The TechnoCore drafts file was not found in the audited environment. No automatic sending to X or GitHub exists in these modules; publication depended on an external procedure and review.

**Materials actually produced.** Materials for the HTTP 429 case exist: an evidence ZIP containing evidence, an English/Portuguese post and a technical report, and English and Portuguese images. Their existence is documented; their creation is not automatically attributed to one specific execution of the current export button.

**Functional evaluation by Angel — observed on FLOP (usability).** Clicking "Conciliar sessões" (Reconcile sessions) produced no visible change for Angel. This is documented as a usability observation, without attributing an unproven technical cause. Angel also corrected guidance that confused the Bug Radar tab with the FLOP Testnet tab.

## The 13 Muzi investigation records, 2026-11-30

Source: `REGISTROS_MUZI_2026-11-30.json`. General date of the facts: 2026-11-30; the file gives no individual time for each record. All thirteen are marked `Publicado`, with the same reference to flop-labs/network issue #1338, comment 7281151545, attributed there to AngelGuga-web. All are marked `registrado_no_radar: false` — the index reports an external publication, but does not demonstrate insertion of the records into the Bug Radar active storage. The comment was not re-verified in the audit.

**Correct count: 13 editorial records, not 13 independent bugs.** Two of them (10 and 13) are expressly improvements/findings. The others report problems, blockages, related symptoms, single cases or states still pending. The clearest groupings are: 03–04 (extension/confirmation), 05–07–11 (access to compute), 06–13 (costs/escrow), 08–10 (session keys), 09–12 (reconciliation of distinct channels).

The index gives mainly title, component and summary; it does not contain structured "expected", "impact" and "improvement" fields. Where those appear below, they are analytical formulations needed to organise the case, distinguished from what the index itself states. Page references below are to the two PDFs cited in the index — `relatorio-bugs-30-11-2026-PT(1).pdf` and `relatorio-muzi-flop-testnet-2026-11-30.pdf` — which were **not found in the accessible tree**. Their names are in the index; the PDFs are absent. That limits the reproduction, capture, hash and calculation details attributable to the records. Approximate fee totals in the PDFs are not uniform, per the index; consult extracts before recording an exact total.

### 01 — Official faucet returns HTTP 503 and does not credit the agent request

FLOP faucet, Testnet. The agent request remained without credit; the index notes that a manual recharge of the main account was confirmed. Page 3 of the absent bug report. Observed: HTTP 503 and lack of credit for that request. Expected, by inference: a conclusive response to the request and credit, or a verifiable reason for refusal. Impact: the agent had no balance to proceed. Pending: associate response, request and final state; do not assume the 503 alone caused the absence of credit.

### 02 — Explorer shows zero balance and divergent account data

Flopscan versus RPC/CLI, Testnet. On 2026-11-30 the index records **12.860157025178124334 FLOP** on RPC/CLI and **zero** on the Explorer. Page 4. Observed: divergence between interfaces. Expected: a balance shown with comparable network, account and block height. Impact: difficulty checking funds. Hypotheses to verify: indexing, network/account selected, or delay; the index does not establish the cause.

### 03 — Talisman and Polkadot.js leave approval without a conclusive return

Extensions and transfer, Testnet. A transfer of **0.5 FLOP** is reported to have reached the network on the third attempt. Pages 4–5. Observed: absence of clear confirmation in the flow of the attempts. Expected: a state distinguishable between pending, failed and completed sending. Impact: risk of repetition or duplication. There is no proof in the index of three effective transfers. Related to 04.

### 04 — Talisman shows zkVerify and a block incompatible with FLOP Testnet

Talisman, Testnet. The screen is reported to have shown block **5,045,675**, while the transfer was associated with block **462,964** on FLOP Testnet. Page 5. Observed: incompatible visual identification. Expected: the extension should clearly indicate the network and block relevant to the transaction. Impact: difficulty checking the signature and risk of interpreting data from the wrong network. Pending: captures and full screen context to determine the origin of the divergence. Related to 03.

### 05 — Chat HTLC blocked by lack of an EconomicCritical profile

FLOP CLI / attestation profile, Testnet. On 2026-11-30 the index says no profile or confirmed requirements hex existed and chat commands did not complete. Page 6. Observed: blocked flow. Expected: a documented requirement and an error that allows the profile to be configured correctly. Impact: impossibility of completing that chat path. Hypothesis: missing configuration/documentation; the index does not prove a protocol defect. Related to 07 and 11, as difficulty accessing compute.

### 06 — `session run` via `auto` returns an uncertain result and charges a fee

FLOP CLI / ComputeChannel, Testnet. The attempt is reported to have failed with `FundsUnavailable`; the cited channel was not created, but a fee was charged. Page 7. Observed: failure and transaction cost. Expected: result and cost explained before/after the attempt. Impact: spend without a usable channel. Caution: the fee of a failed transaction is not equivalent to a charge for an inference; an extract and hash are needed to qualify the amount. Related to 13.

### 07 — `session run` via `offer` returns `fetch failed`

FLOP CLI / offers, Testnet. The index says no recoverable offer existed, although a miner endpoint responded to the HTTP challenge. Page 8. Observed: failure in recovering/using the offer. Expected: a usable offer, or a diagnosis of the step that failed. Impact: contracting attempt interrupted. Hypotheses: offer discovery, route, availability or compatibility; a response to the HTTP challenge does **not** prove the offer was fit for the session. Related to 05 and 11.

### 08 — Second session key fails without a legible error

FlopSessionKeys, Testnet. Creation for the same `owner/delegate` pair failed; revoking the previous key allowed a new session. Pages 8–9. The index itself says: evidence of one case. Expected: a rule on coexistence/replacement of keys and an intelligible error. Impact: blockage and need for revocation without clear guidance. Hypothesis: restriction on the pair or state of the previous key; do not generalise one occurrence as a recurring defect. Related to the warning in 10.

### 09 — Old Radar channel open without a validated turn

ComputeChannel / Radar, Testnet. The summary says the local diary reached a signature for `timeout`, **without a terminal refund event**. Pages 9–10. It expressly instructs to link to the case already identified by the journal, without duplicating it. Expected: reconciliation to a terminal state and proof of release or spend. Impact: escrow with uncertain destination in the available record. **Do not state refund or loss:** absence of an event in the diary is a documentary gap. Related to the channel flows in 12, but described as the old Radar channel, not the same channel as the Muse channel.

### 10 — Session key expiry warning

FlopSessionKeys / interface, Testnet. A new session would expire at block **550,315**, per the report. Page 10. Classified in the index as **experience/improvement, not a proven failure**. Expected: expiry deadline/block height visible and a useful warning. Potential impact: attempts with an expired key. Proposal: a warning linked to the network block; converting a block to a time is only an estimate. Related to 08.

### 11 — Gateway and broker unstable, no web flow for Testnet

Gateway/broker, Testnet. The summary reports an intermittent catalogue and routes with **404 or unavailability** on 2026-11-30. Pages 10–11. Expected: documented routes or clear unavailability states. Impact: discovery and contracting impaired. Pending: separate each route, time and response; "no web flow" may represent a product/documentation gap, not necessarily a bug with the same cause. Related to 05 and 07.

### 12 — Muse channel via `force` open, without a computed turn

FLOP CLI / ComputeChannel, Testnet. The index records **two** delegate channels opened by `force`, both in `pendingAck`, with `lockedComputeConsumed = 0` and no computed turn at the close of the text. Pages 11–12. Expected: progress to a turn/receipt or a recoverable terminal state. Impact: escrow committed without confirmed compute at that moment. Temporal state: the file itself asks to check whether it changed afterwards; a third attempt started at approximately **10:56** was also recorded as unreconciled. Do not treat the two channels and the third attempt as three independent bugs.

### 13 — Minimum escrow and origin of the debit in `session run`

CLI / documentation, Testnet. The recorded research indicates that **4–5 FLOP is not a general requirement** and that the CLI signs with the *delegate* wallet. Pages 12–13. The index instructs to treat this as a **finding/documentation, not a proven network failure**. Expected: explicit escrow requirements and paying wallet. Impact: financial estimates or attempts misunderstood. Proposal: document parameters per flow and the origin of the debit. Related directly to 06 and to the cost questions in 12.

## What remains pending

- The two PDFs cited in the index (`relatorio-bugs-30-11-2026-PT(1).pdf`, `relatorio-muzi-flop-testnet-2026-11-30.pdf`) were not found in the accessible tree.
- The manual-observations and review files (`radar-bugs-observacoes.jsonl`, `radar-bugs-revisoes.jsonl`) were not located in the audited environment.
- The comment on issue #1338 (comment 7281151545) was not re-verified in the audit; cross-check it against the content actually published before citing it as the publication of these records.
- Cross-check these records against the investigations already documented by Muse, avoiding duplication and artificial inflation of the contribution count.
