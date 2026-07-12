# Verified Deployment

The current Vayyl vault is deployed on Stellar Testnet. It is the environment used by the public application while the protocol proceeds through security review and release gates.

## Browser-verified flow

| Step | Transaction |
| --- | --- |
| 1 XLM deposit | [`87a0fb6b…b2f0fbf`](https://stellar.expert/explorer/testnet/tx/87a0fb6b72cd3ee5709d05aa879717c295e26846e1b0f601f77908271b2f0fbf) |
| Relayed withdrawal | [`c649b545…be1abc`](https://stellar.expert/explorer/testnet/tx/c649b545db2809e76dfb0648c1f29dae6d47c70be5ebf7f638bd2d1aa4be1abc) |

The tested browser sequence included deposit, encrypted backup export, local-note removal, backup import, and withdrawal to a separately funded recipient.

## What the receipts establish

* The pool accepted a real XLM deposit and recorded a commitment.
* The browser produced a withdrawal proof accepted by the deployed verifier.
* The relayer submitted the withdrawal instead of the original wallet.
* The pool recorded the nullifier and transferred 1 XLM to the proof-bound recipient.

These receipts do not establish a production anonymity set, an audit, or hidden Stellar entry and exit transactions. Those are separate release requirements.
