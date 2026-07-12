# Use the Vault

## Before you begin

Install the Freighter wallet and keep it on the network requested by the application. The wallet needs enough XLM for the 1 XLM note and its transaction fee. A withdrawal destination must already be funded on the same network.

## Create and recover a note

1. Open the Vayyl application and connect Freighter.
2. Unlock the workspace. Freighter signs a fixed message locally to derive the wallet-bound shielded identity.
3. Open **XLM Vault** and choose **Shield**.
4. Confirm the 1 XLM transaction. The browser generates the proof in a Web Worker and stores the resulting note locally.
5. Open **Settings** and export the encrypted note backup.
6. Clear the local notes, then import the backup with the same connected wallet.
7. Return to **XLM Vault**, choose **Unshield**, enter a funded Stellar destination, and submit.

The withdrawal is sent by the relayer, while the zero-knowledge proof binds the settlement to the destination selected in the browser.

{% hint style="warning" %}
An encrypted backup is wallet-bound. A different wallet cannot decrypt or spend it. Keep the backup private and never share a wallet recovery phrase.
{% endhint %}

## Verify the result

Every completed deposit and withdrawal links to Stellar Expert. The Explorer receipt provides independent evidence of contract invocation, proof verification, token movement, and the resulting commitment or nullifier event.
