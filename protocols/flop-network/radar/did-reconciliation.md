# DID Reconciliation — Radar Web3 Decentralized Identity

Companion document to [radar-web3-development.md](../radar-web3-development.md). This document records the investigation of a divergent decentralized-identity reference found during Radar Web3 development. It is **not** a confirmed FLOP bug, **not** evidence that a second identity was created, and **not** presented as definitively solved.

## Proof level

Labels used here: **projected**, **implemented in code**, **tested locally**, **observed on FLOP**. This investigation was a read-only documentary investigation: no Radar code was executed, no blockchain queries were made, no identity was altered, and no PEM file or private key was accessed. The cryptographic signature on the TechnoCore receipt was **not** revalidated in this step.

## Classification

- Decentralized identity investigation.
- Documentary integrity.
- Operational security.
- Evidence reconciliation.
- Authentication consistency.

## The two identifiers

Both identifiers are published here in full because they are already public in GitHub issue #1559, and because Angel authorised public exposure of the FLOP/Radar test operations to allow independent verification.

| Reference | Identifier |
|---|---|
| **Original, operational DID** | `did:key:z6MktNat7CTCQtzCKG75HmqZ1iqqqyP88SGkjUFsEiyxe1Lj` |
| **Divergent textual reference** | `did:key:z6MkttNat7CTCQtcKG75HmQZliqqyP88SGKJfEysEyxe1LJ` |

The divergent sequence has **55 characters**, against **56** in the original, and contains a lowercase `l`, a character excluded from the Base58 alphabet accepted by Radar's validation in `identidade_flop.py`. It therefore **does not even pass Radar's format validation**. The differences are not a simple change of case in presentation: the encoding is sensitive to each character.

## What the original DID matches

The original DID coincides with:

- The `from` field of the TechnoCore receipt, `comprovante-technocore-23577214.json`.
- `technocore-anuncio.json`.
- The DID configured in an entry of the Devnet validation diary.
- The DID declared in GitHub issue #1559.
- The configuration shown in the original HTTP 429 evidence.

## Where the divergent reference appears

The divergent reference appears:

- In GitHub issue #1559, as a reference to a "separate project record".
- In recovered messages of 2026-11-26, as text from the project memory.

It was **not found** in the local text and code files examined by the Work Executor.

## What was not found

No evidence was found that the divergent sequence was:

- Used as an operational identity.
- Generated as a second cryptographic identity.
- Imported.
- Used to sign operations.
- Associated with a wallet.

A transcription or record error remains a **plausible** explanation, but it is **not proven**. The exact origin of the divergent reference in the project memory remains unknown.

## Chronology

### 2026-11-21 — Preserve the original DID

Angel had already required that the original DID be copied exactly, including the `did:key:` prefix, and that no new identity be created or published without her review. A recovered conversation describes an internal message error that used `key:` instead of `did:key:`. That prefix error is documented, but **there is no proof that it produced the second sequence**.

On the same day, the HTTP 429 occurrence was recorded. The PT image and the original ZIP package were inspected directly: both show the **original DID** under "current agent configuration". The image expressly separates that configuration from the historical record of the request.

**Correction:** an indirect recovery of the history had described that image as showing the divergent text. Direct inspection of the local image contradicts that description. The image is **not** used here as proof of the second identifier.

### 2026-11-24 — DID omitted from a faucet request

A recovered conversation reports that Angel **omitted the DID** from a faucet request because of a divergence perceived in a local file. The guidance recorded was to preserve the original DID and the Talisman wallet, without creating another identity. The specific local file containing the divergence **was not identified** in the audited tree.

### 2026-11-26 — Comparison, publication interrupted, issue #1559 opened

Before the issue, recovered messages compare the signed TechnoCore receipt with the different reference in the project memory. Publication was interrupted while the identifiers were checked. Angel reiterated that she wanted to preserve the imported DID, the Talisman wallet and the existing wallet.

On **2026-11-26, 13:36 UTC**, issue [#1559](https://github.com/flop-labs/network/issues/1559) was opened. It records both texts, declares the **original** as the operational DID loaded by Radar and as the DID of the TechnoCore receipt, and asks for clarification about a possible DID requirement for gateway authorisation or agent attribution.

**First provable appearance of the divergent sequence:** in the sources recovered, it is explicitly in the comparison of **2026-11-26** and then in the issue. Earlier concern on 2026-11-21 and 2026-11-24 is recorded, but **no original creation record or earlier screenshot exhibiting it was located**.

## Relation to Devnet, credentials and inferences

The available Devnet diary contains the **original DID** as `did_configurado` in the entry that has that field; it does not contain the divergent sequence.

Issue #1559 mainly concerns Testnet gateway access for Qwen3-14B: it reports HTTP **402 `payment_required`**, no settlement in that attempt, and requests a funded credential or a direct-session alternative. It **asks** whether any DID reference affects authorisation or attribution; it **does not state that the divergence caused the 402**. No causal relation between the divergence and HTTP 402 is established here.

The issue remains open and classified for triage in the record consulted. Its only comment suggests an alternative route via `ComputeChannel`, **without answering the question about the DIDs**. No evidence was found, in the sources examined, of a credential issued for the divergent text, authorisation transferred, an inference request signed by another identity, or a fix confirmed by the FLOP team.

## Angel's decisions

The decisions recovered are consistent: **keep the original identity**, do not generate or import another DID, do not replace records or the Talisman wallet to try to resolve the divergence, and check before publishing or associating a contribution with the identity. Those decisions guided the interruption of publication during the check and the use of the original DID in the issue.

Angel's decision to preserve the original identity, the Talisman wallet and the existing records — refusing indiscriminate replacement of identities to bypass operational difficulties — is part of the operational governance of the project, not a workaround.

## Angel's recollection

Angel recalls that the divergent identifier appeared unexpectedly, without her having requested, created or imported a second identity. At the time, she had the impression that the project itself could have attributed another identifier to her.

This is recorded expressly as a **recollection of the user's experience, not as conclusive evidence** that FLOP generated another identity. The origin of the divergent reference remains unknown.

## Faithful formulation

> In November 2026, the Radar Web3 identity audit found a divergent textual reference in the project memory. The operational DID recorded in Radar, in the available Devnet evidence and in the TechnoCore receipt was the same. The divergent reference did not pass Radar's format validation; no proof was found of the generation or use of a second identity. Angel determined that the original identity and wallet be preserved. The origin of the divergent text and its possible effect on the gateway remained unconfirmed.

## What remains pending

- The project-memory record that introduced the different text.
- A possible screenshot of the interface that Angel recalls.
- A specific answer from FLOP about authorisation / attribution.
- Independent on-chain or cryptographic revalidation, if it is ever required.

The documentary problem was **isolated**, but its origin was not proven; it is therefore **not classified as technically solved**.

## Public reference

- [Issue #1559 — access: Testnet gateway allowance, Radar Web3 / Qwen3-14B](https://github.com/flop-labs/network/issues/1559) — contains a specific section, "DID identity reconciliation". This investigation is part of that existing public contribution; it is **not** counted as a new issue.
