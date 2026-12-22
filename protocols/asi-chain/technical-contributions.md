# Technical Contributions — ASI Chain

Chronological index of public ASI Chain contributions by AngelGuga-web. This index is separate from the FLOP Network index and its totals.

## Document control

- Period analysed: 2026-12-13 to 2026-12-22
- Updated: 2026-12-22
- Last verified: 2026-12-22
- Sources: public GitHub API records for AngelGuga-web; linked public issues and comments.

Verified ASI Chain totals on 2026-12-22: 3 issues opened and 2 comments, 5 contributions in total. A closed issue, if any, is recorded by GitHub state and is not presented as proof that every reported case was solved.

## 2026-12-13 — Issue opened — asi-alliance/asi-chain-explorer#99

[Credited operations not found in explorer while indexer lags about 3,900 blocks behind](https://github.com/asi-alliance/asi-chain-explorer/issues/99)

- Issue author: AngelGuga-web
- Summary: Opened an ASI Chain explorer report on credited operations missing while the indexer lagged behind the chain.
- Technical relevance: access and onboarding; interface versus chain state; developer experience
- Current issue state at verification: open
- Verification: GitHub API, 2026-12-22

## 2026-12-13 — Issue opened — asi-alliance/asi-chain-wallet#144

[Transactions history empty after confirmed credits, and deploy refusal shows no tracking ID](https://github.com/asi-alliance/asi-chain-wallet/issues/144)

- Issue author: AngelGuga-web
- Summary: Opened an ASI Chain wallet report on empty transaction history after confirmed credits and a deploy refusal without a tracking identifier.
- Technical relevance: cost predictability; interface versus chain state; wallet usability and transaction tracking
- Current issue state at verification: open
- Verification: GitHub API, 2026-12-22

## 2026-12-16 — Issue opened — asi-alliance/asi-chain-wallet#146

[Send refused as network busy stays Pending and reserves the balance three times, with no expiry shown in the wallet](https://github.com/asi-alliance/asi-chain-wallet/issues/146)

- Issue author: AngelGuga-web
- Summary: Opened an ASI Chain wallet report on a refused send remaining pending, reserving balance repeatedly and showing no expiry.
- Technical relevance: cost predictability; wallet usability and transaction tracking; developer experience
- Current issue state at verification: open
- Verification: GitHub API, 2026-12-22

## 2026-12-16 — Comment on my issue — asi-alliance/asi-chain-wallet#146

[Send refused as network busy stays Pending and reserves the balance three times, with no expiry shown in the wallet](https://github.com/asi-alliance/asi-chain-wallet/issues/146#issuecomment-7769017107)

- Issue author: AngelGuga-web
- Summary: Added evidence that the wallet interface showed a balance-read error and “Transaction pending” for a manual transfer, although the transaction later finalized at block 155250. The divergence between the interface state and the later on-chain confirmation left retry safety unclear and created a duplicate-submission risk.
- Technical relevance: interface versus chain state; wallet usability and transaction tracking; retry safety
- Current issue state at verification: open
- Verification: GitHub API, 2026-12-22

## 2026-12-16 — Comment on my issue — asi-alliance/asi-chain-wallet#146

[Send refused as network busy stays Pending and reserves the balance three times, with no expiry shown in the wallet](https://github.com/asi-alliance/asi-chain-wallet/issues/146#issuecomment-7769077525)

- Issue author: AngelGuga-web
- Summary: Added screenshot evidence that explicit refusal, balance-read errors and a pending state coexisted in the interface while the manual transfer later finalized at block 155250. The wallet did not expose balance reservation, expiry or the final transaction state clearly enough to determine whether retrying was safe.
- Technical relevance: interface versus chain state; wallet usability and transaction tracking; retry safety; developer experience
- Current issue state at verification: open
- Verification: GitHub API, 2026-12-22

## Maintenance rule

Every new public ASI Chain contribution is added here with date, direct link, clear summary and verification state.
