# vyrn-replica

`crates/vyrn-replica` · layer 6 of [spec 11 §1.4](Spec-11-Build) · split: replay threads pinned, the rest not (11 §1.3)

## Purpose

11 §1.3 describes the replica process: it receives order frames on two paths, fetches data, runs the replay engine (Rust or Vx), computes state roots and votes. On main the crate holds the replica's **order core** (07 §7.2 core 3), the data join and the epoch hand-off state. The order core sits on `vyrn-log`'s decoder and adds the checks that a vote needs and that a stateless decoder cannot make. It also owns the two traits through which the replay engine and the epoch schedule will plug in.

## Spec sections it implements

- 07 §3.5–§3.7 (lane-state rules L1–L3, `HashRun`, `INV-REP-8` / `REP_E_HASHLAG`)
- 07 §3.10 and §6.4 item 1 (header rules), §6.4 items 2 and 5 (`OrderCore::verdict`)
- 07 §3.12 (step rules S1–S5, `INV-CUT-MONO`, faults)
- 07 §5.4 and §6.4 item 3 (data join, `data_root`)
- 11 §5.3 (the `ReplayEngine` trait), 08 (the `EpochView` trait, implemented by `ActiveEpoch`)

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
| `DataJoin` | Joins payloads to PacketRecords by `(session, pkt_seq)`, checks `pkt_hash` and `data_root` (07 §5.4, §6.4 item 3); is `vyrn_engine::Payloads` |
| `ActiveEpoch` | `EpochView` over `vyrn_epoch::Activation`; builds the epoch's `vyrn_consensus` voter config |
| `ReplicaLocal`, `EpochJournal` | This replica's `vyrn_epoch::LocalView`; makes `SignOnce` admissions and `armed(e+1)` durable before use |
| `BlockInputs`, `BlockOutputs`, `StateSnapshot`, `CanonicalStateWriter` | What an engine receives and returns |

## Status on main (a9f0d61)

**Implemented (partial).** PR #38 added the order core; PR #46 added the epoch and data wiring.

- Crate doc: "Repair, the Simplex runtime, replay threads and snapshots are follow-ups."
- Crate doc: "`ReplayEngine` has no Rust implementation yet." `ports.rs` explains why: `vyrn_engine::Engine::replay` takes the engine's own journal and compares fields that 07's wire `StepRecord` does not carry (`n_tx`, `n_fills`, `fill_lanes`, `flags`, band), and 07 fixes no interleaving of one block's packet records and steps, so `BlockInputs` cannot be turned into the engine's input. A spec gap.
- The verdict covers 07 §6.4 items 1, 2, 3 and 5; item 4 (CHAIN tags) is not here.
- [src/vx.rs](https://github.com/bajpainaman/VYRN/blob/a9f0d61041cf37f220dc3ac8e7b26969d22ea6e0/crates/vyrn-replica/src/vx.rs) is a 1-line placeholder, the only module that UNSAFE.toml allows to contain `unsafe`. No `libvyrn_vx_client` binding.
- The `vyrn-replica` binary is a stub: [src/main.rs](https://github.com/bajpainaman/VYRN/blob/a9f0d61041cf37f220dc3ac8e7b26969d22ea6e0/crates/vyrn-replica/src/main.rs) is `fn main() {}`.
- Tests: 8 `#[test]` in [tests/conformance.rs](https://github.com/bajpainaman/VYRN/blob/a9f0d61041cf37f220dc3ac8e7b26969d22ea6e0/crates/vyrn-replica/tests/conformance.rs) (runs [tests/golden/vyrn_replica_vectors.txt](https://github.com/bajpainaman/VYRN/blob/a9f0d61041cf37f220dc3ac8e7b26969d22ea6e0/tests/golden/vyrn_replica_vectors.txt)) and [tests/wiring.rs](https://github.com/bajpainaman/VYRN/blob/a9f0d61041cf37f220dc3ac8e7b26969d22ea6e0/crates/vyrn-replica/tests/wiring.rs).

## Depends on

| | Crates |
|---|---|
| Code (`Cargo.toml`) | `vyrn-types`, `vyrn-crypto`, `vyrn-engine`, `vyrn-epoch`, `vyrn-wire`, `vyrn-consensus`, `vyrn-log` |
| 11 §1.4 | `vyrn-engine`, `vyrn-consensus`, `vyrn-epoch`, `libvyrn_vx_client` (Vx, C ABI) |

Only `libvyrn_vx_client` is missing; it does not exist yet ([Vx oracle and client](Vx-Oracle-and-Client)).

## Links

- Code: [crates/vyrn-replica](https://github.com/bajpainaman/VYRN/tree/a9f0d61041cf37f220dc3ac8e7b26969d22ea6e0/crates/vyrn-replica)
- Spec: [Spec-07-Replication](Spec-07-Replication), [Spec-08-Epochs](Spec-08-Epochs), [Spec-11-Build](Spec-11-Build)
- Related: [Crate-vyrn-log](Crate-vyrn-log), [Crate-vyrn-consensus](Crate-vyrn-consensus), [Crate-vyrn-engine](Crate-vyrn-engine), [Vx-Oracle-and-Client](Vx-Oracle-and-Client), [Binary-vyrn-validator](Binary-vyrn-validator)
