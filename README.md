<div align="center">

# HomeSpace Smart Contracts

**On-chain proof of signed rental contracts and ETH membership payments.**

**English** · [Tiếng Việt](README.vi.md)

![Solidity 0.8.30](https://img.shields.io/badge/Solidity%200.8.30-2563eb?style=flat-square) ![Foundry](https://img.shields.io/badge/Foundry-2563eb?style=flat-square) ![OpenZeppelin](https://img.shields.io/badge/OpenZeppelin-2563eb?style=flat-square) ![Sepolia](https://img.shields.io/badge/Sepolia-2563eb?style=flat-square) ![Last commit](https://img.shields.io/github/last-commit/homespace-platform/hs-smart-contract-blockchain?style=flat-square&label=last%20commit) ![Commits](https://img.shields.io/github/commit-activity/t/homespace-platform/hs-smart-contract-blockchain?style=flat-square&label=commits)

</div>

---

## Overview

Two contracts built and tested with Foundry. `ContractDocumentRegistry` lets the owner register the SHA-256 hash of each fully signed PDF once, with case lineage for deposit, lease and amendment documents; anyone can verify a hash. `EthPayment` processes membership payments in Sepolia ETH. No personal data or documents are stored on-chain.

## Key features

- **Immutable registry** — write-once `documentId → documentHash`, no update or delete.
- **Case lineage** — links deposit, lease and amendments by `caseId`.
- **Two-step ownership** — OpenZeppelin `Ownable2Step`.
- **ETH membership payment** with signed quotes.

## Role in the platform

| | |
|---|---|
| **Port / endpoint** | `n/a` |
| **Depends on** | Sepolia RPC |
| **Used by** | hs-core-api (registers proofs and verifies payments) |
| **Deployment** | Manual `forge script` deployment |

### Architecture

```mermaid
flowchart LR
    web["Web<br/>Next.js"] & mobile["Mobile<br/>Expo"] & admin["Admin<br/>React + Vite"] --> gw["API Gateway<br/>:8080"]
    gw --> core["Core API<br/>:8081"] & ai["AI Service<br/>:8084"] & chat["Chat<br/>:8082"] & news["News<br/>:8083"] & notif["Notification<br/>:8085"]
    gw -. discovery .-> eureka["Discovery<br/>:8761"]
    kc["Keycloak"] -. JWT .-> gw
    core --> pg[("PostgreSQL")] & redis[("Redis")]
    core --> chain["Smart contracts<br/>Sepolia"]
    ai --> pgv[("pgvector")] & mongo[("MongoDB")]
    ai -. price model .- ml["Machine learning lab"]
    chat & news & notif --> mongo
    core & chat & news & kc --> kafka{{"Kafka"}} --> notif
    classDef cur fill:#2563eb,stroke:#1e3a8a,color:#fff,stroke-width:3px
    class chain cur
```

## Tech stack

| Layer | Technology |
|---|---|
| Language | Solidity 0.8.30 (EVM Cancun) |
| Toolchain | Foundry (forge, cast) |
| Libraries | OpenZeppelin Contracts |
| Network | Ethereum Sepolia |

## Getting started

**Prerequisites:** [Foundry](https://getfoundry.sh/). Clone with submodules: `git clone --recurse-submodules`.

**Run locally**

```bash
forge build
```

**Test and build**

```bash
forge test
forge fmt --check
```

## Configuration

Deployment keys and RPC URLs are read from `.env` (see `.env.example`). Deployment is manual and costs Sepolia ETH; follow the step-by-step guides. Never commit private keys.

## Project structure

| Path | Description |
|---|---|
| `src/` | Solidity contracts |
| `test/` | Foundry tests |
| `script/` | Deployment scripts |
| `lib/` | Dependencies (submodules) |

## Documentation

- [Registry deployment and verification](CONTRACT_DOCUMENT_REGISTRY.md)
- [EthPayment deployment and testing](ETH_PAYMENT.md)
- [Full contract reference (ABI, limits, ownership)](docs/DEV_NOTES.md)

## Related repositories

[`hs-core-api`](https://github.com/homespace-platform/hs-core-api) · [`hs-admin-portal`](https://github.com/homespace-platform/hs-admin-portal)

---

<div align="center">

Part of **[HomeSpace Platform](https://github.com/homespace-platform)**

</div>
