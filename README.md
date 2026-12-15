https://github.com/user-attachments/assets/6b0e9acf-5498-42e6-8b6c-7b92c5011dab

# BSC ERC-4337 Post-Quantum Wallet Demo

Create a post-quantum wallet on BSC and send native BNB with an ERC-4337 UserOperation. The demo supports ML-DSA-65 and SLH-DSA-SHA2-128s.

## Overall architecture

![BSC ERC-4337 post-quantum wallet architecture](assets/pq-wallet-flow.svg)

## Component requirements

1. **PQC wallet.** Use the demo as a reference for PQ key management and UserOperation signing. Adapt the factory and account contracts to your project's needs.
2. **ERC-4337 bundler.** Use a bundler that recognizes the BSC precompiles. Raise its UserOperation size limit for SLH-DSA-SHA2-128s.
3. **BSC validator network.** Run validators that support the PQ precompiles with Hooke active. [BEP-736](https://github.com/bnb-chain/BEPs/pull/743), [Geth-BSC](https://github.com/bnb-chain/bsc/pull/3927), [Reth-BSC](https://github.com/bnb-chain/reth-bsc/pull/687)

## Run the demo

Requires Node.js 20.19 or later.

1. [Deploy the contracts](contract/README.md) to set up EntryPoint v0.8 and `PQAccountFactory`.
2. [Run the wallet demo](wallet/README.md) to create a wallet and send BNB.
