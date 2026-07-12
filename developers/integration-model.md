# Integration Model

Vayyl's long-term integration surface is a wallet SDK plus proof-bound Soroban adapters.

## Wallet integration

A wallet integration is expected to provide:

1. shielded key creation and recovery;
2. commitment and ciphertext synchronization;
3. private balance and transaction history reconstruction;
4. receiving-address generation;
5. note selection and local proof generation;
6. relayer discovery, fee quotes, and submission;
7. explicit disclosure of public-boundary metadata.

The SDK should not upload spending keys, note plaintext, or proof witnesses to Vayyl services.

## Application integration

A Soroban application integrates through an adapter that treats Vayyl notes as inputs and outputs. The adapter defines its public statement; the circuit proves the private witness satisfies it.

```text
wallet notes
  -> application proof
  -> verifier + adapter state transition
  -> Vayyl output notes or explicit public settlement
```

The adapter must bind contract ID, network, asset, action type, nonce, expiry, and every public settlement parameter. Domain separation prevents a proof prepared for one application from being replayed in another.

## Integration levels

| Level | Integration |
| --- | --- |
| Private payout | Application creates an authorized Vayyl output commitment |
| Private funding | User consumes notes to fund a public application action |
| Private state | Application stores commitments and accepts state-transition proofs |
| Full private loop | Funding, state updates, and settlement all remain inside Vayyl notes |

The full private loop provides the strongest product value, but also requires the most circuit and contract review.

