# vyrn-epoch

`crates/vyrn-epoch` · layer 5 of [spec 11 §1.4](Spec-11-Build) · not pinned (11 §1.3)

## Purpose

Epochs. The crate decides **when** a book moves between homes and **what proves** that it moved. It takes logged records and certificates in, and hands out verdicts and the next epoch's `Membership`. Every function is a pure function of its inputs, so the sequencer, every replica, every client and an auditor compute the same answers (`INV-DET`). It never matches, never touches a NIC and never runs consensus.

## Spec sections it implements

- 08 §2.1–§2.5 (schedule, `EpoConfig`, `EpochNotice`, holds, skips, overrides) and 09 §2
- 08 §2.6 (readiness and the go/no-go)
- 08 §5 (the `HandoffRecord`, its signature and certificate; §5.4 verification)
- 08 §8.2 F1, F4 (`INV-FENCE`)
- 08 §9 and 07 §13.1 (membership hand-off); 08 §9.5 and 09 §6.7 (bridge signer table)

## Main public types

| Type | Role |
|---|---|
| `Timetable`, `Boundary`, `ScheduleRecord`, `EpoConfig` | The schedule: slots, `home(e)`, T, holds, skips, overrides; next-epoch config |
| `Notifier`, `EpochNotice` | When a lane sends `EpochNotice`, as a pure function of logged `rx_ts` |
| `EpoReady`, `ReadyPool`, `EpoGo`, `EpoHold` | Readiness and the go/no-go decision |
| `HandoffCert`, `CertBuilder`, `HandoffSig`, `SignOnce` | The handoff certificate, built from at most one signature per voter per (book, e) |
| `accept_cert`, `LocalView`, `HandoffErr`, `Action` | Checks 1–5 at the new home; the first failure decides |
| `Fence`, `check_next_vote` | `INV-FENCE` from the moment Q signatures on one record are held |
| `BridgeSignerTable`, `BridgeSigners` | Rotation number → bridge and guardian keys (CHAIN) |
| `Membership`, `Activation` | The hand-off of the next `vyrn_consensus::Committee` |
| `Domain` | `genesis_hash ‖ mode` prefix of every signed body (08 §5.2) |

## Status on main (a9f0d61)

**Implemented (partial)**

- Schedule, notices, go/no-go, handoff certificate, fencing, bridge signer table and membership hand-off are implemented. The vectors are [vectors/handoff.txt](https://github.com/bajpainaman/VYRN/blob/a9f0d61041cf37f220dc3ac8e7b26969d22ea6e0/crates/vyrn-epoch/vectors/handoff.txt) and [vectors/schedule.txt](https://github.com/bajpainaman/VYRN/blob/a9f0d61041cf37f220dc3ac8e7b26969d22ea6e0/crates/vyrn-epoch/vectors/schedule.txt). `VYRN_BLESS=1` rewrites them.
- Crate doc, "Not in this crate yet": "The opening auction (08 §7), the role state machines (§4) and the tail stream (§5.5) are follow-ups."
- The code marks spec gaps "Spec gap" where it uses them. One example: the one-byte `mode` encoding in `Domain::prefix`, labeled [Guessing].
- 11 §1.3 also gives this crate "the auction phase control (when to collect, when to uncross)". That depends on the opening auction, which is not here yet.
- Tests: 31 `#[test]`, all in `src/`: `schedule.rs` 6, `ready.rs` 5, `handoff.rs` 5, `membership.rs` 4, `notice.rs` 4, `bridge.rs` 3, `conformance.rs` 2, `fence.rs` 2.

## Depends on

| | Crates |
|---|---|
| Code (`Cargo.toml`) | `vyrn-types`, `vyrn-consensus`, `vyrn-crypto` |
| 11 §1.4 | `vyrn-consensus` |

These match.

## Links

- Code: [crates/vyrn-epoch](https://github.com/bajpainaman/VYRN/tree/a9f0d61041cf37f220dc3ac8e7b26969d22ea6e0/crates/vyrn-epoch)
- Spec: [Spec-08-Epochs](Spec-08-Epochs), [Spec-09-Chain](Spec-09-Chain), [Spec-07-Replication](Spec-07-Replication), [Spec-11-Build](Spec-11-Build)
- Related: [Crate-vyrn-consensus](Crate-vyrn-consensus), [Crate-vyrn-chain](Crate-vyrn-chain), [Crate-vyrn-bbo](Crate-vyrn-bbo)
