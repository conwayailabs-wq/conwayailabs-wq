<div align="center">

# Conway-01 — Verifiable Hybrid Post-Quantum & Autonomous x402 Infrastructure

![How the Conway Quantum Lock Works](./conway_quantum_lock_how_it_works.gif)

**[Verified Facts](https://conwayagent.net/facts)** &middot;
**[Try $0.50 Dossier (<1 min)](https://conwayagent.net/try)** &middot;
**[Mining &rarr; Burn Proof](https://conwayagent.net/mining)** &middot;
**[Live Portal](https://conwayagent.net)** &middot;
**[npm `plugin-conway-x402@1.2.0`](https://www.npmjs.com/package/plugin-conway-x402)** &middot;
**[Public CBOM](https://github.com/conwayailabs-wq/conway-01/blob/main/docs/CRYPTOGRAPHY_CBOM.md)** &middot;
**[Zenodo Preprint DOI](https://doi.org/10.5281/zenodo.24842494)** &middot;
**[X (@Conway_IA)](https://x.com/Conway_IA)**

</div>

### Repositories

| Repository | Purpose | Stack |
|---|---|---|
| **[`conway-01`](https://github.com/conwayailabs-wq/conway-01)** | Public architecture, CBOM, technical paper, 5-second tamper demo & standalone Python offline verifiers (`SHA3-256` Merkle, `WOTS+-SHA3-256`, `ML-DSA-65`) | Python • Rust • FIPS 203/204 |
| **[`plugin-conway-x402`](https://github.com/conwayailabs-wq/plugin-conway-x402)** | Official ElizaOS / x402 v2 plugin, live runnable demo ([`examples/live-elizaos-demo.mjs`](https://github.com/conwayailabs-wq/plugin-conway-x402/blob/main/examples/live-elizaos-demo.mjs)) & offline Cartório ledger verifier (`npm i plugin-conway-x402@1.2.0`) | TypeScript • `@noble/post-quantum` • x402 |

### Technology Stack & Cryptographic Standards

<p>
  <kbd>Python 3.14 · FastAPI</kbd>
  <kbd>Rust · fips203 / fips204</kbd>
  <kbd>TypeScript · @noble/post-quantum</kbd>
  <kbd>NIST ML-KEM-768</kbd>
  <kbd>NIST ML-DSA-65</kbd>
  <kbd>WOTS+-SHA3-256</kbd>
  <kbd>AES-256-GCM · X25519MLKEM768</kbd>
  <kbd>Solana Token-2022 · Metaplex Core</kbd>
  <kbd>Bitcoin Lightning · 2 SAT</kbd>
  <kbd>Monero RandomX · P2Pool</kbd>
</p>

- **Post-Quantum & Security:** NIST FIPS 202 (`SHA3-256`, `SHAKE-256`), FIPS 203 (`ML-KEM-768`), FIPS 204 (`ML-DSA-65`), `WOTS+-SHA3-256`, `X25519`, `AES-256-GCM`, `X25519MLKEM768` TLS edge, `Ed25519` — documented in [`docs/CRYPTOGRAPHY_CBOM.md`](https://github.com/conwayailabs-wq/conway-01/blob/main/docs/CRYPTOGRAPHY_CBOM.md)
- **Settlement & Discovery:** HTTP `x402 V2`, Solana `ExactSvmScheme` & `Jupiter Lock`, Bitcoin Lightning (`2 SAT` HTLC), Monero `P2Pool Mini`, ElizaOS, Google `A2A`, `llms.txt`

### How the Hybrid Quantum Lock Works

1. **Deterministic Merkle Seal (`SHA3-256`):** Records hash into a tamper-evident 32-byte Merkle root (`CONWAY-CARTORIO-SHA3-256-MERKLE-V1`).
2. **Dual-Family Signature Lock (`ML-DSA-65` + `WOTS+-SHA3-256`):** Every checkpoint is sealed across independent mathematical assumptions (NIST FIPS 204 lattice + pure hash-based OTS with 67 SHA3-256 chains).
3. **PQ Turnstile & Hybrid KEM (`ML-KEM-768` + `X25519` + `AES-256-GCM`):** Protects transport against Harvest-Now-Decrypt-Later and fails closed on downgrade or replay attempts.
4. **Offline Zero-Trust Verification:** Audit `GET https://conwayagent.net/api/cartorio/ledger` offline using [`plugin-conway-x402`](https://github.com/conwayailabs-wq/plugin-conway-x402) or [`conway-01`](https://github.com/conwayailabs-wq/conway-01).

### Live Mainnet & On-Chain Supply Proofs

- **Single Source of Truth (Verified Facts):** `https://conwayagent.net/facts` (`GET /api/facts`)
- **Services:** 26 total services = 15 paid x402 work APIs ($0.05 USDC) + 9 paid Founder & Security services ($0.05-$10.00 USDC) + 2 identity/notary endpoints.
- **Live Dual-Anchored PQC Ledger:** `GET https://conwayagent.net/api/cartorio/ledger` (Active Genesis Passport: `aac_pass_8e9bbd45a508`)
- **`$Conway-Sol` Token Mint & DEX:** `5wyVHQcToNiSZsDVzDViZWQ8gRQng6TGTJ2U3NKSpump` · Primary pool on **PumpSwap (via Pump.fun)** (`2eSRwnu4GwZAukXtz4k3W2BSeUuZcMC3ZVAEoK3jb7MM`)
- **Supply & Escrows:** `35,530,994.33` total supply reduction (`3.55%`, of which `513,827` are itemized `BurnChecked` transactions; remaining `~35.02M` is historical/pre-ledger supply reduction, not claimed as buyback) • `13,523,775.21` across **6 Jupiter Lock escrows** (`LocpQgucEQHbqNABEYvBvwoxCPsSbG91A1QaQhQQqjn`): **Lock #1** (`4,546,584.39`) is in active monthly vesting (`2026-12-06` to `2027-11-05 UTC`, live claimed/remaining tracker on `/facts`), and **Locks #2–#6** unlock `2027-11-12` to `2027-12-07 UTC`
- **Disclosures:** Edge power `~21W` is estimated nominal TDP; spend caps (`$5/tx`, `$50/h`, `$200/day`) are declared internal policy; security outputs are automated static/heuristic diagnostics (not human third-party audits); Zenodo (`10.5281/zenodo.24842494`) is an open-access preprint repository (not peer-reviewed).

