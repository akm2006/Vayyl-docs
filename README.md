# Vayyl

Vayyl is confidential settlement infrastructure for Stellar. Its first product is a self-custodied XLM vault that turns a deposit into a private note and uses a zero-knowledge proof to authorize settlement.

The application combines four working pieces:

* client-side Groth16 proof generation;
* Poseidon2 commitments and single-use nullifiers;
* proof verification in Soroban using Stellar's native BN254 host functions;
* relayed withdrawals bound to the recipient selected by the note owner.

The current vault uses one 1 XLM note denomination. A user can create a note, export an encrypted wallet-bound backup, remove the local copy, restore it later, and settle it to a funded Stellar account.

## What Vayyl proves today

The deployed flow proves that a valid, unspent commitment exists and that its owner authorized the selected recipient. The proof does not reveal which eligible commitment is being spent.

The surrounding Stellar transaction is still public. Deposit source, pool interaction, denomination, withdrawal recipient, relayer, and timing can be observed on the ledger. Vayyl documents that boundary directly because useful privacy starts with precise claims.

## Direction

The vault is the first layer of a wider private settlement system. The long-term design adds private split-and-merge transfers, variable private balances, proof-bound positions, conditional settlement, and provider-assisted batching while preserving user custody.

Continue with [Use the Vault](use-the-vault.md) or read the [Privacy Model](concepts/privacy-model.md).
