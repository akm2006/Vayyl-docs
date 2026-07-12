# Contracts

## Current vault deployment

| Component | Address |
| --- | --- |
| XLM vault pool | [`CBUN…X33A`](https://stellar.expert/explorer/testnet/contract/CBUNTVFHCNN5CYNA3TLTSWPVYX5ED5V6W6X3Y5EAHUOZYJRUPYNAX33A) |
| Groth16 verifier | [`CA7V…I55P`](https://stellar.expert/explorer/testnet/contract/CA7VKFZRWSYIZTW34QXQCQJGON5R4PQSJGTUKJQIHLCCUILVGRI55PEP) |
| ASP membership | `CCGQLQS5JZQWXG72FFPLM3PKPBPBAP636C7YSVTJY5VYA5UXGLR4Q4WZ` |
| ASP non-membership | `CD3HTYBLAQVGQQSTONHPS5PQ4G4Y7T7ZRHH7FJ776W46MS7HYP6YAANY` |
| Native XLM asset contract | `CDLZFC3SYJYDZT7K67VZ75HPJVIEUVNIXF47ZG2FB2RMQQVU2HHGCYSC` |

The deposit and withdrawal verification keys are registered in the verifier. The pool is configured for a fixed denomination of 10,000,000 stroops, equal to 1 XLM.

## Repository modules

The wider repository also contains contract and circuit work for private transfers, positions, hidden orders, liquidations, and agentic settlement. Those modules describe the intended protocol surface; they are not included in the current public vault deployment unless explicitly listed above.
