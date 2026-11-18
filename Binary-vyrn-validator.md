# vyrn-validator

`bin/vyrn-validator` · binary-only package ([spec 11 §1.3](Spec-11-Build)) · the CHAIN-mode validator

> **Stub.** On main (a9f0d61), `main` is empty. The binary links `vyrn-replica` and `vyrn-chain` and does nothing.

## Purpose

The validator binary of CHAIN mode. 11 §1.3 says it links "everything in `vyrn-replica`, plus `vyrn-chain`". Per 11 §5.1, the Vx client library `libvyrn_vx_client` is linked into `vyrn-replica` and `vyrn-validator`. Config key `engine.client = "rust" | "vx"` picks the replay engine (11 §5.3). In CHAIN mode the 5 validator boxes vote, 3 Rust and 2 Vx (01 §14.4).

## What 11 §1.3 and §5.1 say it links

- `vyrn-engine` (replay), `vyrn-log`, `vyrn-consensus`, `vyrn-epoch`, `libvyrn_vx_client` (all of `vyrn-replica`)
- `vyrn-chain`

## Status on main (a9f0d61)

**Stub**

[src/main.rs](https://github.com/bajpainaman/VYRN/blob/a9f0d61041cf37f220dc3ac8e7b26969d22ea6e0/bin/vyrn-validator/src/main.rs), in full:

```rust
//! The validator binary: vyrn-replica plus vyrn-chain.
#![forbid(unsafe_code)]

use vyrn_chain as _;
use vyrn_replica as _;

fn main() {}
```

- The crates behind it are partial too. `vyrn-replica` has its order core, but no replay engine, Simplex wiring or Vx binding. `vyrn-chain` has the bridge codec and SMT, but no session open, TESLA or `StateCommit`. See their pages.
- `libvyrn_vx_client` does not exist: `vx/vyrn-vx-client` holds only `.gitkeep`.
- Tests: none.

## Depends on

| | Crates |
|---|---|
| Code (`Cargo.toml`) | `vyrn-replica`, `vyrn-chain`, `clap` |
| 11 §1.3 | everything in `vyrn-replica`, plus `vyrn-chain` |

The direct dependencies match. What arrives through `vyrn-replica` falls short: today that crate depends only on `vyrn-types`, `vyrn-consensus` and `vyrn-log`.

## Links

- Code: [bin/vyrn-validator](https://github.com/bajpainaman/VYRN/tree/a9f0d61041cf37f220dc3ac8e7b26969d22ea6e0/bin/vyrn-validator)
- Spec: [Spec-11-Build](Spec-11-Build), [Spec-09-Chain](Spec-09-Chain), [Spec-07-Replication](Spec-07-Replication), [Spec-01-Conventions](Spec-01-Conventions)
- Related: [Crate-vyrn-replica](Crate-vyrn-replica), [Crate-vyrn-chain](Crate-vyrn-chain), [Vx-Oracle-and-Client](Vx-Oracle-and-Client), [Known-Gaps](Known-Gaps)
