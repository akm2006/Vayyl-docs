# Protocol Vision

Vayyl's end state is a privacy layer that feels native to Stellar applications.

## A private account, not a privacy detour

Users should not need to reason about individual notes during ordinary use. They should see balances, recipients, positions, and transactions while the wallet handles commitments, witnesses, proofs, output discovery, and relayer selection.

## Private value that stays useful

Privacy is weakest when users must immediately unshield to do anything. Vayyl therefore prioritizes a shared private balance and application adapters over a long list of disconnected privacy contracts.

The intended loop is:

```text
shield once
  -> pay, receive, trade, settle, or earn privately
  -> disclose selectively when required
  -> unshield only when public settlement is needed
```

## Stellar-native settlement

Vayyl does not introduce a separate consensus network or custodial bridge. Soroban contracts enforce the private state transition and Stellar assets remain the settlement assets. Relayers, indexers, keepers, and policy providers are replaceable services around that contract core.

## Configurable policy

Different wallets, issuers, and applications have different obligations. Vayyl aims to support policy proofs and scoped viewing without turning one provider into a global identity gate or exposing every user to public surveillance.

## An integration layer

The long-term product is both an end-user wallet experience and infrastructure for other Stellar products. Wallets integrate private balances and transfers; protocols integrate proof-bound inputs and outputs; institutions integrate policy providers and scoped disclosure.

Success means privacy becomes an ordinary capability of Stellar applications, not a separate destination users visit only to deposit and withdraw.

