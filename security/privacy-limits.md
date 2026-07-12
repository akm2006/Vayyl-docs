# Privacy Limits

Vayyl makes specific cryptographic facts private. It does not make the surrounding internet, wallet, or Stellar ledger disappear.

## Public boundaries

Shielding exposes the source, asset, amount, pool, and time. Public settlement exposes the asset, amount, destination, relayer, and time. A proof can hide which private note authorized the action; it cannot hide parameters that the Stellar asset transfer itself requires publicly.

## Correlation risks

Observers may correlate actions using:

* uncommon amounts;
* short deposit-to-withdrawal timing;
* a small or inactive privacy set;
* repeated destinations;
* relayer request metadata;
* wallet IP and browser fingerprints;
* unique application call patterns;
* compromised viewing or recovery keys.

## Mitigation direction

Private transfers and change keep intermediate activity away from public settlement. Relayers separate transaction submission. Batching can blur timing. Wallet guidance can discourage unique boundary patterns. Multiple applications sharing the note system add activity to the same set.

None of these produces a universal anonymity guarantee. Vayyl will describe measurable privacy properties and assumptions instead of promising that every use is untraceable.

