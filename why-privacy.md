# Why Financial Privacy

Stellar transactions are public by design. That makes settlement independently verifiable, but it also makes balances, counterparties, amounts, and timing available for permanent analysis.

For a consumer, this can expose income and spending. For a company, it can expose payroll, suppliers, treasury policy, and deal flow. For a trader, it can expose positions and execution strategy. Privacy here is not secrecy from the rules of the system; it is protection from unnecessary public disclosure.

## Privacy with verifiability

Vayyl separates two questions:

1. **Is this action valid?** The network should be able to verify conservation of value, authorization, and non-duplication.
2. **Which private facts produced it?** The network does not need every note, balance, or strategy detail to answer the first question.

Zero-knowledge proofs bridge the two. A proof can establish that inputs exist, belong to the spender, have not been spent, and balance against outputs—without exposing the private witness.

## The practical goal

The goal is not to make public settlement disappear. Shielding and unshielding still cross a public boundary. The goal is to let value remain useful inside a private state for long enough that users do not need to reveal a public trail for every intermediate action.

That is why Vayyl extends beyond one deposit and one withdrawal. Private transfers, change notes, positions, orders, and application payouts all increase the utility of staying inside the private balance.

