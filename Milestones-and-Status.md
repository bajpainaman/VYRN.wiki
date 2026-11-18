# Milestones and Status

> **In progress.** This page was written against `ea9674a`. PRs #44–#47 (merged 01:15–01:26 UTC) changed vyrn-bbo, vyrn-lane, vyrn-engine and vyrn-replica, and the update for them is not done yet. Statements about engine replay, replica wiring and lane routing may be out of date; the code at the pinned commit wins.

Status of `main` at [`a9f0d61`](https://github.com/bajpainaman/VYRN/commit/a9f0d61041cf37f220dc3ac8e7b26969d22ea6e0) against the milestones of [spec/11-build.md](https://github.com/bajpainaman/VYRN/blob/a9f0d61041cf37f220dc3ac8e7b26969d22ea6e0/spec/11-build.md) §11.1.

**No milestone is complete.** 11 §11.1: "A milestone ends when every exit benchmark passes in a signed report on the target hardware, not on a date." No benchmark has run (README), `bench/reports/` is empty, and no lab runner exists. The table below shows which deliverables have code, not which exits have passed.

## Milestones (11 §11.1)

Team sizes and durations are budgets from the spec.

| M | Goal | Exit benchmarks | Deliverables with code on main | Missing deliverables | Team, duration (budget) |
|---|---|---|---|---|---|
| M0 | The floor and the oracle | B1 on ≥ 1 NIC; B18 on `REF`; asm gate green on the echo path; oracle passes every scenario | workspace, S1 CI, `vyrn-types`, `vyrn-wire`, `vyrn-crypto`; `vyrn-nic` with `sim` and `kernel_udp`; `vyrn-vx-oracle` with scenario files | efvi and dpdk backends; the C shim (one function today); `vyrn-bench echo`; the capture rig; B1, B18 | 4, 6 weeks |
| M1 | One lane, simulated | B2, B6; 10⁹ messages diffed clean; 10⁴ sim seeds clean | `vyrn-cut` (with loom models), `vyrn-risk`, `vyrn-lane`, `vyrn-engine` | `vyrn-sim` as a simulator with SF scenarios; proptest/differential harness against the oracle; real fuzz targets | 6, 8 weeks |
| M2 | One box at 1B msgs/s | B3, B7, B8, B9 on `REF`; sim SF scenarios; pool and pacing-SDK tests | `vyrn-bbo` (steps, `Shed`, uncross) | pooled lanes and `AcctTake` in the engine; multi-core live engine; pacing SDK; full-rate generators; Vx-in-Rust embedding | 8, 12 weeks |
| M3 | Replication and finality, BASE | B4 (A–E), B5, B10, B11 BASE, B12 Rust, B19 | `vyrn-log`, `vyrn-data` (library), `vyrn-consensus`, `vyrn-replica` (order core) | replica data join, Simplex wiring, replay threads; warm standby and promotion; `vyrn-vx-client` | 10, 12 weeks |
| M4 | Epochs, and the Vx client at speed | B12 Vx, B4 with F and G, B13, B14, B17 | `vyrn-epoch` (schedule, go/no-go, handoff certificate, fencing, notices, membership) | opening auction control, role state machines and tail stream (vyrn-epoch's own list); parallel Vx client | 10, 12 weeks |
| M5 | BASE in production | B15, B16, B20; all of B1–B20 for BASE in one release; 30-day soak | `vyrn-md` (MBO encoder, record codec, subscriber); `vyrn-risk`; `aws.toml` and `consumer.toml` profiles | drop copy; dashboards, alerts, runbooks (`.gitkeep` only); external audit | 12, 14 weeks |
| M6 | CHAIN in production | B11 CHAIN, B3 with two MACs, B13 with 15 nodes, B4 across operators; external audit; 60-day testnet | `vyrn-chain` (EIP-712 codec, withdrawal tree, balance SMT, guardian review); [L1 bridge contracts](L1-Bridge-Contracts) | wallet session open, TESLA disclosure, LtHash commitment, slashing, forced inclusion; `vyrn-validator` (stub) | 14, 16 weeks |

Total (budget): 80 weeks and about 800 person-weeks.

## Crate and binary status

| Package | Status | Notes |
|---|---|---|
| [vyrn-types](Crate-vyrn-types) | Implemented | released as vyrn-types-v0.1.0 |
| [vyrn-crypto](Crate-vyrn-crypto) | Implemented | released as vyrn-crypto-v0.1.0 |
| [vyrn-wire](Crate-vyrn-wire) | Implemented | released as vyrn-wire-v0.1.0; `PROTO_VERSION` = 2 |
| [vyrn-cut](Crate-vyrn-cut) | Implemented | loom models |
| [vyrn-risk](Crate-vyrn-risk) | Implemented (partial) | v2 perps out of scope |
| [vyrn-lane](Crate-vyrn-lane) | Implemented (partial) | PR #32 |
| [vyrn-bbo](Crate-vyrn-bbo) | Implemented (partial) | PR #28 |
| [vyrn-engine](Crate-vyrn-engine) | Implemented (partial) | PR #39; single-threaded live mode, replay of own logs only, no pool |
| [vyrn-nic](Crate-vyrn-nic) | Implemented (partial) | `sim` and `kernel_udp` only |
| [vyrn-log](Crate-vyrn-log) | Implemented | |
| [vyrn-data](Crate-vyrn-data) | Implemented (partial) | PR #37; binary is an empty `main` |
| [vyrn-consensus](Crate-vyrn-consensus) | Implemented (partial) | |
| [vyrn-replica](Crate-vyrn-replica) | Implemented (partial) | PR #38; order core only; binary is an empty `main` |
| [vyrn-epoch](Crate-vyrn-epoch) | Implemented (partial) | PR #36, bridge signer table from #42 |
| [vyrn-chain](Crate-vyrn-chain) | Implemented (partial) | PRs #34, #42 |
| [vyrn-md](Crate-vyrn-md) | Implemented (partial) | PR #40; drop copy and both binaries not yet |
| [vyrn-sim](Crate-vyrn-sim) | Implemented (partial) | oracle binding and scenarios, not the cluster simulator |
| [vyrn-bench](Crate-vyrn-bench) | Implemented (partial) | generator and histograms |
| [vyrn-seq](Binary-vyrn-seq) | **Stub** | `fn main() {}` |
| [vyrn-validator](Binary-vyrn-validator) | **Stub** | `fn main() {}` |
| [vyrn-admin](Binary-vyrn-admin) | Implemented (partial) | `release verify` only |
| `vyrn-vx-oracle` | Implemented | [Vx oracle and client](Vx-Oracle-and-Client) |
| `vyrn-vx-client` | **Stub** | `.gitkeep` only |
| `c/vyrn-nic-shim` | **Stub** | `vyns_abi_version` only |

## Risks (11 §11.2)

R1–R15 have mitigations and kill criteria, and none is closed: each kill criterion depends on a benchmark (B1, B2, B3, B8, B12, B16, B17, SF-33) that has not run. The kill criteria never restate a requirement (01 §14.0).

## Open spec questions

See [Open Questions](Open-Questions) for 01 §14.18 O1–O7 and every chapter's list, and [Known Gaps](Known-Gaps) for contradictions.
