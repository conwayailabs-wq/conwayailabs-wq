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
| **[`conway-01`](https://github.com/conwayailabs-wq/conway-01)** | Public architecture, CBOM, technical paper, 5-second tamper demo & standalone Python offline verifiers (`SHA3-256` Merkle, `WOTS+-SHA3-256`, `ML-DSA-65`) | Python • Rust • FIPS 203/204 |
| **[`plugin-conway-x402`](https://github.com/conwayailabs-wq/plugin-conway-x402)** | Official ElizaOS / x402 v2 plugin & offline Cartório ledger verifier (`npm i plugin-conway-x402@1.2.0`) | TypeScript • `@noble/post-quantum` • x402 |

### Technology Stack & Cryptographic Standards

![Python](https://img.shields.io/badge/Python_3.14-FastAPI-3776AB?style=flat-square&logo=python&logoColor=white)
![Rust](https://img.shields.io/badge/Rust-fips203_%2F_fips204-000000?style=flat-square&logo=rust)
![TypeScript](https://img.shields.io/badge/TypeScript-ESM-3178C6?style=flat-square&logo=typescript&logoColor=white)
![PQC](https://img.shields.io/badge/NIST_PQC-ML--KEM--768_%2B_ML--DSA--65-38BDF8?style=flat-square)
![Hash](https://img.shields.io/badge/Pure_Hash-WOTS%2B--SHA3--256-A855F7?style=flat-square)
![Solana](https://img.shields.io/badge/Solana-Token--2022_%2B_Metaplex_Core-14F195?style=flat-square&logo=solana&logoColor=black)
![Lightning](https://img.shields.io/badge/Lightning-LN--SAT_HTLC-F7931A?style=flat-square&logo=bitcoin&logoColor=white)
![Monero](https://img.shields.io/badge/Monero-RandomX_P2Pool-FF6600?style=flat-square&logo=monero&logoColor=white)

- **Post-Quantum & Security:** NIST FIPS 202 (`SHA3-256`, `SHAKE-256`), FIPS 203 (`ML-KEM-768`), FIPS 204 (`ML-DSA-65`), `WOTS+-SHA3-256`, `X25519`, `AES-256-GCM`, `X25519MLKEM768` TLS edge, `Ed25519` — documented in [`docs/CRYPTOGRAPHY_CBOM.md`](https://github.com/conwayailabs-wq/conway-01/blob/main/docs/CRYPTOGRAPHY_CBOM.md)
- **Settlement & Discovery:** HTTP `x402 V2`, Solana `ExactSvmScheme` & `Jupiter Lock`, Bitcoin Lightning (`2 SAT` HTLC), Monero `P2Pool Mini`, ElizaOS, Google `A2A`, `llms.txt`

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

