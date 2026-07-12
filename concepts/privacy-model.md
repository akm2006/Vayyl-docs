# Privacy Model

Vayyl uses a UTXO-style note model inside a Soroban pool. A note contains a private amount, shielded key material, and randomness. The ledger stores only its commitment.

## Core objects

**Commitment**  
A Poseidon2 hash representing a note without publishing its opening.

**Merkle root**  
A compact commitment to the ordered set of notes accepted by the pool.

**Nullifier**  
A deterministic value revealed when a note is spent. The contract rejects a repeated nullifier, preventing double-spending without publishing the note itself.

**Association set**  
A Merkle tree of approved shielded identities. A deposit proof establishes membership without publishing the private witness path.

**Groth16 proof**  
A compact proof generated in the browser and verified by a Soroban contract using Stellar's native BN254 operations.

## Current privacy boundary

| Hidden from the public proof | Public on Stellar |
| --- | --- |
| Note secret and randomness | Deposit source account |
| Merkle witness path | Pool contract interaction |
| Which eligible commitment is spent | Fixed 1 XLM denomination |
| Wallet-derived shielded key | Withdrawal recipient and timing |

The relayer separates the withdrawal submitter from the user's connected wallet, but it does not hide the public recipient or settlement amount.

## Why the anonymity set matters

Zero-knowledge prevents the proof from naming its input commitment. Practical unlinkability also depends on multiple independent notes, non-unique denominations, and enough time between deposits and withdrawals. Cryptography cannot compensate for a pool with one user or a uniquely identifiable amount.

This model follows established privacy-pool ideas and Stellar's published privacy direction:

* [Privacy on Stellar](https://developers.stellar.org/docs/build/apps/privacy)
* [Stellar Private Payments reference implementation](https://github.com/NethermindEth/stellar-private-payments)
* [Privacy Pools paper](https://privacypools.com/whitepaper.pdf)
