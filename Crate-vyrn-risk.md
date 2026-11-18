# vyrn-risk

Path: `crates/engine/vyrn-risk` · Layer 1 ([11 §1.4](Spec-11-Build)) · Pinned: yes ([11 §1.3](Spec-11-Build))

## Purpose

`vyrn-risk` holds lane-local accounts: balances, reservations, order counts, rate limits, fees and positions. It runs the pre-trade checks of 10 §3 in the check order of 04 §3.3, the rate buckets, settlement on fill events, fees and the risk control ops. Every check returns a 01 §6.5 reject (`Reject`); settlement never rejects and returns a `Fault` only for an engine bug. The crate is `#![no_std]` and `#![forbid(unsafe_code)]`.

## Spec sections it implements

- 01 §12.1: reservations; 01 §6.5: reject reasons
- 10 §1.2: `AcctRisk` fields (not its cache-line layout)
- 10 §2.4: risk control ops; 10 §2.1 and §3.5: what risk reads of `BookSpec`
- 10 §3: pre-trade checks, in the order of 04 §3.3 (V10, M1–M8); 10 §3.9: priority-losing `Replace`
- 04 §9.1 and 10 §3.8: rate buckets (GCRA)
- 10 §4: settlement; 10 §4.3: order risk fields; 10 §4.5: settlement faults
- 10 §5: fees

## Main public types

| Type | Role |
|---|---|
| `Risk` | One check's context; `check_packet` (04 V10), `check_new` (M1–M8), `check_cancel`, `refund_shed_tokens` |
| `Settle` | Settlement context of one account in one book: `fill`, `taker_end`, `release`, `stp_out`, `reduce`, `shed` |
| `Accounts` | The accounts of one lane and their balances in one book, by dense slot |
| `AcctRisk` | One account in its lane (10 §1.2 fields) |
| `OrderRisk`, `NewOrder` | Risk fields of a lane order record; a `New` or the new leg of a priority-losing `Replace` |
| `BookSpec`, `Snapshot` | What risk reads of a book's spec and of the BBO snapshot |
| `Gcra` | One GCRA rate bucket |
| `Reject`, `Fault` | A check's reject; an engine fault in settlement |
| `ctl`, `fee` modules | Control ops (`credit`, `debit_free`, `set_limit`, `kill`, `set_fees`) and fee math (`notional`, `fee_cap`, `fill_fee`, …) |

## Status on main (a9f0d61)

**Implemented (partial).** Version 0.1.0 from the workspace; `publish = false`. The crate doc says: "The records keep 10 §1.2's fields but not its cache-line layout (`AcctRisk` is 128 B there); the layout belongs with the B-RSK1 benchmark. The v2 perps preview (10 §6) is out of scope." It also marks two spec gaps where the crate picked a rule:

- Empty-book band: "a spec gap: 10 §3.5 does not say what an empty book's band is" ([src/band.rs:30](https://github.com/bajpainaman/VYRN/blob/a9f0d61041cf37f220dc3ac8e7b26969d22ea6e0/crates/engine/vyrn-risk/src/band.rs#L30)).
- `set_limit` reject codes: "10 does not define these codes; a spec gap" ([src/ctl.rs:68](https://github.com/bajpainaman/VYRN/blob/a9f0d61041cf37f220dc3ac8e7b26969d22ea6e0/crates/engine/vyrn-risk/src/ctl.rs#L68)).

Tests: [tests/conformance.rs](https://github.com/bajpainaman/VYRN/blob/a9f0d61041cf37f220dc3ac8e7b26969d22ea6e0/crates/engine/vyrn-risk/tests/conformance.rs) (36 `#[test]`), [tests/conservation.rs](https://github.com/bajpainaman/VYRN/blob/a9f0d61041cf37f220dc3ac8e7b26969d22ea6e0/crates/engine/vyrn-risk/tests/conservation.rs) (3, proptest), and unit tests in `src/fee.rs` and `src/gcra.rs` (9). Total: 48 `#[test]` functions.

## Depends on

Workspace: `vyrn-types`. Dev: `proptest`. This matches 11 §1.4 (layer 1 → `vyrn-types`).

## Links

- Source: [crates/engine/vyrn-risk](https://github.com/bajpainaman/VYRN/tree/a9f0d61041cf37f220dc3ac8e7b26969d22ea6e0/crates/engine/vyrn-risk)
- Spec: [Spec-10-Accounts-Risk-MD](Spec-10-Accounts-Risk-MD), [Spec-04-Protocol](Spec-04-Protocol), [Spec-01-Conventions](Spec-01-Conventions)
- Related: [Crate-vyrn-lane](Crate-vyrn-lane), [Known-Gaps](Known-Gaps)
