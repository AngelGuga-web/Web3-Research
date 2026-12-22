# Web3 Research

Independent Web3 and DeFi research, product testing, usability analysis and evidence-based technical documentation.

Profile: [AngelGuga-web](https://github.com/AngelGuga-web)

## Purpose

This repository is the working record for investigations, functional tests, usability analyses and technical contributions in Web3.

It is updated as new investigations are documented. Contributions are grouped by protocol, so new protocols can be added without reorganizing the structure.


## Methodology

- [Research & Testing Methodology](methodology/research-and-testing.md)

The methodology is protocol-independent. It defines how a test is scoped, run, measured and documented, and how facts, hypotheses and interpretations are kept apart.

## Protocols documented

### FLOP Network — Decentralized AI Infrastructure

November 2026 – present.

- [Protocol index](protocols/flop-network/README.md)
- [Case study](protocols/flop-network/case-study.md)
- [Radar Web3 development](protocols/flop-network/radar-web3-development.md)
- [Radar de Bugs](protocols/flop-network/radar/radar-bugs.md)
- [Devnet investigations](protocols/flop-network/radar/devnet-investigations.md)
- [Testnet session reconciliation](protocols/flop-network/radar/testnet-session-reconciliation.md)
- [DID reconciliation](protocols/flop-network/radar/did-reconciliation.md)
- [Technical contributions](protocols/flop-network/technical-contributions.md)
- [Operational history](protocols/flop-network/operational-history.md)
- [Usability review](protocols/flop-network/usability-review.md)
- [Bug reports](protocols/flop-network/bug-reports/)
- [Evidence index](protocols/flop-network/evidence/README.md)

## Evidence criteria

Evidence is used with its limitations identified. Publicly verifiable evidence is preferred; private documentary evidence examined during an audit and qualitative observations are also considered, provided their limitations are stated:

- On-chain state, blocks, transactions and events, verified against the chain, not only against a user interface.
- Measurements taken at the time of the test, with the date, block and value recorded.
- Screenshots and interface text only as supporting material, never as the sole proof of an on-chain outcome.
- A discrepancy between an interface and on-chain state is recorded as a finding, not resolved in favour of the interface.
- Private documentary evidence examined during an audit, and qualitative observations, are also recognised as evidence, with their respective limitations: private records examined during audit are not publicly verifiable, and qualitative observations are valid usability evidence even without numeric metrics.

Where a fact could not be verified, the record says so. Gaps are not filled by inference.

## Templates

Reusable documentation templates, not tied to any single protocol:

- [Bug report](templates/bug-report.md)
- [Usability review](templates/usability-review.md)
- [Protocol case study](templates/protocol-case-study.md)

## Structure

```text
Web3-Research/
├── README.md
├── methodology/
│   └── research-and-testing.md
├── protocols/
│   └── flop-network/
│       ├── README.md
│       ├── case-study.md
│       ├── radar-web3-development.md
│       ├── radar/
│       │   ├── radar-bugs.md
│       │   ├── devnet-investigations.md
│       │   ├── testnet-session-reconciliation.md
│       │   └── did-reconciliation.md
│       ├── technical-contributions.md
│       ├── operational-history.md
│       ├── usability-review.md
│       ├── bug-reports/
│       └── evidence/
└── templates/
    ├── bug-report.md
    ├── usability-review.md
    └── protocol-case-study.md
```

## Update — 2026-12-22

ASI Chain research is now indexed separately from FLOP Network in the [ASI Chain Technical Contributions index](protocols/asi-chain/technical-contributions.md). The FLOP portfolio was updated through 2026-12-22, including commercial readiness, delivery and settlement evidence, and opening-fee evidence. Historical periods in linked documents remain unchanged.

## Document control

- Period analysed: historical content above through its original cutoff; update verified through 2026-12-22
- Updated: 2026-12-22
- Last verified: 2026-12-22
- Sources: public GitHub API records for AngelGuga-web; linked public issues and comments; this document's historical sections, preserved with their original periods.
