# VOI--ALGO

[![License: Apache 2.0](https://img.shields.io/badge/License-Apache_2.0-blue.svg)](./LICENSE) [![avm-algo-voi-bridge](https://img.shields.io/badge/avm--algo--voi--bridge-8A2BE2)](https://github.com/chopmob-cloud/avm-algo-voi-bridge) [![avm-algovoi-falcon](https://img.shields.io/badge/avm--algovoi--falcon-8A2BE2)](https://github.com/chopmob-cloud/avm-algovoi-falcon) [![avm-hbar-bridge-relayer](https://img.shields.io/badge/avm--hbar--bridge--relayer-8A2BE2)](https://github.com/chopmob-cloud/avm-hbar-bridge-relayer) [![avm-proofpack](https://img.shields.io/badge/avm--proofpack-8A2BE2)](https://github.com/chopmob-cloud/avm-proofpack) [![avm-wormhole-ntt-relayer](https://img.shields.io/badge/avm--wormhole--ntt--relayer-8A2BE2)](https://github.com/chopmob-cloud/avm-wormhole-ntt-relayer)

VOI to Algorand Mainnet Bridge

This repository contains a trust-minimized bridge that allows
VOI ASA deposits to be validated on-chain and released on Algorand
by an off-chain relayer.

## Architecture
VOI → (on-chain validator log) → Relayer → Algorand Escrow

## Components
- VOI Log Validator (TEAL, parameterized)
- Algorand Escrow App
- Stateless Relayer


```mermaid
flowchart TD
    %% =========================
    %% USER SIDE
    %% =========================
    U["User Wallet<br/>VOI Network"]

    %% =========================
    %% VOI CHAIN
    %% =========================
    subgraph VOI["VOI Network"]
        T["Treasury Wallet<br/>(Holds NUGGET ASA)"]
        A["V4 Log Validator App<br/>(No Custody)"]
        I["VOI Indexer"]
    end

    %% =========================
    %% RELAYER
    %% =========================
    subgraph RELAYER["Relayer (Off-chain)"]
        L["Log Listener"]
        D["Deduplication & Validation"]
        X["Payout Executor"]
    end

    %% =========================
    %% ALGORAND
    %% =========================
    subgraph ALGO["Algorand Network"]
        P["Algorand Treasury / Escrow"]
        RCV["User Algorand Address"]
    end

    %% =========================
    %% FLOWS
    %% =========================
    U -->|ASA Transfer| T
    U -->|App Call Deposit Metadata| A

    A -->|Emit Log| I

    I -->|Indexed Logs| L
    L --> D
    D -->|Valid Deposit| X

    X -->|Submit Tx| P
    P -->|Funds Released| RCV
```

## AlgoVoi AVM evidence & interoperability suite

This repository is one of a set of AlgoVoi projects for Algorand and Voi settlement evidence and cross-chain interoperability. A bridge or relayer executes a transfer; [avm-proofpack](https://github.com/chopmob-cloud/avm-proofpack) makes the underlying chain facts independently verifiable offline; and [avm-algovoi-falcon](https://github.com/chopmob-cloud/avm-algovoi-falcon) supplies post-quantum signing for keys, accounts and attestations. The row for **this repository** is shown in **bold**.

| Repository | Role |
|---|---|
| [avm-proofpack](https://github.com/chopmob-cloud/avm-proofpack) | Portable, offline-verifiable Algorand/Voi transaction evidence anchored in State Proofs — the shared evidence core. |
| [avm-algovoi-falcon](https://github.com/chopmob-cloud/avm-algovoi-falcon) | Falcon-1024 (FIPS 206) post-quantum keys, Algorand `falcon_verify` LogicSig accounts and offline attestations — the identity layer. |
| **[avm-voi-algo-bridge](https://github.com/chopmob-cloud/avm-voi-algo-bridge)** | VOI → Algorand mainnet bridge: on-chain log validator, escrow and relayer. |
| [avm-algo-voi-bridge](https://github.com/chopmob-cloud/avm-algo-voi-bridge) | Algorand → VOI mainnet bridge (reverse direction). |
| [avm-wormhole-ntt-relayer](https://github.com/chopmob-cloud/avm-wormhole-ntt-relayer) | Wormhole NTT relayer bridging tokens between Algorand and Base. |
| [avm-hbar-bridge-relayer](https://github.com/chopmob-cloud/avm-hbar-bridge-relayer) | Treasury-model bridge relayer between Algorand and Hedera (HBAR/HTS). |

## Related

<!-- related:begin -->
Part of the AlgoVoi **algorand** category — [browse the algorand category](https://github.com/chopmob-cloud?tab=repositories&q=topic%3Aalgorand).

- [`avm-algo-voi-bridge`](https://github.com/chopmob-cloud/avm-algo-voi-bridge): the bridge in the other direction
- `avm-bridge-framework`: the Algorand and Voi settlement framework design (design complete, nothing built yet)
- [`avm-mesh`](https://github.com/chopmob-cloud/avm-mesh): settlement receipts argued from Algorand and Voi state proofs
- [`avm-ac2`](https://github.com/chopmob-cloud/avm-ac2): AC2 consent bound to an avm-mesh settlement: proof of who authorised a transaction, on Algorand and Voi
- [`avm-algovoi-falcon`](https://github.com/chopmob-cloud/avm-algovoi-falcon): Falcon-1024 (FIPS 206) keys and Algorand post-quantum accounts
- [`avm-effectproof`](https://github.com/chopmob-cloud/avm-effectproof): Application-effect proofs for Algorand and Voi
- [`avm-hbar-bridge-relayer`](https://github.com/chopmob-cloud/avm-hbar-bridge-relayer): Algorand ↔ Hedera treasury-model bridge relayer
- [`avm-proofpack`](https://github.com/chopmob-cloud/avm-proofpack): Portable, offline-verifiable transaction evidence for Algorand and Voi, anchored in state proofs

_Private repos, not publicly linkable: `avm-bridge-framework`._
<!-- related:end -->
