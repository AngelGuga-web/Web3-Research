# Radar Web3 — Development and Integration with FLOP Network

Development stage before Muse. Period: 2026-11-20 to early December 2026. Environments: FLOP Devnet, then FLOP Testnet.

## Source and verification status

This document integrates the Radar Web3 report supplied by Angel on 2026-12-08 (prepared by ChatGPT, which supported the Radar development). That report was itself compiled from recovered development conversations and earlier audits; it states that no full audit of the source code was performed at that stage and that not all original files, logs or intermediate versions were recovered.

## Audit provenance — Executor documentary audit, 2026-12-08

This document was updated with the ChatGPT Executor documentary audit of 2026-12-08. The audit was read-only, on the original Radar folder on Angelica's computer (the audited tree `RADAR_WEB3_V04` and its backups, in the folder `FLOP e agente de IA`). No Radar code was executed, no network queries, inferences or wallet operations were performed, and no files were altered.

The audit is a documentary complement, still subject to new additions. This document was reviewed in the joint ChatGPT review of 2026-12-08 and the structure is approved; pending items are listed as limitations, not as a block on the document's status.

Cross-checks performed for this record:

- **2026-11-28 settlements — corrected after the 2026-12-08 documentary audit:** the master registry records two Radar settlements on 2026-11-28, miner m16, Qwen3-8B, miner paid 2.975 FLOP each — minerPaid equivalent to 2.975 FLOP only if the diary unit has 18 decimals; each preparation records escrow integer `3500000000000000000`; the scale and accounting interpretation must be checked against the protocol/extract before publishing definitive values — before the voucher cutoff (block 448897), earning no vouchers. Their documentary status is **not equal**:
  - **Block 359183 is locally documented:** a session diary in the consolidation folder `CONSOLIDACAO_TESTNET_359183` records phases `initialized`, `prepared`, `signature_received`, `output_verified`, `settled`, with the last entry at block 359183, state `Closed`, settlement data and a response. A second diary in the same folder also ends `settled` with a receipt, but has no block field in its last line; the pre-consolidation backup ends at `output_verified`. This is local documentary evidence, **not** on-chain confirmation; on-chain reconciliation is still pending.
  - **Block 357914 is not verified in the audited files:** the string `357914` was not found in the text/code files examined in the 2026-12-08 audit. It remains mentioned in the request and in the master registry, but it is not proven by the files located in that audit. It must not be presented as equally documented to 359183.
  - **Channel-ID divergence (partially clarified in the second audit):** the consolidation diary whose filename ends with one channel ID contains, in its own lines, another channel ID. The second audit found session B's file uses channel A's prefix in its name, but its events are internally coherent for B, and the pre-consolidation backup already contained channel B — see [radar/testnet-session-reconciliation.md](radar/testnet-session-reconciliation.md). Neither full ID is published as the confirmed channel until it is reconciled on-chain in an authorised separate check. The truncated identifiers `0xebe224b9…` and `0xdcd68e7a…` from the master registry are retained only as the registry's partial record, and their association to a specific block is not certified here.
- **Confirmed in the master registry:** a parked Radar channel, escrow 0.1 FLOP, channel `0x0b5f22953d9785b7cf21e80a980041452306e2ba44c78ddc438d076e1e0f09e4`, still Open at the last check on 2026-12-07; Angel decided to leave it parked. The full identifier is published here because Angel authorised public exposure of the FLOP/Radar test operations to allow independent verification; the state given is the state at the last check on 2026-12-07, not necessarily the current state.
- **Confirmed in a redacted v0.4.10 source snapshot, inspected locally for inspection only:** `agente_flop.py` and `ponte_talisman.py` exist; the application identifies itself as "Radar Web3 v0.4.10". `agente_flop.py` contains the first-model constant `qwen/qwen2.5-0.5b-instruct`, a 16-token first request, Devnet gateway handling, and the error string "gateway channel pool is full". The snapshot was inspected locally for inspection only and must not be used to run the application. Source code is not published here.
- **Not independently verified in this step:** the detailed day-by-day Devnet events (v0.2 on 2026-11-20, the 25 FLOP test balance, the 2026-11-21 identity validation, the HTTP 402 audit of 2026-11-22, the 15 local tests, the `ponte_talisman.py` work of 2026-11-23, the miner investigation of 2026-11-27). Those items are reported here as stated in the Radar report, with their provenance marked. See [Materials to recover / gaps](#materials-to-recover--gaps).

File names in this document are historical references only. Their mention is not authorisation to publish source code or original files.

## Original evidence, 2026-11-20

ChatGPT directly examined, via screenshots provided by Angelica, two documents: `HISTORICO_FLOP.txt`, updated 2026-11-20, and `LEIA_PRIMEIRO.txt`, identified as Radar Web3 v0.4.1. The original files were not made available to the Executor in that stage, so the contents below are recorded as **visually examined by ChatGPT**, not as independently re-verified from the original files here.

`HISTORICO_FLOP.txt` records:

- SubWallet connection to the RPC refused.
- Talisman connection without `/websocket` refused.
- Automatic faucet connection without opening the wallet.
- Talisman connection with `/websocket` working.
- Visible receipt of 25 test FLOP.
- Local keyword search in v0.2.
- Devnet balance query.
- Cataloguing of three Qwen models.
- Polkadot.js not yet tested.
- v0.3 added a DID panel, gateway diagnosis, quota query and optional inference.

The v0.4.1 manual (`LEIA_PRIMEIRO.txt`) documents:

- HTTPS keyword search.
- Devnet network and balance query.
- Model catalogue.
- DID identity guidance.
- Public gateway diagnosis.
- Quota query.
- Optional inference with credential and authorisation.
- Configurable token limit of 16 to 128 tokens.
- Cost estimate.
- Talisman connection and registration procedures.
- Revocation and security procedures.

**Inconsistency preserved:** one section of the v0.4.1 manual states that Radar does not interact with Talisman, while another presents Talisman connection and registration procedures. This is recorded as possibly partially outdated documentation. No definitive cause is attributed.

## Validation levels

This document distinguishes four explicit labels, and does not treat one as proof of another:

- **Projected** — a behaviour or flow that was planned or designed. A plan is not implementation.
- **Implemented in code** — a behaviour, constant, or error handler found in the source. This shows the code was written to handle that case. It is not, by itself, proof that the case occurred, or that it occurred on a specific date.
- **Tested locally** — a behaviour exercised in a local test. Local tests prove the agent's internal operation under local conditions. They do not prove an operation on the network.
- **Observed on FLOP** — a behaviour confirmed by an on-chain event, a settlement receipt, or a verified public record. Only this level counts as network validation. A dated operational log or local diary is local documentary evidence; it is **not** by itself independent on-chain confirmation. Only an on-chain event or a finalised-chain check counts as independent on-chain confirmation.

In particular, the presence of error handling for a given error in the code is not, by itself, proof that the error occurred on a specific date. A dated error occurrence needs its own dated evidence, such as an audit record, a log, or a receipt with that date. Where this document gives a date for an error, the date comes from the Radar report or an audit summary, not from the mere presence of the handler in the code.

## Provenance of the Devnet chronology

The Devnet chronology in this document (2026-11-20 to 2026-11-27) is **not** based solely on the ChatGPT historical Radar report. Later audits recovered additional documentary sources: the Executor documentary audit of 2026-12-08 examined the original Radar folder, and ChatGPT directly examined screenshots, provided by Angelica, of `HISTORICO_FLOP.txt` (updated 2026-11-20) and `LEIA_PRIMEIRO.txt` (Radar Web3 v0.4.1) — see [Original evidence, 2026-11-20](#original-evidence-2026-11-20). Items that still rest only on the historical report are marked accordingly, and unverified items are listed in [Materials to recover / gaps](#materials-to-recover--gaps). The original files examined by screenshot were not made available to the Executor in that stage, so their contents are recorded as examined by ChatGPT, not as independently re-verified here.

## Documentary audit — inventory, 2026-12-08

The Executor audit found the original Radar tree far more extensive than the redacted v0.4.10 snapshot previously held. The latest tree found in the audited environment is `RADAR_WEB3_V04`; its `LEIA_PRIMEIRO.txt` still identifies it as **v0.4.10**, but several sources were modified until 2026-11-30. "v0.4.10" therefore identifies the documented base; it does not by itself describe the whole later state of that folder. The audit could not state that this is the most recent copy on the whole computer — the inventory was restricted to the environment made available.

- **v0.3 backup**, dated in the file system 2026-11-20: sources and instructions identified as v0.3.
- **v0.4.5, v0.4.6, v0.4.7, v0.4.8 and v0.4.9 backups**, all dated 2026-11-20. Their manuals show the evolution of preference persistence, the Talisman local-page link, inference limits, receipts, the Testnet tab and processing diagnosis. Assigning each line of code to a version requires a full comparison of the snapshots.
- **v0.4.10 base and `RADAR_WEB3_V0410_BACKUP_*` snapshots, 2026-11-21:** HTTP 429, first inference, reconciliation, DID, eligibility, Testnet, Devnet receipts, bugs, bilingual evidence, optimisation and TechnoCore.
- **`BACKUP_*` steps, 2026-11-21 to 2026-11-29:** gateway, child key, security, gates, persistence, recovery, Talisman, consolidation and Bug Radar. Many contain `SHA256`-before/after files. The audit did not declare that all hashes were revalidated.
- **v0.2 folder not found:** `HISTORICO_FLOP.txt` mentions v0.2 extracted to a Desktop folder `Radar WEB3 > RADAR_WEB3_V02`; that folder was not found in the audited tree. Absence from the audited tree does not prove it does not exist elsewhere.
- **Operational records absent from the audited environment:** the manual points to `%LOCALAPPDATA%\RadarWeb3` for preferences, `inferencias.jsonl` and `diagnostico-devnet.txt`, but that folder was not present in the audited environment. That does not prove it does not exist on the Windows machine Angelica used before. The original PEM file, the wallet and a complete file of earlier conversations were not sought or opened.
- **ZIP files and images** in the main folder (compressed copies v0.3/v0.4/v0.4.5 and HTTP 429 material) were confirmed to exist; their contents were not exhaustively compared with the extracted folders.
- **Version-number caution:** names such as `V3` on receipt sheets belong to the evidence format/protocol and must not be presented as an application version. No inventory was found proving all versions before v0.3.
- **v0.4.1 — existence recorded, content not available to the Executor in this stage:** a v0.4.1 manual and `HISTORICO_FLOP.txt` were recovered by Angelica and Muse from the Desktop folder. The Executor did not have access to the content of that manual in this stage, so no specific functionality and no precise modification date are attributed to v0.4.1 here. See the version table in section 19.
- **Two PDFs cited in `REGISTROS_MUZI_2026-11-30.json` were not found in the accessible tree:** `relatorio-bugs-30-11-2026-PT(1).pdf` and `relatorio-muzi-flop-testnet-2026-11-30.pdf`. Their names are in the index; the PDFs are absent. That limits the reproduction, capture, hash and calculation details attributable to the 13 records (see [radar/radar-bugs.md](radar/radar-bugs.md)).

## Architecture found in the audited tree

The application is predominantly Python, with a Tkinter interface in `radar.py`. Modules identified in the audited sources include `agente_flop.py` (gateway requests, quota query, DID and credential validation, estimate/cap, preflight, inference, error handling, receipts, blocking and reconciliation of uncertain attempts), `flop_leitura.py`, `redes_flop.py`, `diagnostico_flop.py`, `mcp_flop_publico.py` (public Substrate/RPC reading, SS58 normalisation, balance, network profiles, miner/offer/catalogue exploration and diagnosis), `identidade_flop.py`, `technocore.py`, `technocore_contribuicoes.py` (DID Ed25519, proof of possession / local signing, TechnoCore contribution flows), `gate_testnet.py`, `testnet_agente.py`, `faucet_testnet.py` (Testnet readiness rules, identity/network separation, events, financial proof, activity record, faucet-flow attempt), `ponte_talisman.py`, `talisman_aba_extensao.py`, `talisman_*.cjs`, `forceopen_talisman.mjs` (local Python/Node bridge and extension, signatures, session policy, channel preparation, forced-open attempt and reconciliation), and `radar_bugs.py`, `evidencia_flop.py`, `evidencia_png.py` (observation records, cases, report material and evidence export). Code present does not prove successful execution of each path; results vary with network state, and the audit made no live query.

Dependencies recorded in the audited tree: the bridge `package.json` declares Node `>=24` and `@polkadot/keyring` 14.0.3, `@polkadot/util-crypto` 14.0.3 and `@polkadot/api` 16.5.4; `runtime/forceopen/package.json` declares `@flop-labs/client` ^0.2.2 and `@noble/curves` ^2.4.0. The old manual's statement that the Python core uses standard libraries does not describe the Node dependencies later added to the bridge. The `runtime` folder's thousands of third-party files do not represent thousands of Radar's own components.

The v0.4.10 manual is outdated against the later sources: it says the Testnet profile has no endpoint, while the later `manifesto_testnet.json` contains RPC and the genesis hash but leaves many admission, gateway, inference and receipt fields `null`. A public description must date both states and must not attribute the final state to the old manual.

## The 13 Muzi investigation records, 2026-11-30

Full detail is in [radar/radar-bugs.md](radar/radar-bugs.md). Summary: `REGISTROS_MUZI_2026-11-30.json` is a structured draft of **13 editorial investigation records**, all dated 2026-11-30, all marked `Publicado` with the same reference to issue #1338, comment 7281151545, and all marked `registrado_no_radar: false` — the index reports an external publication, but does not demonstrate insertion into the Bug Radar active storage. The comment was not re-verified in the audit. **They are not 13 independent bugs.** Two records (10, expiry warning; 13, minimum escrow / debit origin) are expressly improvements/findings. The two PDFs cited in the index were not found in the accessible tree.

## 1. Origin and purpose

Radar Web3 was conceived by Angel as her own artificial intelligence agent for investigating, monitoring and interacting with the Web3 ecosystem. Integration with FLOP arose as an opportunity to use decentralized infrastructure to buy AI compute.

The intended purpose was not only to use a chatbot or to perform the conventional tasks of a campaign. Angel intended to develop an agent able to:

- Investigate information and opportunities in Web3.
- Access decentralized AI infrastructure.
- Consult available models.
- Identify compute providers.
- Evaluate contracting conditions.
- Consult operational costs.
- Request inferences.
- Validate responses and results.
- Record consumption and settlement.
- Operate within financial limits authorised in advance.
- Evolve, in future, towards operation with greater autonomy.

The long-term view was that agents could buy their own compute through decentralized infrastructure, respecting operational and financial limits set by their owners. That view came from Angel's interest in agent autonomy and in decentralized access to AI.

## 2. Concept of operation

Radar was structured conceptually as a buyer and orchestrator of compute. The intended flow was:

1. Receive a task.
2. Identify the suitable model.
3. Consult compute availability.
4. Evaluate the estimated cost.
5. Verify the authorised limits.
6. Buy compute.
7. Receive the response.
8. Consult the result of the operation.
9. Verify consumption, receipt and settlement.
10. Record the history.

The architecture separated the ability to request compute from the responsibility to authorise spending and financial movements. This flow was a development objective. Not all of its steps were fully automated or validated during the initial period.

## 3. Early evolution — v0.2, 2026-11-20

Records on 2026-11-20 indicated an initial Radar version identified as v0.2, as documented in `HISTORICO_FLOP.txt` examined by ChatGPT via screenshots (see [Original evidence, 2026-11-20](#original-evidence-2026-11-20)). The v0.2 folder itself was not found in the 2026-12-08 audited tree (see [Documentary audit — inventory, 2026-12-08](#documentary-audit--inventory-2026-12-08)); absence from that tree does not prove it does not exist elsewhere. Activities included:

- Investigating the FLOP documentation.
- Consulting the Devnet infrastructure.
- Communicating with the network RPC.
- Consulting the test balance.
- Investigating the model catalogue.
- Identifying compute contracting possibilities.

Endpoint investigated: `wss://rpc.devnet.flop.network/websocket`.

A test balance query of 25 FLOP was recorded at that time. Models identified in the catalogue included Qwen2.5-0.5B-Instruct, Qwen3-14B and Qwen3-Coder-30B. Availability in the catalogue did not necessarily mean all models were authorised for use by the agent credential. That distinction became an important point of the investigation.

## 4. Decentralized identity

Development included the use of a decentralized identity based on `did:key` and Ed25519. Investigated items included agent identity, proof of possession, local signing, authentication, the difference between identity and operational authorisation, and preserving identity during program updates.

On 2026-11-21, local validation of possession of the Ed25519 identity was recorded. (Information from the ChatGPT historical Radar report, pending recovery of the original records.) The cryptographic material was protected by an encrypted PEM file.

Angel expressly established that development must not alter the original DID, the Talisman wallet, existing keys, identity files, or credentials already deployed. The objective was to preserve continuity of the agent identity during development.

Local identity validation must not be presented as proof of a transaction or a settled inference on FLOP.

## 4a. Decentralized identity reconciliation (DID)

Full investigation: [radar/did-reconciliation.md](radar/did-reconciliation.md).

In November 2026, the Radar Web3 identity audit found a divergent textual reference in the project memory. The operational DID recorded in Radar, in the available Devnet evidence and in the TechnoCore receipt was the same:

`did:key:z6MktNat7CTCQtzCKG75HmqZ1iqqqyP88SGkjUFsEiyxe1Lj`

The divergent reference, published in full in issue #1559 and in the companion document, has 55 characters against 56 in the original and contains a lowercase `l`, excluded from the Base58 alphabet accepted by Radar's validation in `identidade_flop.py`. It therefore does not even pass Radar's format validation.

The divergent reference appears in issue #1559 as a reference to a "separate project record" and in recovered messages of 2026-11-26 as text from the project memory. It was not found in the local text and code files examined. No evidence was found that it was used as an operational identity, generated as a second cryptographic identity, imported, or used to sign operations. A transcription or record error remains plausible but is not proven; the exact origin remains unknown.

Chronology: on 2026-11-21 Angel required the original DID to be preserved exactly, including the `did:key:` prefix, and no new identity to be created or published without her review; on 2026-11-24 she omitted the DID from a faucet request because of a perceived divergence in a local file, and the guidance was to preserve the original DID and the Talisman wallet; on 2026-11-26 publication was interrupted while the identifiers were checked, and issue #1559 was opened at 13:36 UTC, recording both texts and declaring the original as the operational DID. The first provable appearance of the divergent sequence is in the 2026-11-26 comparison and then in the issue.

Issue #1559 mainly concerns Testnet gateway access for Qwen3-14B (HTTP 402 `payment_required`, no settlement in that attempt). It asks whether any DID reference affects authorisation or attribution; it does not state that the divergence caused the 402, and no causal relation is established here. The issue remains open; its only comment suggests an alternative route via `ComputeChannel` without answering the DID question.

This is classified as a decentralized identity investigation, documentary integrity, operational security, evidence reconciliation and authentication consistency. It is **not** a confirmed FLOP bug, **not** evidence that a second identity was effectively created, and **not** presented as definitively solved. It is part of the existing public contribution #1559, not a new issue.

## 5. Integration with a Web3 wallet

From the start, Angel established that Talisman would be her main wallet for FLOP operations. Integration had to preserve her control over signatures and movements.

The intended architecture separated agent identity, owner identity, wallet, operational authorisation, transaction signing, and financial limits.

Angel determined that the program must not receive the wallet seed phrase. Operations involving financial movements, channel opening or signatures had to present estimated costs in advance and respect the owner's specific authorisation. Concern for security and cost control was a permanent requirement from Angel, not a characteristic introduced only by technical assistance.

## 6. Gateway and AI model integration

During the Devnet stage, the following were investigated: inference gateway, access credentials, model catalogue, provider availability, usage authorisations, consumption limits, cost estimates, inference receipts, and the states of reservation, release and settlement.

One objective was to use a small, low-cost model first to prove the flow. The model authorised for a specific test was Qwen/Qwen2.5-0.5B-Instruct. This is corroborated in the source snapshot: `agente_flop.py` defines `MODELO_PRIMEIRA = 'qwen/qwen2.5-0.5b-instruct'` and prepares a first request with 16 output tokens.

Per the Radar report, Angel's authorisation for that test was: a single real request, up to 16 output tokens, a consumption cap of 0.000021 FLOP of gateway quota, prior confirmation of credential validity, confirmation of model availability, recording of the response and operation identifier, and verification of consumption and settlement receipt. In case of timeout or uncertain result, the instruction was to consult the state of the operation by its original identifier, without resending automatically, to avoid duplicating operations and spending. The 0.000021 FLOP cap was not corroborated in the redacted source snapshot in this step; it is recorded as stated in the Radar report.

## 7. Devnet error investigation

Full dated detail is in [radar/devnet-investigations.md](radar/devnet-investigations.md). In summary, the dated Devnet logs record HTTP 429 on 2026-11-21 (11:21:04 UTC, `gateway channel pool is full`, no model output, no confirmed settled spend), HTTP 402 on 2026-11-21 (preflight 200, 48 providers, estimate about 0.000019 FLOP below the 0.000021 FLOP cap, refused after about 5.3 s, no proof of charge, reservation or settlement), HTTP 524 (indeterminate, receipt queries later `released`), HTTP 401 (Qwen3-14B, no positive result), HTTP 404 associated with an owner receipt query (not an inference returning 404), and HTTP 503 in the 2026-11-30 records (faucet and gateway/broker; the occurrences are not unified as one cause without individual responses).

## 8. Credentials and operational authorisation

During the investigation, it was necessary to distinguish owner credential, agent identity, temporary authorisation, ephemeral key, permission to use a given model, and gateway limits.

In records of 2026-11-21, as reported in the ChatGPT historical Radar report (pending recovery of the original records), the Devnet credential showed information related to a 100 FLOP quota and authorisation for the Qwen2.5-0.5B-Instruct model. There were, however, limitations related to the validity and renewal of the authorisation. The 2026-11-22 audit recorded an owner authorisation expired on 2026-11-21. Available quota did not guarantee that the authorisation remained valid. That distinction was incorporated into Radar's investigative logic.

## 9. Radar Web3 v0.4.10, 2026-11-22

On 2026-11-22, development already had records associated with version v0.4.10. (Information from the ChatGPT historical Radar report, pending recovery of the original records.) The stage involved review of security mechanisms, handling of uncertain responses, and prevention of duplicated operations. The file identified in the development records was `agente_flop.py`.

Adjustments recorded included: treating null or missing values as unknown information; preventing duplication of operations; differentiating OWNER and EPHEMERAL authorisations; preserving operational history; verifying authorised limits; and handling responses without conclusive receipts.

The ChatGPT historical Radar report indicates approval of 15 local tests on 2026-11-22. **That test report was not located in the 2026-12-08 documentary audit of the original folder.** It is therefore still recorded as reported in the historical report, pending recovery — not as found, and not as independently verified. These tests concerned the internal operation of the agent and do not represent 15 inferences performed on FLOP. This is the **tested locally** level above — not network validation.

The intervention recorded in that round was restricted to `agente_flop.py`. The histories indicate that hashes were recorded for change control, but those values must be recovered from the original files before any publication. They were not verified in this step.

## 10. Development and security policy

Angel established explicit rules for development work, including: do not delete existing functionality without authorisation; do not overwrite operational files indiscriminately; do not alter the DID, wallet, or existing cryptographic material; preserve histories and records; make minimal, justified changes; prioritise reversible changes; test locally before real operations; preserve backups; respect cost limits; and do not automatically repeat operations with uncertain results.

These guidelines show Angel's participation in defining the operational governance of the agent. Technical implementation was carried out with AI assistance, but security, authorisation and continuity conditions were defined and approved by the owner of the project. Angel is the intellectual author of the project: its conception, direction, objectives, autonomy limits, security conditions and operational criteria are hers. Code implementation with ChatGPT assistance is a separate activity and must not be confused with that authorship.

## 11. Talisman integration bridge, 2026-11-23

On 2026-11-23, work was recorded on local integration between Radar, the Talisman wallet and the Node.js environment. (Information from the ChatGPT historical Radar report, pending recovery of the original records.) The file identified was `ponte_talisman.py`. The redacted snapshot confirms this file exists; it is a local bridge that receives only the account and public results from Talisman.

The records mention adjustments to communication with the integration bridge, and the creation of a backup before the change. That stage should be complemented by review of the original files to identify precisely the functions implemented, dependencies used, communication architecture, signing flow, operational limits, tests performed, and confirmed results. No functionality should be attributed to the bridge that cannot be verified in the code or in the available records.

## 12. Transition from Devnet to Testnet

Given the operational limitations found on Devnet, development concentrated on preparation for Testnet. The transition involved preserving the original identity, keeping the Talisman wallet, configuring the network environment, investigating available endpoints, consulting the mechanisms for obtaining test FLOP, investigating miners, evaluating models, and investigating offers and contracting conditions.

On 2026-11-24, FLOP Testnet was added to the Talisman wallet. In the following days, investigations continued on resource availability, faucet, gateway access, and compute contracting.

On 2026-11-27, investigation records indicated differences in miner availability status, including m14, m10, m15 and m16. (Information from the ChatGPT historical Radar report, pending recovery of the original records.) An indication of `ready:true` was not, by itself, taken as proof that an operation would complete successfully. There were also records of problems involving expired channels and absence of cooperative settlement.

## 13. First Testnet settlements, 2026-11-28

Full reconciliation is in [radar/testnet-session-reconciliation.md](radar/testnet-session-reconciliation.md). Summary: two local sessions, **A and B**, both `qwen/qwen3-8b`, each with phases `initialized` → `prepared` → `signature_received` → `output_verified` → `settled`, one verified turn each, a receipt and a response in the final event. Session A started 2026-11-28, 21:19:10 UTC, channel `0xebe224…`, with no `block` field in its final event. Session B started 21:42:38 UTC, channel `0xdcd68…`, state `Closed`, **`block: 359183`**. The filename divergence is partially clarified there; neither full channel ID is published as confirmed until reconciled on-chain. Both `minerPaid` values are 2.975 FLOP only if the diary unit has 18 decimals. **Block 357914 is not verified in the audited files.** On-chain finalisation and receipt authenticity were not verified in the audit.

**Caveat:** channel settlement is not, by itself, full proof of a validated inference response. Before classifying these operations as fully validated inferences, the on-chain events, the responses received, and the available receipts must be reconciled. The two settlements predate the voucher cutoff (block 448897) and earned no vouchers.

## 14. Public contributions before Muse

Angel's participation on FLOP GitHub also has records before 2026-11-30:

- Issue #584, 2026-11-22 — request related to the Devnet wallet and restoration of gateway authorisation. https://github.com/flop-labs/network/issues/584
- Issue #1559, 2026-11-26 — request related to Testnet gateway authorisation, Radar Web3 and Qwen3-14B. https://github.com/flop-labs/network/issues/1559 — It contains a specific section, "DID identity reconciliation", recording the divergent DID reference found in the project memory; see [radar/did-reconciliation.md](radar/did-reconciliation.md). The DID investigation is part of this existing contribution, not a new issue.
- Comment on issue #1338, 2026-11-29 — record related to direct inference and cooperative settlement. https://github.com/flop-labs/network/issues/1338#issuecomment-7253770875

These references were verified individually in the GitHub API on 2026-12-08 (authorship, dates, titles). Access requests remain classified as complementary operational records, not as code fixes or technical investigations of equivalent complexity to the later bug reports.

## 15. Educational production and public documentation

Radar Web3 was also used as the identity of a project for monitoring and communicating about Web3 technologies. During the initial stage, materials were worked on about: how FLOP works; the role of agents; the role of miners; the role of validators; decentralized compute contracting; the difference between using models and providing infrastructure; and the difficulties found during testing.

Angel showed interest in understanding the mechanisms before producing public explanations. The materials should be recovered, when available, with their respective records and dates. Drafts must not be presented as publications actually made without confirmation.

## 16. Angel's intellectual participation

Angel's work must not be confused with direct programming. Her participation concentrated on: conceiving the Radar Web3 agent; defining objectives; directing development; defining autonomy limits; approving operations; controlling costs; defining security conditions; questioning FLOP mechanisms; investigating causes of failures; evaluating usability difficulties; validating presented results; deciding on continuation or interruption of operations; producing and reviewing educational content; and preserving the identity and history of the project.

Code implementation, deeper technical analysis and script preparation were carried out with AI assistance. Angel's differential was the ability to conduct that process without training in software engineering, while participating in its decisions and objectives.

## 17. Competencies demonstrated during development

The Radar Web3 stage adds dimensions not fully represented by the later FLOP operational history:

- **Product Research** — investigation of decentralized AI infrastructure, including models, providers, gateway and contracting mechanisms.
- **User Experience** — identification of difficulties related to authentication, availability, authorisation, costs, error communication and result confirmation.
- **Functional Testing** — performance and monitoring of local tests, integration tests and attempts to operate in real test environments.
- **Technical Feedback** — identification, recording and communication of unexpected behaviour and operational limitations.
- **AI Agent Direction** — conception, objective-setting and direction of the development of her own agent.
- **Operational Governance** — definition of autonomy limits, approval criteria, security mechanisms and cost-control rules.
- **Evidence-based Validation** — requirement for operation identifiers, receipts, consumption confirmation, and distinction between apparent responses and effectively proven results.

These competencies must be presented respecting the development stage and the division of responsibilities between Angel and AI.

## 18. Transition to Muse, 2026-11-30

On 2026-11-30, the stage of joint work between Angel and Muse began. That new phase made it possible to deepen and make FLOP Testnet operation more efficient.

Radar had provided: initial knowledge of the infrastructure; experience with decentralized identity; wallet integration; gateway investigation; knowledge of models and miners; security rules; cost control; experience with operational errors; first settlement records; and initial GitHub contributions.

Muse worked on an experience that already existed. Its contribution involved operational evolution, investigation of new flows, task automation, miner diversification, fee monitoring, and deeper documentation.

The decision to use Muse as the main agent was taken by Angel for operational efficiency and to reduce the strain related to development and resource use.

Radar Web3 is a project in development, currently paused since early December 2026. It is not a finished product, and it is not abandoned. Its development may be resumed in future by Angel's decision.

## 19. Consolidated chronology

| Date | Milestone |
|---|---|
| 2026-11-20 | v0.2 records; Devnet investigation, RPC, balance and model catalogue. v0.3 backup and v0.4.5–v0.4.9 backups dated 2026-11-20 (audit, 2026-12-08). v0.2 folder not found in the audited tree. |
| 2026-11-21 | Local validation of Ed25519 identity; credential investigation; HTTP 429 recorded. Angel required the original DID to be preserved exactly, including the `did:key:` prefix. v0.4.10 base and `RADAR_WEB3_V0410_BACKUP_*` snapshots (audit, 2026-12-08). Devnet logs: HTTP 524 (indeterminate) and HTTP 401, no positive result. |
| 2026-11-22 | Audit of v0.4.10; security adjustments; 15 local tests approved (per the ChatGPT historical Radar report; **test report not located in the 2026-12-08 audit**). Issue #584 recorded. HTTP 402 report: preflight 200, 48 providers, no proof of reservation/charge/settlement. |
| 2026-11-23 | Work on the Talisman / Node.js integration bridge. |
| 2026-11-24 | FLOP Testnet configured in Talisman. Angel omitted the DID from a faucet request because of a perceived divergence in a local file; guidance was to preserve the original DID and Talisman wallet. See [radar/did-reconciliation.md](radar/did-reconciliation.md). |
| 2026-11-25 – 2026-11-27 | Investigations of access, gateway, miners and contracting conditions. |
| 2026-11-26 | Issue #1559 recorded, with its "DID identity reconciliation" section. First provable appearance of the divergent DID reference in the 2026-11-26 comparison and in the issue. |
| 2026-11-28 | Two local sessions recorded, before the voucher campaign cutoff. Session B, block 359183, locally documented (`Closed`, settled); session A has no block field; block 357914 not verified in the audited files. Filename divergence partially clarified in the second audit. |
| 2026-11-29 | Contribution recorded on issue #1338. |
| 2026-11-30 | Start of the operational stage with Muse. 13 Muzi investigation records drafted (`REGISTROS_MUZI_2026-11-30.json`); not yet inserted into Radar's active storage at the time. Sources in `RADAR_WEB3_V04` modified until 2026-11-30. |
| Early December 2026 | Strategic pause of Radar Web3 monitoring. |

## Version evolution

| Version / stage | What is documented |
|---|---|
| v0.2 — 2026-11-20 | Keyword HTTPS search, Devnet reading, balance query, model catalogue. Folder not found in the audited tree. |
| v0.3 — 2026-11-20 | DID panel, gateway diagnosis, quota query, optional inference. |
| v0.4.1 | Manual recovered from the Desktop folder; content not available to the Executor in this stage. No functionality or precise date attributed here. |
| v0.4.5 — 2026-11-20 | Talisman integration, signature challenge, protected preferences, cost estimate, history, receipt queries. |
| v0.4.6 — 2026-11-20 | Devnet/Testnet separation; Testnet tab initially disabled, no endpoints. |
| v0.4.7 — 2026-11-20 | Blockchain diagnosis, miners, offers, endpoints. |
| v0.4.8 — 2026-11-20 | Public-service diagnosis expansion (403, 502/503, empty catalogue, unannounced capacity). |
| v0.4.9 — 2026-11-20 | Error handling and credential/text hiding in messages; no specific acceptance test identified. |
| v0.4.10 — 2026-11-20/21 | Identity, security and session preparation. Documented base; not the whole later state. |
| After v0.4.10, until 2026-11-30 | Python/Node integration, Testnet gates, manifesto, faucet, Talisman bridge, channels, reconciliation, Bug Radar. Do **not** rename these changes as new numbered versions without a manifest/manual doing so. |

Complementary detail: [radar/radar-bugs.md](radar/radar-bugs.md) (Bug Radar module and the 13 records), [radar/devnet-investigations.md](radar/devnet-investigations.md) (dated Devnet errors), [radar/testnet-session-reconciliation.md](radar/testnet-session-reconciliation.md) (sessions A and B, 2026-11-28), [radar/did-reconciliation.md](radar/did-reconciliation.md) (DID identity reconciliation).

## Materials to recover / gaps

The following were **not verified** in this step. Do not claim a file exists only because it was mentioned in a conversation or in the Radar report:

- Hashes recorded for the `agente_flop.py` change control on 2026-11-22 — not recovered from the original files.
- The 2026-11-22 audit file itself — not located in the snapshot reviewed here.
- The report of the 15 local tests — **not located in the 2026-12-08 documentary audit of the original folder**; only the count and the internal-test character are recorded, as reported in the historical report. Do not present it as found.
- Block 357914 and the first of the two 2026-11-28 settlements — **not verified in the audited files**; only block 359183 is locally documented, and its on-chain reconciliation is still pending. The filename divergence is partially clarified (see [radar/testnet-session-reconciliation.md](radar/testnet-session-reconciliation.md)); on-chain association is still pending.
- The v0.2 folder (`RADAR_WEB3_V02`) and `%LOCALAPPDATA%\RadarWeb3` (`inferencias.jsonl`, `diagnostico-devnet.txt`) — **not found in the audited environment**; absence there does not prove they do not exist on the Windows machine used before.
- The full change history of `agente_flop.py` across v0.3, v0.4.5–v0.4.10 and `BACKUP_*` — snapshots exist, but no complete per-change attribution was made in the audit.
- Individual dated operational lines for each HTTP 404 and HTTP 503 occurrence — not reconstructed from the files read.
- Captures or logs of individual HTTP 404 and HTTP 503 occurrences — not located. Dated Devnet logs, the HTTP 402 report, and the HTTP 429 evidence package were recovered in the second audit; what remains not located are individual dated operational lines and captures for each 404 and 503 occurrence.
- Gateway receipts and operation identifiers beyond `radar-715d6f1f03bd4f2292112b9253f706d1` — not located.
- The model catalogue query records of 2026-11-20 — not located.
- Full on-chain reconciliation of the 2026-11-28 settlements (channel opened, compute requested, response received, channel settled, receipt available) — not performed. The identifiers exist in the local records, but their definitive association remains pending on-chain reconciliation; full channel identifiers for sessions A and B were not preserved as a confirmed association.
- Educational materials and publications from the initial stage — not located, with records and dates.
- The `ponte_talisman.py` detailed function/dependency/architecture review — not performed in this step; only the file's existence and its stated purpose were confirmed in the snapshot.
- The exact mechanism of the 0.000021 FLOP gateway quota cap for the Qwen2.5-0.5B-Instruct test — stated in the Radar report, not corroborated in the redacted snapshot.
- The v0.4.1 manual and `HISTORICO_FLOP.txt`: examined by ChatGPT via screenshots provided by Angelica; the original files were not made available to the Executor in that stage, so their contents are not independently re-verified here.
- The two PDFs cited in `REGISTROS_MUZI_2026-11-30.json` (`relatorio-bugs-30-11-2026-PT(1).pdf`, `relatorio-muzi-flop-testnet-2026-11-30.pdf`) — names in the index, PDFs absent from the accessible tree.
- The manual-observations and review files for the Bug Radar (`radar-bugs-observacoes.jsonl`, `radar-bugs-revisoes.jsonl`) — not located in the audited environment.
- The complete operational diary from the original Windows environment, and independent on-chain confirmation of both 2026-11-28 settlements.
- The project-memory record that introduced the divergent DID reference, a possible screenshot of the interface Angel recalls, and a specific FLOP answer about DID authorisation / attribution. See [radar/did-reconciliation.md](radar/did-reconciliation.md). The DID problem was isolated, but its origin was not proven; it is not classified as technically solved.

## Security

No private keys, seed phrases, credentials, passwords, authentication tokens, PEM files, session keys, `.env` files, session journals, or unsanitised logs are included in this document. The test wallet address, DID, channel identifiers, transaction hashes, blocks and balances appear in full where relevant, because Angel authorised public exposure of the FLOP/Radar test operations to allow independent verification; the wallet is a test wallet, not a personal financial wallet. Source code is not published here; file names are historical references only.
