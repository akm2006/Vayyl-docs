# Vayyl

![Vayyl](assets/vayyl-wordmark.svg)

## The private financial layer for Stellar

Vayyl is building a self-custodied private balance that can move through payments, positions, orders, and automated settlements without turning a user's entire financial history into public data.

Stellar already provides fast settlement, issued assets, and programmable Soroban contracts. Vayyl adds the privacy state between a public deposit and a public withdrawal: value is represented by encrypted notes, ownership is proven with zero knowledge, and spent notes are invalidated without revealing which note was used.

{% hint style="info" %}
Vayyl is under active development. The XLM Vault is the first live product surface; private transfers and application integrations described in these docs are the protocol direction and are labeled by delivery stage.
{% endhint %}

## One balance, several private actions

The target Vayyl wallet presents one private balance while managing notes underneath.

```mermaid
flowchart LR
    A[Public Stellar assets] -->|Shield| B[Private balance]
    B --> C[Send privately]
    B --> D[Open a private position]
    B --> E[Place a conditional order]
    C --> B
    D --> B
    E --> B
    B -->|Settle| F[Public Stellar recipient]
```

The same note system is intended to support:

* **Private payments** — transfer value to another shielded address and return change privately.
* **Private positions** — prove collateral, health, and authorization without publishing the full position.
* **Conditional settlement** — commit an order privately and reveal only the proof needed for execution.
* **Programmable payouts** — let applications settle rewards or obligations into a private balance.
* **Selective disclosure** — give a chosen auditor or institution scoped visibility without publishing activity globally.

## Why Vayyl exists

A public ledger is useful for verifying system integrity, but it should not force payroll, treasury movements, trading strategy, or commercial relationships into a permanent public profile. Stellar's own privacy roadmap identifies privacy pools, confidential tokens, and onchain zero-knowledge verifiers as complementary tools for these use cases.

Vayyl's design follows that direction: preserve public verification and asset integrity while minimizing the financial metadata exposed by ordinary use.

## Start here

* [How Vayyl works](concepts/how-vayyl-works.md)
* [The private balance](concepts/private-balance.md)
* [Product capabilities](product/overview.md)
* [Protocol architecture](architecture/overview.md)
* [Delivery roadmap](vision/roadmap.md)
