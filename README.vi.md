<div align="center">

# HomeSpace Smart Contracts

**Bằng chứng on-chain cho hợp đồng thuê đã ký và thanh toán hội viên bằng ETH.**

**Tiếng Việt** · [English](README.md)

![Solidity 0.8.30](https://img.shields.io/badge/Solidity%200.8.30-2563eb?style=flat-square) ![Foundry](https://img.shields.io/badge/Foundry-2563eb?style=flat-square) ![OpenZeppelin](https://img.shields.io/badge/OpenZeppelin-2563eb?style=flat-square) ![Sepolia](https://img.shields.io/badge/Sepolia-2563eb?style=flat-square) ![Last commit](https://img.shields.io/github/last-commit/homespace-platform/hs-smart-contract-blockchain?style=flat-square&label=last%20commit) ![Commits](https://img.shields.io/github/commit-activity/t/homespace-platform/hs-smart-contract-blockchain?style=flat-square&label=commits)

</div>

---

## Tổng quan

Hai smart contract được build và test bằng Foundry. `ContractDocumentRegistry` cho owner ghi một lần SHA-256 của từng PDF đã ký đủ, kèm quan hệ hồ sơ cho hợp đồng cọc, thuê và phụ lục; ai cũng kiểm tra được hash. `EthPayment` xử lý thanh toán gói hội viên bằng Sepolia ETH. Không lưu dữ liệu cá nhân hay tài liệu trên chain.

## Tính năng chính

- **Registry bất biến** — ghi một lần `documentId → documentHash`, không sửa/xóa.
- **Quan hệ hồ sơ** — liên kết cọc, thuê, phụ lục qua `caseId`.
- **Chuyển quyền hai bước** — OpenZeppelin `Ownable2Step`.
- **Thanh toán hội viên ETH** với báo giá có chữ ký.

## Vai trò trong hệ thống

| | |
|---|---|
| **Cổng / điểm truy cập** | `n/a` |
| **Phụ thuộc** | Sepolia RPC |
| **Được dùng bởi** | hs-core-api (registers proofs and verifies payments) |
| **Triển khai** | Manual `forge script` deployment |

### Kiến trúc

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

## Công nghệ

| Hạng mục | Công nghệ |
|---|---|
| Language | Solidity 0.8.30 (EVM Cancun) |
| Toolchain | Foundry (forge, cast) |
| Libraries | OpenZeppelin Contracts |
| Network | Ethereum Sepolia |

## Bắt đầu

**Yêu cầu:** [Foundry](https://getfoundry.sh/). Clone kèm submodule: `git clone --recurse-submodules`.

**Chạy local**

```bash
forge build
```

**Kiểm thử và build**

```bash
forge test
forge fmt --check
```

## Cấu hình

Khóa deploy và RPC URL đọc từ `.env` (xem `.env.example`). Deploy thủ công và tốn Sepolia ETH; làm theo hướng dẫn từng bước. Không commit khóa riêng.

## Cấu trúc thư mục

| Đường dẫn | Mô tả |
|---|---|
| `src/` | Smart contract Solidity |
| `test/` | Test Foundry |
| `script/` | Script deploy |
| `lib/` | Thư viện (submodule) |

## Tài liệu

- [Deploy và kiểm tra registry](CONTRACT_DOCUMENT_REGISTRY.md)
- [Deploy và test EthPayment](ETH_PAYMENT.md)
- [Tài liệu contract đầy đủ (ABI, giới hạn, quyền)](docs/DEV_NOTES.md)

## Repo liên quan

[`hs-core-api`](https://github.com/homespace-platform/hs-core-api) · [`hs-admin-portal`](https://github.com/homespace-platform/hs-admin-portal)

---

<div align="center">

Thuộc **[Nền tảng HomeSpace](https://github.com/homespace-platform)**

</div>
