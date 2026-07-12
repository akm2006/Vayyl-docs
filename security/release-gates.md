# Security and Release Gates

Privacy software moves value under assumptions that are difficult to change after deployment. Vayyl therefore separates a working deployment from a production release.

## Current controls

* Recipient-bound withdrawal proofs
* Single-use nullifiers
* Known-root windows for concurrent deposits
* Browser-side proof generation
* Wallet-bound encrypted note backups
* ASP membership checks
* Relayer contract allowlists, input validation, rate limits, and enrollment caps

## Required before production

1. Rebuild circuits and proving artifacts reproducibly.
2. Replace the single-machine setup with documented ceremony provenance or an accepted alternative.
3. Audit the Circom constraints, verifier encoding, contracts, frontend witness construction, relayer, and recovery path.
4. Prove note conservation across deposits, transfers, withdrawals, fees, and change.
5. Test malformed proofs, root races, duplicate commitments, nullifier expiry, service outages, and relayer abuse.
6. Define operational ownership, monitoring, emergency response, and upgrade governance.
7. Run a capped public environment before any unrestricted deployment.

## User responsibility

Vayyl is self-custodied. Wallet recovery material and encrypted note backups remain the user's responsibility. Vayyl services should never request a recovery phrase, raw shielded key, note secret, or private proof witness.
