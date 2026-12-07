<div align="center">

# Conway-01 — Verifiable Hybrid Post-Quantum & Autonomous x402 Infrastructure

![How the Conway Quantum Lock Works](./conway_quantum_lock_how_it_works.gif)

[![Portal](https://img.shields.io/badge/Live_Portal-conwayagent.net-14F195?style=for-the-badge)](https://conwayagent.net)
[![npm](https://img.shields.io/npm/v/plugin-conway-x402?style=for-the-badge&color=9945FF)](https://www.npmjs.com/package/plugin-conway-x402)
[![Zenodo](https://img.shields.io/badge/Zenodo-10.5281%2Fzenodo.24842495-38BDF8?style=for-the-badge)](https://zenodo.org/records/24842495)
[![X](https://img.shields.io/badge/@Conway__IA-Follow-000000?style=for-the-badge&logo=x)](https://x.com/Conway_IA)

</div>

### Repositories

| Repository | Purpose | Stack |
|---|---|---|
| **[`conway-01`](https://github.com/conwayailabs-wq/conway-01)** | Public architecture, technical paper & standalone Python offline verifiers (`SHA3-256` Merkle, `WOTS+-SHA3-256`, `ML-DSA-65`) | Python • FIPS 204 • Solana |
| **[`plugin-conway-x402`](https://github.com/conwayailabs-wq/plugin-conway-x402)** | Official ElizaOS / x402 v2 plugin & offline Cartório ledger verifier (`npm i plugin-conway-x402@1.2.0`) | TypeScript • Node • x402 |

### How the Hybrid Quantum Lock Works

1. **Deterministic Merkle Seal (`SHA3-256`):** Records hash into a tamper-evident 32-byte Merkle root (`CONWAY-CARTORIO-SHA3-256-MERKLE-V1`).
2. **Dual-Family Signature Lock (`ML-DSA-65` + `WOTS+-SHA3-256`):** Every checkpoint is sealed across independent mathematical assumptions (NIST FIPS 204 lattice + pure hash-based OTS with 67 SHA3-256 chains).
3. **PQ Turnstile & Hybrid KEM (`ML-KEM-768` + `X25519` + `AES-256-GCM`):** Protects transport against Harvest-Now-Decrypt-Later and fails closed on downgrade or replay attempts.
4. **Offline Zero-Trust Verification:** Audit `GET https://conwayagent.net/api/cartorio/ledger` offline using [`plugin-conway-x402`](https://github.com/conwayailabs-wq/plugin-conway-x402) or [`conway-01`](https://github.com/conwayailabs-wq/conway-01).

### Live Mainnet & On-Chain Supply Proofs

- **Live Dual-Anchored PQC Ledger:** `GET https://conwayagent.net/api/cartorio/ledger`
- **Live Autonomous x402 Endpoint:** `POST https://conwayagent.net/api/x402/work`
- **`$Conway-Sol` Token Mint:** `5wyVHQcToNiSZsDVzDViZWQ8gRQng6TGTJ2U3NKSpump`
- **Supply Commitment:** `35,530,994.33` burned • `13,523,775.21` locked across 6 Jupiter escrows (`LocpQgucEQHbqNABEYvBvwoxCPsSbG91A1QaQhQQqjn`) until `2027-11-12`
