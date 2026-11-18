# vyrn-engine

> **In progress.** This page was written against `ea9674a`. PRs #44–#47 (merged 01:15–01:26 UTC) changed vyrn-bbo, vyrn-lane, vyrn-engine and vyrn-replica, and the update for them is not done yet. Statements about engine replay, replica wiring and lane routing may be out of date; the code at the pinned commit wins.

Path: `crates/engine/vyrn-engine` · Layer 4 ([11 §1.4](Spec-11-Build)) · Pinned: yes ([11 §1.3](Spec-11-Build))

## Purpose

`vyrn-engine` joins lane, cut and BBO into one engine, in two modes: live and replay. It adds no matching rule: every decision is made by `vyrn-lane` or `vyrn-bbo`, and the engine plays the cores neither crate implements (the cut cores, the stream-core role, the snapshot fan-out). It owns `seal()`, the sealing allocator (`INV-NOALLOC`) and the core-role table. The mode is chosen by the call, not by a build flag (`C-ONEBIN`).

## Spec sections it implements

- 11 §1.3 (crate scope), §3.5 (sealing allocator), §3.1 (clock reads), §6.4 (single-threaded schedule)
- 05 §1.1, §4.1 (shared lines), §4.13 and §7.1 (half-cuts, `INV-CUT-MONO`), §4.14 (snapshot), §4.15 (`LaneCut`, `INV-FRAME-FIRST`), §8.10 (responses), §10 (replay; rows 1–3 and 6), §14.3 (faults)
- 01 §11.6 (live and replay modes), §6.6 (order stream)

## Main public types

| Type | Role |
|---|---|
| `Engine` | One box; `ingest`, `step`, `poll_lanes`, `run` (live) and `replay` |
| `Shared` | Every line and ring of one box, built before `seal()` |
| `Sink` | Where outputs go: lane responses, TX packets, order-stream records |
| `Rec`, `OwnedRec` | One order-stream element as emitted; owned form for replay |
| `Payloads` | Packet bytes by record, for replay |
| `Diverged`, `Why` | Replay stopped at a record: `Mismatch`, `NoPayload`, `SourceTooOld`, `BadRecord`, `NoStep`, `Fault` |
| `Fault` | Engine fault; the caller fail-stops the sequencer or replica |
| `alloc::SealingAlloc`, `seal`, `seal_counting` | The global allocator; per-thread seal; counting form for tests and `vyrn-sim` |
| `role::Role` | One core's role (including `PoolLane`, `Spare`) |

## Status on main (a9f0d61)

**Implemented (partial).** Version 0.1.0 from the workspace; `publish = false`. The crate doc's "Scope of this version (each is a PR follow-up)":

- "Live mode is the single-threaded schedule of 11 §6.4 (`vyrn-sim` order)." Pinned threads belong to the binary.
- Replay re-derives each step's cut and source and checks them against the log. "Spec 05 §10 rows 4, 5 and 7 (take `StepRecord.cut`, `src` and kind from the log, route iff a `StepRecord` names the op) need a `vyrn-bbo` step-replay entry point and a forced-route input in `vyrn-lane`. Until then, replay reproduces only logs that this engine's own schedule produced."
- "Pooled lanes (`AcctTake`), auction control steps, and the `Sim` visibility backend in tests."

`alloc` is the only module allowed `unsafe` (UNSAFE.toml). Tests: [tests/engine.rs](https://github.com/bajpainaman/VYRN/blob/a9f0d61041cf37f220dc3ac8e7b26969d22ea6e0/crates/engine/vyrn-engine/tests/engine.rs) (8 `#[test]`) and [tests/alloc.rs](https://github.com/bajpainaman/VYRN/blob/a9f0d61041cf37f220dc3ac8e7b26969d22ea6e0/crates/engine/vyrn-engine/tests/alloc.rs) (2), with `tests/harness/mod.rs`. Total: 10 `#[test]` functions.

## Depends on

Workspace: `vyrn-types`, `vyrn-lane`, `vyrn-bbo`, `vyrn-cut`, `vyrn-wire`; dev: `vyrn-risk`. This matches 11 §1.4 (layer 4, `vyrn-engine → vyrn-lane, vyrn-bbo, vyrn-cut, vyrn-wire`). It does not depend on `vyrn-nic`, as the graph requires.

## Links

- Source: [crates/engine/vyrn-engine](https://github.com/bajpainaman/VYRN/tree/a9f0d61041cf37f220dc3ac8e7b26969d22ea6e0/crates/engine/vyrn-engine)
- Spec: [Spec-05-Engine](Spec-05-Engine), [Spec-11-Build](Spec-11-Build), [Spec-01-Conventions](Spec-01-Conventions)
- Related: [Crate-vyrn-replica](Crate-vyrn-replica), [Binary-vyrn-seq](Binary-vyrn-seq), [Crate-vyrn-sim](Crate-vyrn-sim), [Known-Gaps](Known-Gaps)
