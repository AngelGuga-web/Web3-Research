# Research & Testing Methodology

This methodology deepens the summary published in the [profile repository](https://github.com/AngelGuga-web/AngelGuga-web). It applies to any Web3 product or protocol, not only to the protocols documented in this repository.

## Principles

1. **Test under real-world usage conditions.** Use the product as an ordinary user would, with a real wallet, real funds at testnet scale where applicable, and the product's own interfaces. Do not test only the happy path.
2. **Compare expected and observed behaviour.** State what the product, its documentation or its interface said should happen, then record what actually happened.
3. **Measure, do not assert.** Record numbers at the time of the test: fees, balances, blocks, transaction hashes, latencies, counts. A claim without a measurement is an impression, not evidence.
4. **Verify on-chain, not only on-screen.** Where a blockchain is involved, the chain is the source of truth. An interface that says "delivered" or "finalized" while the chain shows no transfer is a finding, not a confirmation.
5. **Separate facts, hypotheses and interpretations.**
   - **Fact:** directly observed or verified on-chain at a stated block and time.
   - **Hypothesis:** a possible explanation, labelled as such, with what would confirm or refute it.
   - **Interpretation:** a judgement about what a fact means for a user. It is not evidence by itself.
6. **Document success as well as failure.** A feature that works correctly is a result. A record that only lists failures misrepresents the product.
7. **Do not invent to fill gaps.** If a value, a date or a cause was not recorded, say so.
8. **Transparency & Independent Verifiability.** Do not only present a result. Whenever possible, publish the relevant evidence — wallet, channel, transaction, block, event, measurement, receipt — so that a third party can verify the result independently. Public identifiers are published in full where they are relevant to verification. This applies to the test operations documented in this repository; private keys, PEM files, seed phrases, passwords, tokens, credentials and session private keys are never published.
9. **Critical Investigation & Evidence Reconciliation.** Question the results presented, including your own. Identify inconsistencies, confront different sources against each other, and seek documentary proof. A single source, a single interface, or a single log line is not a reconciliation. Where two sources disagree, record both, state which one is better evidenced, and do not silently pick the one that fits.
10. **Qualitative observations are valid usability evidence.** A user's hesitation, confusion, or inability to tell what happened is evidence about usability, even when it has no numeric metric. Record it as an observation, with its context, and do not discard it for lack of a number.
11. **Distinguish what can be verified publicly from what was examined privately.** A document that is publicly verifiable (an on-chain event, a public GitHub comment) and a private record examined during an audit (a local diary, a screenshot shown to an auditor) have different proof levels. State which kind each piece of evidence is.
12. **Distinguish on-chain checks from off-chain checks.** An on-chain state check (balance, channel state, settlement event) and an off-chain check (a response received, an interface shown, a service reply) verify different things. Do not present one as proof of the other.
13. **Keep the four levels apart: planned, implemented in code, tested locally, network-validated.** A planned flow, a function found in code, a local test, and an operation confirmed on the network are four different levels. Code that handles an error does not prove the error occurred on a specific date; a local test does not prove a network operation.
14. **Keep the tester's participation distinct from agents' operations.** Angel's direct participation — operating wallets and interfaces, making decisions, signing, publishing — is recorded separately from operations executed by AI agents under her direction (on-chain checks, parameter preparation, scripts, drafting). One is not presented as the other.
15. **Do not presume a cause was determined.** An investigated failure may have an unknown cause. Record the observation, the hypotheses considered, and what would confirm or refute each one. Do not present a hypothesis as a proven cause.
16. **Keep observations, hypotheses, proven results and improvement proposals apart.** An observation is what happened. A hypothesis is a possible explanation. A proven result is what the evidence establishes. A proposal is what should change. They are not interchangeable.

## Test lifecycle

### 1. Define the objective

State, before testing:

- What is being tested, and why.
- What would count as success.
- What would count as failure.
- What the test will cost, and the maximum acceptable cost.

### 2. Record the context and environment

- Product, version and environment (testnet or mainnet — never confuse the two).
- Wallet, interface and account used, at the level of detail needed to reproduce the test.
- Date, time zone and, where relevant, block height at the start of the test.
- Any prior state that affects the test, such as an existing balance, an open channel or a cooldown.

### 3. Follow the real user journey

- Use the product's own flows in the order a user would meet them: onboarding, funding, configuration, the core action, confirmation, and any recovery path.
- Note every step where the user must leave the product, use another tool, or ask for help.
- Record signing steps exactly: what was presented for signature, what fee was shown, and what fee was actually charged.

### 4. Record expected behaviour

Before or during the test, record what was expected, and where that expectation came from: documentation, interface text, an official announcement, or a previous successful run.

### 5. Record observed behaviour

- What happened, step by step, with timestamps and block numbers where applicable.
- Measurements: fees estimated and fees paid, balances before and after, latencies, token counts, error messages verbatim.
- Screenshots or interface text, kept as supporting material.

### 6. Reproduce failures

- Repeat the failing step under the same conditions, if it is safe and affordable to do so.
- Vary one factor at a time where possible: a different miner, a different amount, a different time.
- Record how many times the failure reproduced and how many times it did not. A single occurrence is a report; a pattern is a stronger claim.

### 7. Collect evidence

- On-chain: block, transaction hash, event, channel or account state.
- Operational: measurements, logs of the tester's own actions, fee estimates and receipts.
- Interface: screenshots, error text, and the exact wording shown to the user.
- Each piece of evidence must state what it supports and where it came from.

### 8. Validate results on-chain, when applicable

- Re-check balances, nonces and channel state directly against the chain after the test.
- Re-check after a delay where a result may be deferred, such as a settlement or a voucher mint.
- If a result changes on re-check, record both readings with their blocks.

### 9. Evaluate costs

- Total cost of the test: fees, escrow, burned amounts, and any funds that became temporarily inaccessible.
- Cost of failure: what a failed attempt charged, and what it cost to recover.
- Cost of recovery: the fee to reclaim locked funds, compared with the amount locked.
- Whether the cost was visible to the user before committing.

### 10. Evaluate usability

- Ease of use: how many steps, how clear each step was, and where the user hesitated.
- Clarity of interfaces: whether labels, fees and states matched what the user understood.
- Transparency of costs: whether the fee shown before signing matched the fee charged.
- Accessibility: whether the flow was usable without specialist knowledge.
- Error communication: whether errors explained what happened and what to do next.
- Feedback: whether the interface confirmed success, and whether that confirmation was accurate.

### 11. Investigate possible causes

- Distinguish an observed failure from its cause. A cause is a hypothesis until it is tested.
- Consider, in order: user error, interface error, configuration, network congestion, fee mechanics, and protocol behaviour.
- Record what was tested to rule each possibility in or out.

### 12. Suggest improvements

- Each suggestion should follow from an observed problem, and state what would change for the user.
- Separate a fix for a specific bug from a design change.
- Do not claim a suggestion was accepted or implemented without proof.

### 13. State limitations

Every investigation has limits. State them:

- What was not tested, and why.
- Sample size: one attempt, a few attempts, or a sustained series.
- Time window and network conditions at the time.
- Anything that depends on a third party, such as a miner, a faucet or a relayer, and was outside the tester's control.

## Roles

- **The user-tester** operates the product, makes the decisions, signs transactions and publishes contributions. In this repository, that is Angel.
- **AI agents** may prepare parameters, run read-only on-chain checks, draft documentation and organize evidence. They do not sign, publish or spend without the tester's approval, and their contribution is not presented as the tester's own hands-on experience.

## What this methodology does not do

- It does not certify a protocol as safe, audited or production-ready.
- It does not attribute software engineering, programming or smart-contract audit competence to the tester.
- It does not treat a single successful run as proof that a product always works, or a single failure as proof that it never does.
- It does not present these principles as professional certifications. Transparency & Independent Verifiability and Critical Investigation & Evidence Reconciliation are demonstrated characteristics of this working methodology, shown by the investigations in this repository — not credentials, titles or qualifications.

## Professional positioning

The competencies this methodology is used to demonstrate are: Product Research, Functional Testing, User Experience & Usability, Protocol Analysis, Bug Investigation & Reporting, Evidence-based Technical Documentation, Transparency & Independent Verifiability, Product Conception and Development Direction, and Critical Investigation & Evidence Reconciliation. They are demonstrated by concrete investigations, not asserted by comparison with other participants. No comparison of quality, relevance, competence or performance between the tester and other participants is made in this repository.
