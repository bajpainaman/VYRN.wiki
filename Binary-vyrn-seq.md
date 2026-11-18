# vyrn-seq

`bin/vyrn-seq` · binary-only package ([spec 11 §1.3](Spec-11-Build)) · the sequencer, and the warm standby in F2

> **Stub.** On main (a9f0d61), `main` is empty. The binary links its crates and does nothing.

## Purpose

The sequencer binary. 11 §1.3 says a binary-only package "holds `main.rs` and the config wiring, and nothing else. All logic stays in the named crates, where it is tested." The warm standby `vyrn-seq` in F2 is the same binary. Failover promotes the standby and never a voting replica (01 §14.4).

## What 11 §1.3 says it links

- `vyrn-engine` (live mode)
- `vyrn-nic`
- `vyrn-log`
- `vyrn-consensus`, as a proposer only: it never votes (01 §14.4)
- `vyrn-epoch`

## Status on main (a9f0d61)

**Stub**

[src/main.rs](https://github.com/bajpainaman/VYRN/blob/a9f0d61041cf37f220dc3ac8e7b26969d22ea6e0/bin/vyrn-seq/src/main.rs), in full:

```rust
//! The sequencer binary: main.rs and config wiring only.
#![forbid(unsafe_code)]

use vyrn_consensus as _;
use vyrn_engine as _;
use vyrn_epoch as _;
use vyrn_log as _;
use vyrn_nic as _;

fn main() {}
```

- There is no config wiring, no core-role setup, no `seal()` call and no proposer.
- `Cargo.toml` also declares `clap`, `serde`, `toml` and `tracing-subscriber`, which nothing uses yet.
- Tests: none.

## Depends on

| | Crates |
|---|---|
| Code (`Cargo.toml`) | `vyrn-engine`, `vyrn-nic`, `vyrn-log`, `vyrn-consensus`, `vyrn-epoch` |
| 11 §1.3 | `vyrn-engine` (live), `vyrn-nic`, `vyrn-log`, `vyrn-consensus` (proposer), `vyrn-epoch` |

The dependency list matches. Nothing in `main` uses the crates yet.

## Links

- Code: [bin/vyrn-seq](https://github.com/bajpainaman/VYRN/tree/a9f0d61041cf37f220dc3ac8e7b26969d22ea6e0/bin/vyrn-seq)
- Spec: [Spec-11-Build](Spec-11-Build), [Spec-01-Conventions](Spec-01-Conventions), [Spec-03-Architecture](Spec-03-Architecture), [Spec-06-Platform](Spec-06-Platform)
- Related: [Crate-vyrn-engine](Crate-vyrn-engine), [Crate-vyrn-nic](Crate-vyrn-nic), [Crate-vyrn-log](Crate-vyrn-log), [Crate-vyrn-consensus](Crate-vyrn-consensus), [Crate-vyrn-epoch](Crate-vyrn-epoch), [Known-Gaps](Known-Gaps)
