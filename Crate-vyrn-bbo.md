# vyrn-bbo

Path: `crates/engine/vyrn-bbo` · Layer 2 ([11 §1.4](Spec-11-Build)) · Pinned: yes ([11 §1.3](Spec-11-Build))

## Purpose

`vyrn-bbo` is the BBO core: one per book (core 2), the only writer of every output it publishes (`INV-WRITER`). It runs the steps of 01 §14.10 and 05 §8.1, the deadline test on forwarded ops, the merge of lane FIFO heads by `(prio_ts, rank_e(lane))`, the filled-quantity array, snapshot publication, and the opening-auction uncross. Every decision is a function of the half-cuts, the ring entries, the lanes' write-once arena fields and its own state, except the deadline test, whose result is logged as a `Shed` step. Each step's cut, source and kind are in its `StepEntry`, so replay never repeats a choice.

## Spec sections it implements

- 01 §14.10 (step kinds), §14.1 (deadline test, `Shed`), §12.2 (never writes lane-owned lines)
- 05 §2.3–§2.5 and §8.5 (the rejects and outcomes it decides), §3.2 (`PrioKey`)
- 05 §4.1 and §8.8 (control ring, uncross), §4.3–§4.9 (lane arenas), §4.12–§4.15 (rings, snapshot, floor, step log)
- 05 §5.1–§5.4 (visibility and merged level FIFO), §8.2–§8.6 (loop, `finish_step`, `Rescan`), §10 (replay)
- 08: opening-auction uncross

## Main public types

| Type | Role |
|---|---|
| `Bbo`, `Config` | The BBO core of one book; book parameters fixed at epoch start |
| `BookSource` | What the BBO core reads from the lanes (implemented by `vyrn-lane`'s `LaneBook`, and by `mem` for tests) |
| `FwdEntry`, `FwdDep` | One forwarded op and its dependency lines (lane → BBO) |
| `FillEvent` | 32-byte fill event (BBO → lane), `step` written last |
| `StepEntry`, `CutDelta` | Step-log header and changed cut entries (BBO → stream and fill TX cores) |
| `TxEntry`, `Record` | Response header and records (BBO → fill TX core) |
| `ControlCmd`, `ControlRing` | Phase, Band, Uncross, Seal commands from the control role |
| `Cut`, `step_cut` | One cut over all lanes and its computation |
| `PrioKey`, `Segment16` | Priority key; 16 queue positions of one lane FIFO at one `(side, tick)` |
| `Poll` | Result of one `Bbo::poll` (including `Stalled` on a full ring) |

## Status on main (a9f0d61)

**Implemented (partial).** Version 0.1.0 from the workspace; `publish = false`. `book.rs` is the reference form; "The mask fast path, the head cache, the loser tree and the AVX-512 segment pass of 05 §5.4 and §8.5 are optimizations of the same order and must give the same makers (spec follow-up F7 in the PR)". The source names spec follow-ups F1, F2, F3, F4, F7, F8 and F10 (listed on [Known-Gaps](Known-Gaps)); for example "Spec follow-up F4: a dependency Join is not matched on entry (05 §8.5)". `ENG_STEP_FILLS` = 8 is a budget from 05; STP removals count toward it (F3).

Tests: [tests/steps.rs](https://github.com/bajpainaman/VYRN/blob/a9f0d61041cf37f220dc3ac8e7b26969d22ea6e0/crates/engine/vyrn-bbo/tests/steps.rs) (17 `#[test]`) and [tests/golden.rs](https://github.com/bajpainaman/VYRN/blob/a9f0d61041cf37f220dc3ac8e7b26969d22ea6e0/crates/engine/vyrn-bbo/tests/golden.rs) (7), with `tests/harness/mod.rs` and [vectors/codec.txt](https://github.com/bajpainaman/VYRN/blob/a9f0d61041cf37f220dc3ac8e7b26969d22ea6e0/crates/engine/vyrn-bbo/vectors/codec.txt). Total: 24 `#[test]` functions. The crate is `#![forbid(unsafe_code)]`.

### Since PR #44

- `Bbo::replay_step` replays one logged step (05 §10 rows 4–5): cut, source, kind (including `Shed` and `CONT`) and `Rescan` band come from the record, not from the core's own choice, and no clock is read. A record that cannot be the next step returns `Diverge` (for example `Diverge::Cut` when the cut is below the previous one) and the core faults.
- `NeverLate` is never late (a wrap fix). New tests: `tests/replay.rs`, `tests/golden.rs`; 31 `#[test]` functions in total.

## Depends on

Workspace: `vyrn-types`, `vyrn-cut`. This matches 11 §1.4 (layer 2, `vyrn-bbo → vyrn-cut`).

## Links

- Source: [crates/engine/vyrn-bbo](https://github.com/bajpainaman/VYRN/tree/a9f0d61041cf37f220dc3ac8e7b26969d22ea6e0/crates/engine/vyrn-bbo)
- Spec: [Spec-05-Engine](Spec-05-Engine), [Spec-01-Conventions](Spec-01-Conventions), [Spec-08-Epochs](Spec-08-Epochs)
- Related: [Crate-vyrn-lane](Crate-vyrn-lane), [Crate-vyrn-cut](Crate-vyrn-cut), [Crate-vyrn-engine](Crate-vyrn-engine)
