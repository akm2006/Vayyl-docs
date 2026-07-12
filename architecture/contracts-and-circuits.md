# Contracts and Circuits

## Protocol core

| Component | Responsibility | State |
| --- | --- | --- |
| `vayyl-pool` | Commitments, roots, nullifiers and asset settlement | Vault deployments available; variable-note upgrade planned |
| Groth16 verifier | Verify circuit-specific proofs through Soroban BN254 host functions | Deployed for Vault circuits |
| ASP membership | Maintain accepted association-set roots | Integrated with Vault |
| ASP non-membership | Maintain exclusion-set roots | Deployed foundation; broader policy flow planned |
| `vayyl-pool-factory` | Create consistently configured asset pools | Repository implementation; not deployed |

## Application layer

| Component | Planned integration |
| --- | --- |
| `position-manager` | Consume private collateral proofs, store position commitments, return settlement notes |
| `liquidation-engine` | Verify proof-bound liquidation conditions and atomic payouts |
| `hidden-order-registry` | Store order commitments and consume execution nullifiers |
| `agentic-settlement-hub` | Authorize application or agent payouts into Vayyl commitments |
| keeper and oracle adapter | Supply liveness and authenticated public inputs without custody |

## Circuit families

| Circuit | Statement |
| --- | --- |
| Deposit | Public asset movement creates a correctly formed private commitment |
| Transaction | Owned inputs exist and balance against private outputs, withdrawal and fee |
| Position open/health/close | A committed position follows application constraints |
| Hidden-order trigger | A committed condition is satisfied by an accepted public input |
| Settlement claim | An authorized application obligation creates the specified outputs |

Repository presence is not deployment evidence. See [Network and Deployments](../developers/deployments.md) for the components currently deployed and the security status of each environment.

