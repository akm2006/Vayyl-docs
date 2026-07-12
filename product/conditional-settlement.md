# Conditional Settlement

Conditional settlement lets a user commit an instruction without publishing the full instruction before its execution condition is met.

## Hidden orders

The planned hidden-order flow separates commitment from execution:

1. The wallet commits order parameters and ownership to the hidden-order registry.
2. A keeper observes public market inputs, not the hidden witness.
3. When a condition can be satisfied, the owner or authorized prover creates a trigger proof.
4. The contract verifies the proof, consumes the order nullifier, and routes settlement into private output notes.

This can protect limit levels and strategy intent from simple pre-execution copying. It does not hide public oracle data, contract invocation timing, or any public asset movement required by the adapter.

## Required components

| Component | Responsibility |
| --- | --- |
| Hidden-order registry | Store order commitments and reject repeated execution |
| Trigger circuit | Prove committed conditions against an accepted oracle input |
| Oracle adapter | Normalize and authenticate the public price input |
| Keeper network | Detect eligible orders and submit execution attempts |
| Pool adapter | Consume private funding and create private settlement outputs |

The order and settlement must be atomic: either the proof-bound state transition and value movement both succeed, or neither does.

