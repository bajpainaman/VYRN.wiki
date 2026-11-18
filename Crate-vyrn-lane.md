# vyrn-lane

Path: `crates/engine/vyrn-lane` · Layer 3 ([11 §1.4](Spec-11-Build)) · Pinned: yes ([11 §1.3](Spec-11-Build))

## Purpose

`vyrn-lane` implements one lane: a single-writer state machine over one inbound packet stream. It runs admission, sessions, the MAC check, the sequence check, risk, the two passes of 01 §14.2 (classify and forward, then apply joins and cancels), and owns the lane FIFO arena. It talks to the BBO core only through rings and never decides a fill. Every output is a function of the packet stream, the fill-event stream and the logged boundary positions; nothing reads a clock except `admit`.

## Spec sections it implements

- 05 §3 (lane state machine), §3.3 and §6.2 (lane counter), §4.5–§4.6 (arena, `Segment16`), §4.12 (forward and fill rings), §6.3 (packet pipeline V1–V10), §6.8 (deadline admission), §7.4 (fill events), §8.10 (responses)
- 01 §14.1 (`BUSY`), §14.2 (two passes), §14.17.1 (`DEADLINE_GUARD_NS` = 20 ns, a budget)
- 01 §6.4 (`PacketRecord`), 04 §3.1 and §4.3 (packet checks, session states)
- `INV-ACK-AFTER-CUT`, `INV-FRAME-FIRST`, `INV-LANE-NOMATCH`, `INV-DET`

## Main public types

| Type | Role |
|---|---|
| `Lane` | One lane; `NA` is the number of lane-local accounts |
| `Config`, `Ports` | Book and lane parameters fixed at epoch start; the lane's ends of its rings and lines |
| `RxIn`, `Rx` | A received packet (bytes, `rx_ts`, `PktHash`); what happened to it |
| `Arena`, `ArenaWriter`, `ArenaView` | The lane's shared arenas, its one writer, and a reader (BBO core, cut core) |
| `LaneBook` | The arenas of all lanes, as the BBO core's `BookSource` |
| `Gate`, `RespPkt`, `LogRec` | When a response may leave; one response packet; an order-stream record the lane produced |
| `Class`, `PathTable`, `DEADLINE_GUARD_NS` | Deadline admission: packet class and `predicted_path_ns` per class |
| `SessState`, `SessionSpec` | Session states of 04 §4.3; what the control path installs at session open |

## Status on main (a9f0d61)

**Implemented (partial).** Version 0.1.0 from the workspace; `publish = false`. The crate doc fixes four rules the spec leaves open (F `fwd_pend`, G boundary gate, B batch takers, R cancel of a replace) and pins them in `tests/`. Missing pieces the crate names:

- No loom model: "Adding it here is a PR follow-up" ([src/lib.rs:59](https://github.com/bajpainaman/VYRN/blob/a9f0d61041cf37f220dc3ac8e7b26969d22ea6e0/crates/engine/vyrn-lane/src/lib.rs#L59)). The arena protocol is checked by Miri on `arena_tests` and by lane–BBO conformance tests.
- Slot and segment reuse, V3 source-address check, the resend path, 04 §6.7, auction remainders, the 05 §4.6 window: each marked "follow-up" in `src/` (see [Known-Gaps](Known-Gaps)).
- Pooled lanes: the lane carries a pool-wide account index (rule P), but the engine does not run pooled lanes or `AcctTake` yet ([vyrn-engine](Crate-vyrn-engine)).

`arena` is the only module allowed `unsafe` (UNSAFE.toml). Tests: [tests/lane.rs](https://github.com/bajpainaman/VYRN/blob/a9f0d61041cf37f220dc3ac8e7b26969d22ea6e0/crates/engine/vyrn-lane/tests/lane.rs) (17 `#[test]`) with `tests/harness/mod.rs`, plus `src/arena_tests.rs` (5) and `src/layout.rs` (3). Total: 25 `#[test]` functions.

### Since PR #45

- `Lane::replay_packet` forwards exactly the ops it is given, with the route the live lane classified them with (05 §10 row 7), and never reads the snapshot to route. The crate notes the route is not the step's kind and "the 05 §10 log does not carry it yet: a spec follow-up."
- Rules added to the crate contract: **D** (reduce of a replaced version), **P** (`acct_ix` is the pool-wide index on a pooled lane, 05 §6.9), **Y** (replay routing); a per-session `CancelAll` walks the replace chain.
- Golden lane streams: [tests/golden/lane](https://github.com/bajpainaman/VYRN/tree/a9f0d61041cf37f220dc3ac8e7b26969d22ea6e0/tests/golden/lane), run by `tests/golden.rs`. 36 `#[test]` functions in total.

## Depends on

Workspace: `vyrn-types`, `vyrn-wire`, `vyrn-cut`, `vyrn-risk`, `vyrn-bbo`. This matches 11 §1.4 (layer 3, `vyrn-lane → vyrn-wire, vyrn-cut, vyrn-risk, vyrn-bbo`).

## Links

- Source: [crates/engine/vyrn-lane](https://github.com/bajpainaman/VYRN/tree/a9f0d61041cf37f220dc3ac8e7b26969d22ea6e0/crates/engine/vyrn-lane)
- Spec: [Spec-05-Engine](Spec-05-Engine), [Spec-01-Conventions](Spec-01-Conventions), [Spec-04-Protocol](Spec-04-Protocol)
- Related: [Crate-vyrn-bbo](Crate-vyrn-bbo), [Crate-vyrn-risk](Crate-vyrn-risk), [Crate-vyrn-cut](Crate-vyrn-cut), [Crate-vyrn-engine](Crate-vyrn-engine)
