# Architecture

```text
Freighter wallet
      |
      | connect + local signature
      v
Browser application
  |-- derives wallet-bound shielded keys
  |-- creates commitments and nullifiers
  |-- generates Groth16 proofs in a Web Worker
  |-- encrypts note backups locally
      |
      +-------------------+
      |                   |
      v                   v
Indexer API          Relayer API
  |-- commitments      |-- public enrollment
  |-- nullifiers       |-- ASP leaf ordering
  |-- activity         |-- withdrawal submission
      |                   |
      +---------+---------+
                v
          Soroban contracts
          |-- XLM vault pool
          |-- Groth16 verifier
          |-- ASP membership
          |-- ASP non-membership
                |
                v
       Stellar Asset Contract
```

## Browser

Proof generation remains off the main thread. Note secrets, viewing keys, and backup encryption keys are not sent to Vayyl services.

## Relayer

The relayer submits proof-bound withdrawals and pays the transaction fee. It also supports bounded public enrollment for the current vault, persisting the ordered public ASP leaves needed to reconstruct membership paths.

## Indexer

The indexer turns public pool events into ordered commitment and nullifier feeds. It never receives note secrets or private witnesses.

## Contracts

The pool verifies known Merkle roots, rejects spent nullifiers, calls the Groth16 verifier, and moves XLM only after proof verification succeeds. The ASP contracts maintain approved and blocked sets used by the proof policy.
