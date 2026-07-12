# Policy and Selective Disclosure

Financial privacy and policy enforcement do not have to be opposites. Vayyl's direction is to prove the minimum fact required by a policy without publishing a user's complete history.

## Association sets

An Association Set Provider (ASP) publishes a policy-defined set. A user proves that an eligible identity or deposit belongs to the accepted set—or is absent from a blocked set—without exposing the private Merkle path.

Different applications may select different providers or policies. The protocol should not hardcode one universal list as the definition of acceptable activity.

## Viewing capabilities

Planned viewing capabilities separate spending authority from visibility:

* **incoming view access** for discovering received notes;
* **full view access** for reconstructing selected wallet activity;
* **scoped disclosures** for a transaction, time range, asset, or application;
* **spending keys** that remain exclusively with the user.

The exact key hierarchy is a security-critical design item and is not implemented by the current Vault.

## Proof of policy, not publication of identity

A future institution-facing flow can combine a private transaction proof with an ASP proof or an externally issued credential proof. Contracts verify the policy result; identity documents remain outside the public ledger.

This direction follows the configurable privacy-pool model described in [Stellar's privacy documentation](https://developers.stellar.org/docs/build/apps/privacy) and the [Privacy Pools paper](https://privacypools.com/whitepaper.pdf).

