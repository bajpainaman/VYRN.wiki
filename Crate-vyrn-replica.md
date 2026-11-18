# vyrn-replica

> **In progress.** This page was written against `ea9674a`. PRs #44–#47 (merged 01:15–01:26 UTC) changed vyrn-bbo, vyrn-lane, vyrn-engine and vyrn-replica, and the update for them is not done yet. Statements about engine replay, replica wiring and lane routing may be out of date; the code at the pinned commit wins.

`crates/vyrn-replica` · layer 6 of [spec 11 §1.4](Spec-11-Build) · split: replay threads pinned, the rest not (11 §1.3)

## Purpose

11 §1.3 describes the replica process: it receives order frames on two paths, fetches data, runs the replay engine (Rust or Vx), computes state roots and votes. On main the crate holds the replica's **order core** (07 §7.2 core 3). The order core sits on `vyrn-log`'s decoder and adds the checks that a vote needs and that a stateless decoder cannot make. It also owns the two traits through which the replay engine and the epoch schedule will plug in.

## Spec sections it implements

- 07 §3.5–§3.7 (lane-state rules L1–L3, `HashRun`, `INV-REP-8` / `REP_E_HASHLAG`)
- 07 §3.10 and §6.4 item 1 (header rules), §6.4 items 2 and 5 (`OrderCore::verdict`)
- 07 §3.12 (step rules S1–S5, `INV-CUT-MONO`, faults)
- 11 §5.3 (the `ReplayEngine` trait), 08 (the `EpochView` trait)

## Main public types

| Type | Role |
|---|---|
| `OrderCore` | Takes frames of one tenure (`on_frame`), runs the hash-lag timer (`tick`), yields ready blocks (`take_ready`), answers `verdict` |
| `Fault`, `FaultKind` | A sequencer fault: `(epoch, tenure, stream, frame_seq)`, the first height that loses its vote, and the `REP_E_*` code |
| `FrameErr`, `HeaderErr` | Caller errors (such as `OutOfOrder`) and header rejects |
| `LaneState`, `LaneErr` | Per-lane state: decoded prefix, `SHED` ranges, FIFO waiting for `pkt_hash` |
| `check_step`, `StepErr` | Step half-record rules S1–S5 |
| `check_hashlag`, `REP_HASHLAG_MAX_NS` | The 1 ms hash-lag limit |
| `ReplayEngine` (trait) | 11 §5.3: `load_snapshot`, `replay_block`, `write_state` |
| `EpochView` (trait) | Epoch, book, `seq_key(sender)` and the `INV-FENCE` height |
| `BlockInputs`, `BlockOutputs`, `StateSnapshot`, `CanonicalStateWriter` | What an engine receives and returns |

## Status on main (a9f0d61)

**Implemented (partial)**

- The order core and its checks are implemented.
- Crate doc: "Data join, repair, the Simplex wiring, replay threads and snapshots are follow-ups (see the PR)."
- Crate doc: "Items 3 (payloads, `data_root`) and 4 (CHAIN tags) are not here yet, so this verdict is a precondition for a vote, not the whole rule."
- `ports.rs`: "`RustReplay` (over `vyrn-engine` in replay mode) and `VxReplay` (over [`crate::vx`]) will implement it. Neither exists yet". Nothing outside the crate's tests implements `ReplayEngine` or `EpochView`.
- [src/vx.rs](https://github.com/bajpainaman/VYRN/blob/a9f0d61041cf37f220dc3ac8e7b26969d22ea6e0/crates/vyrn-replica/src/vx.rs) is a 1-line placeholder, the only module that UNSAFE.toml allows to contain `unsafe`.
- The `vyrn-replica` binary is a stub: [src/main.rs](https://github.com/bajpainaman/VYRN/blob/a9f0d61041cf37f220dc3ac8e7b26969d22ea6e0/crates/vyrn-replica/src/main.rs) is `fn main() {}`.
- Tests: 3 `#[test]` in [tests/conformance.rs](https://github.com/bajpainaman/VYRN/blob/a9f0d61041cf37f220dc3ac8e7b26969d22ea6e0/crates/vyrn-replica/tests/conformance.rs). They run [tests/golden/vyrn_replica_vectors.txt](https://github.com/bajpainaman/VYRN/blob/a9f0d61041cf37f220dc3ac8e7b26969d22ea6e0/tests/golden/vyrn_replica_vectors.txt) and rebuild it with `vyrn-log`'s encoder.

## Depends on

| | Crates |
|---|---|
| Code (`Cargo.toml`) | `vyrn-types`, `vyrn-consensus`, `vyrn-log` (dev: `vyrn-crypto`) |
| 11 §1.4 | `vyrn-engine`, `vyrn-consensus`, `vyrn-epoch`, `libvyrn_vx_client` (Vx, C ABI) |

Missing: `vyrn-engine`, `vyrn-epoch` and `libvyrn_vx_client`. `Cargo.toml` says they sit "behind this crate's own traits, `ReplayEngine` and `EpochView` (src/ports.rs), until those crates land; the wiring is a listed follow-up."

## Links

- Code: [crates/vyrn-replica](https://github.com/bajpainaman/VYRN/tree/a9f0d61041cf37f220dc3ac8e7b26969d22ea6e0/crates/vyrn-replica)
- Spec: [Spec-07-Replication](Spec-07-Replication), [Spec-08-Epochs](Spec-08-Epochs), [Spec-11-Build](Spec-11-Build)
- Related: [Crate-vyrn-log](Crate-vyrn-log), [Crate-vyrn-consensus](Crate-vyrn-consensus), [Crate-vyrn-engine](Crate-vyrn-engine), [Vx-Oracle-and-Client](Vx-Oracle-and-Client), [Binary-vyrn-validator](Binary-vyrn-validator)
