# Notes, Commitments and Nullifiers

## Notes

A note is a private claim to value. A production note format needs at least:

```text
asset identifier
value
recipient spend key or diversified address
randomness
application domain
version
```

Version and domain separation prevent a commitment valid in one context from being replayed as a different asset or application state.

## Commitments

The wallet hashes the note into a commitment using the circuit's canonical Poseidon2 encoding. Contracts append commitments to a Merkle tree and retain accepted roots for a bounded period.

The proof demonstrates membership in an accepted root without revealing the leaf position. The root history must be long enough for normal wallet synchronization while bounded enough to keep contract state manageable.

## Nullifiers

A nullifier is deterministically derived from a spend-authorizing secret and note context. Revealing it does not reveal the note, but revealing it twice identifies a double-spend attempt. The pool stores used nullifiers permanently or for as long as the corresponding value can remain spendable.

## Output encryption

Commitments alone do not tell a recipient which note belongs to them. Each output therefore needs an encrypted payload that the recipient can attempt to decrypt. The commitment, ciphertext, asset domain, and recipient key agreement must be bound consistently so a relayer cannot substitute an unreadable output.

## Circuit and contract parity

Field encoding, endianness, hash parameters, point serialization, public-input order, and domain constants are consensus-critical at the application layer. Reproducible cross-language vectors are required before a production release.

