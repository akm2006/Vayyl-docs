# Roadmap

The roadmap is ordered by dependency. Higher layers become credible only after the private-balance core is complete.

## Foundation · available

* Soroban Groth16 verification through native BN254 operations
* Poseidon2 commitments and single-use nullifiers
* XLM pool with real asset settlement
* browser proof generation in a Web Worker
* encrypted note backup and restore
* relayed proof submission
* association-set enrollment and membership proofs

## Private balance · next

* variable-value two-input/two-output transaction circuit
* private recipient and change notes
* encrypted output discovery
* deterministic shielded wallet recovery
* note selection, fees, and concurrent-spend handling
* pool contract upgrade for atomic private transfers

**Outcome:** users can shield once, send arbitrary values privately, receive privately, and partially settle without spending a note whole.

## Network quality

* multiple relayers and indexer providers
* fee quotes and submission failover
* privacy-aware batching and timing analysis
* scoped viewing capabilities
* configurable association-set providers
* initial approved issued asset beyond XLM

**Outcome:** the private balance becomes resilient enough for independent wallet and application integrations.

## Private applications

* proof-bound position open, health, close, and liquidation
* hidden-order commitment and trigger settlement
* application payout and agent-settlement adapters
* atomic return of application value into private notes
* oracle and keeper hardening

**Outcome:** users can do useful financial work without repeatedly crossing the public boundary.

## Production release

* protocol and wallet specifications
* reproducible builds and setup provenance
* independent audits for each circuit and adapter
* staged Mainnet pools with value limits
* monitoring, governance, incident response, and bug bounty
* integration SDK and reference wallet components

Roadmap order may change after circuit review, privacy measurement, and partner requirements. A repository module alone does not advance a capability to “available.”
