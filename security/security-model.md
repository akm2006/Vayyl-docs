# Security Model

Vayyl protects assets only if the circuit statement, contract implementation, wallet, and operational services agree on the same rules.

## Security invariants

* private inputs cannot be spent without their spending keys;
* a nullifier can succeed only once;
* private and public value is conserved across every action;
* asset identity and application domain cannot be substituted;
* public recipients, fees, and payouts are bound into the proof;
* malformed points, field elements, and encodings are rejected;
* a relayer or indexer cannot authorize an invalid state transition;
* upgrades and verifier-key changes require explicit governance.

## Production gates

Before a production-value release, each circuit family and adapter requires:

1. a frozen specification and public-input map;
2. reproducible circuit and contract builds;
3. trusted-setup provenance or a proof system with acceptable setup assumptions;
4. cross-language hash and serialization vectors;
5. independent circuit and Soroban contract audits;
6. fuzzing and adversarial economic tests;
7. upgrade, pause, incident-response, and monitoring procedures;
8. staged limits with an explicit rollback path.

## Operational security

Relayer keys must be isolated, enrollment authority minimized, database credentials rotated, APIs rate-limited, and contract TTL monitored. Multiple relayers and independent indexers reduce liveness dependence but do not fix an incorrect circuit.

## Current status

The available Vault demonstrates real proof verification and asset movement. It is unaudited and its fixed-note circuit is not the production private-balance circuit described in these docs.

