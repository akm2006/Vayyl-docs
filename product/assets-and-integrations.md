# Assets and Integrations

Vayyl is intended to support approved Stellar assets through a common private-balance interface.

## Asset pools

A pool factory can deploy or register a shielded pool per supported asset. Each pool needs explicit asset identity, verifier configuration, tree parameters, upgrade authority, and policy settings. A multi-asset wallet can then present balances together while proofs preserve asset conservation.

Asset support is not only a deployment task. Issuer controls, authorization behavior, clawback semantics, decimals, liquidity, and public redemption paths must be reviewed for every asset.

## Confidential tokens

Stellar describes confidential tokens as a complementary model: balances and amounts can be hidden while sender and receiver addresses remain public. Vayyl can integrate a mature standard at the public asset boundary or use it for applications where amount confidentiality is enough. It does not replace shielded addresses when counterparty unlinkability is required.

The standard is still described by Stellar as implementation work in progress, so it is a research dependency rather than a production promise. See [Privacy on Stellar](https://developers.stellar.org/docs/build/apps/privacy#confidential-tokens).

## Application adapters

An adapter connects a Soroban application to the Vayyl pool. The minimum safe interface is:

* consume proof-authorized private inputs;
* bind every public call parameter into the proof;
* enforce application-specific state rules;
* return value as valid Vayyl output commitments or an explicitly public payout;
* make the value and state transition atomic.

This is the integration point for positions, orders, private payroll, treasury workflows, and agent-authorized settlements.

