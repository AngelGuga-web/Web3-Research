# Devnet Investigations — Radar Web3

Companion document to [radar-web3-development.md](../radar-web3-development.md). This document records the dated Devnet error investigations of 2026-11-21. It does not present an estimate below a cap, or a receipt-query entry, as proof of a charge or a settlement.

## Proof level

Labels used here: **projected**, **implemented in code**, **tested locally**, **observed on FLOP**. A dated error occurrence needs its own dated evidence. Error handling present in code is not, by itself, proof that the error occurred on a specific date.

## HTTP 429 — gateway channel pool is full

**Observed on FLOP (Devnet, dated evidence).** Date: **2026-11-21, 11:21:04 UTC**. Message: `gateway channel pool is full`. `Retry-After: 1` second. Recorded duration: **1.036 s**. Authorised cap: **0.000021 FLOP**. No model output, no confirmed settled spend.

Materials actually produced for this case exist: an evidence ZIP containing evidence, an English/Portuguese post and a technical report, and English and Portuguese images. The SDK version and the prompt are not in the report. The investigation suggested greater transparency about capacity, queues, and the distinction between service saturation and account limits. The report itself notes that reproduction depends on load.

## HTTP 402 — Payment Required

**Observed on FLOP (Devnet, dated log).** Request date: **2026-11-21**. Preflight: **HTTP 200**, compatible, with **48 providers**. Estimate: approximately **0.000019 FLOP**, below the cap of **0.000021 FLOP**. The request was refused after approximately **5.3 s**.

The technical report `relatorio-402-radar-18b5acfe.md` documents the request, but the historical error body was not retained, nor were the absolute times of the child credential. Open questions remain: the identity/policy resolved in the chat, validity on the server, which component issued the 402, a possible reservation and its destination. **There is no conclusive evidence of a charge, reservation or settlement for this attempt.** An estimate below the cap does not prove a charge or a settlement. A field called `receipt` in a receipt-*query* entry does not prove a settlement receipt exists.

This case is relevant because it shows a divergence between apparently valid preparation and effective execution.

## HTTP 524 — timeout

**Observed on FLOP (Devnet, dated logs).** In `RADAR_DEVNET_TESTE_20261121.jsonl` (six lines, two attempts and receipt queries), a call to `qwen/qwen2.5-0.5b-instruct` ended in **HTTP 524**, state indeterminate, with no model text or confirmed cost in the record; a later receipt query recorded state `released`. In the validation diary `inferencias-validacao-devnet.jsonl`, another attempt ended in **524**, with receipt states `reserved` and then `released`. Do not attribute financial consumption or a successful response without corresponding evidence. Absence of information must not be interpreted automatically as zero consumption or as a successful operation.

## HTTP 401

**Observed on FLOP (Devnet, dated log).** In `RADAR_DEVNET_TESTE_20261121.jsonl`, a call to `qwen/qwen3-14b` ended in **HTTP 401**, with no positive result; the receipt query recorded `nao_localizado` (not located).

## HTTP 404 — receipt query, not an inference error

A **HTTP 404** was located in the validation diary, associated with an **owner receipt query**. It is a query 404. **Do not present it as a 404 error from an inference.** No individual dated operational line (date, request, response) was reconstructed for each 404 occurrence from the files read.

The validation diary also contains a **credential-related field**. That field must remain private until careful review, regardless of its value. It is not reproduced here.

## HTTP 503

HTTP 503 appears in the 2026-11-30 investigation records (ficha 01, faucet; ficha 11, gateway/broker unavailability). See [radar-bugs.md](radar-bugs.md). Without the individual responses, **do not unify those occurrences as a single cause**.

## What remains pending

- The historical error body and absolute child-credential times for the HTTP 402 case.
- Individual dated operational lines for each HTTP 404 and HTTP 503 occurrence.
- The complete operational diary from the original Windows environment (`inferencias.jsonl`, `diagnostico-devnet.txt`), which was not present in the audited environment; absence there does not prove it does not exist on the earlier Windows machine.
