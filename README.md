https://github.com/user-attachments/assets/c1b937b4-94f3-4726-9519-ee321fb1b34e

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

## BSC Testnet Demo

Tested on BSC Chapel (chain ID `97`) on 2026-12-21 after [Hooke activation](https://testnet.bscscan.com/block/149720805).

| Component | Endpoint or address |
| --- | --- |
| Bundler | [https://bsc-megafuel-testnet.nodereal.io/4337/bundler](https://bsc-megafuel-testnet.nodereal.io/4337/bundler) |
| EntryPoint v0.8 | [`0x4337084D9E255Ff0702461CF8895CE9E3b5Ff108`](https://testnet.bscscan.com/address/0x4337084D9E255Ff0702461CF8895CE9E3b5Ff108) |
| Demo PQAccountFactory | [`0x51d506c602073A811c1408870837e2092CE1ad1F`](https://testnet.bscscan.com/address/0x51d506c602073A811c1408870837e2092CE1ad1F) |

| Wallet | Address | Deployment tx | Transfer tx (0.001 tBNB) |
| --- | --- | --- | --- |
| ML-DSA-65 (`0x71`) | [`UQBJ1PsXvS3eFqDqOzmEYmm4Z86XIAHjvQmtJzNNYqnSpLPx`](https://testnet.bscscan.com/address/0x4D4548fC644cB2DeD71406F342127cf44b63699f) | [`0xea1bdb57…ec1d03e1`](https://testnet.bscscan.com/tx/0xea1bdb573d3aeb417df291e65b5905f4b67cd56417c825d7f4dce1c0ec1d03e1) | [`0xc064db5c…50dcb3b5`](https://testnet.bscscan.com/tx/0xc064db5c3edaaaeff29c3943d2b4a9fba626a4c9a087c933874959d850dcb3b5) |
| SLH-DSA-SHA2-128s (`0x72`) | [`0x02599BB069c6f61Fc1Cf765a09Ba13724264C67d`](https://testnet.bscscan.com/address/0x02599BB069c6f61Fc1Cf765a09Ba13724264C67d) | [`0x03b74494…0963b30a`](https://testnet.bscscan.com/tx/0x03b744940a2119f4c23f33cf5e959e26aa964f814ebfd3d77ec9faa30963b30a) | [`0x9911b891…b663d820`](https://testnet.bscscan.com/tx/0x9911b891c574abfc88da181667d18a5d12f8c616c25f4df628860274b663d820) |
