# Wallet, Recovery and Discovery

The wallet turns a note protocol into an account-like product.

## Key hierarchy

The planned hierarchy separates:

* a master recovery secret;
* spending authority;
* incoming note discovery;
* optional scoped viewing access;
* diversified receiving addresses.

One backup should be able to recover the wallet's shielded state without requiring the original browser database. Spending and viewing capabilities should be exportable separately.

## State discovery

The wallet scans commitments and encrypted outputs from the indexer, attempts decryption locally, and checks nullifiers to determine which notes remain spendable. A local database caches this derived state for performance; it is not the source of ownership.

## Note selection

For a payment, the wallet chooses enough notes to cover the amount and fee, then creates recipient and change outputs. Selection should minimize unnecessary merging while avoiding obviously unique public-boundary patterns.

## Recovery

The current Vault exports individual encrypted note backups bound to the connected wallet. The production direction replaces per-note manual recovery with deterministic key recovery plus chain rescan, while retaining optional portable transaction exports for resilience.

## User safety

The wallet should make irreversible boundaries explicit:

* whether a destination is shielded or public;
* which facts become visible during unshielding;
* whether a receiving Stellar account must already exist;
* whether a note backup or recovery key has been verified;
* whether the selected relayer and policy provider are available.

