# Private Payments Direction

The current fixed-note vault is a first privacy primitive, not the final payment model.

## Variable private balances

The target design uses private-value notes with two inputs and two outputs. A zero-knowledge circuit enforces:

```text
sum(input notes) = sum(output notes) + public fee + public withdrawal
```

This allows a wallet to combine notes, split value, pay another shielded recipient, and return private change without publishing internal amounts. Only value crossing the public Stellar boundary must become visible to the underlying asset contract.

## Standard denominations

Before a complete variable-value system, a small denomination ladder can improve usability while avoiding unique withdrawal amounts. For example, 0.1 XLM and 1 XLM notes can compose common values. Too many denominations would fragment each anonymity set, so the set must remain deliberately small.

## Batching and providers

Relayers can bundle multiple independent actions and avoid exposing the original wallet as the transaction source. A mature provider layer would add authenticated submission, policy controls, fee budgets, availability guarantees, and multiple independent operators.

Moonlight is exploring provider-managed Stellar privacy channels with derived UTXOs and bundled submissions. Vayyl treats that work as useful evidence for the wider design space rather than a claim that provider-based privacy is already solved. See the [Moonlight architecture](https://moonlight-10.gitbook.io/moonlight-docs/readme/whitepaper/architecture).

## Confidential assets

Stellar's confidential-token work aims to hide token balances and amounts while keeping account addresses public. As that standard matures, it may complement privacy pools by reducing the amount leakage at public token boundaries. Stellar currently describes confidential tokens as a developer preview, not a production dependency. See [Privacy on Stellar](https://developers.stellar.org/docs/build/apps/privacy#confidential-tokens).
