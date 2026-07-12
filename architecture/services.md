# Relayers and Indexing

Services improve usability and metadata resistance, but they do not replace onchain verification.

## Relayers

A relayer submits a proof-bound transaction from its own Stellar account. This prevents the connected wallet from appearing as the withdrawal transaction source and removes the need for a shielded address to hold public XLM for fees.

A production relayer network needs:

* multiple independent operators;
* explicit fee quotes bound into the proof or transaction;
* replay protection and idempotent submission;
* privacy-preserving request transport;
* rate limits and denial-of-service controls;
* batching where it measurably improves metadata resistance;
* a wallet fallback when one operator is unavailable.

Moonlight's provider-channel design is a useful Stellar-specific comparison: providers bundle user-authorized activity and become the public submitter. Vayyl's planned relayer layer borrows the submission-separation idea while retaining proof-enforced pool state. Moonlight itself labels its whitepaper a work in progress; Vayyl does not treat it as a settled standard.

## Indexer

The indexer reads public contract events and serves ordered commitments, roots, nullifiers, encrypted outputs, and transaction status. Wallets should be able to verify returned state against ledger data or switch providers.

## Keepers and oracles

Conditional applications add two services:

* **oracles** authenticate public market inputs;
* **keepers** detect when a public condition may permit execution.

Neither should be able to redirect private value. The proof and contract must bind all settlement outputs.

