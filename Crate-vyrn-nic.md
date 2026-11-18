# vyrn-nic

Path: `crates/vyrn-nic` · Layer 3 ([11 §1.4](Spec-11-Build)) · Pinned: yes ([11 §1.3](Spec-11-Build))

## Purpose

`vyrn-nic` holds the NIC backends behind `vyrn-wire`'s `RxRing`/`TxRing` traits, plus the platform calls in its `sys` module. It adds what the binary sees at start: `NicBackend`, which opens the ports and hands out queues. Every backend must meet the four rules of 06 §6.1, and `tests/conformance.rs` checks each backend built here. The engine never depends on this crate; the binary wires a backend in.

## Spec sections it implements

- 06 §6.1 (backend contract, four rules), §6.2 (fast-path frame: Ethernet II, IPv4, UDP, 42 header bytes)
- 06 §6.3 (512 RX/TX slots, ef_vi's ring size), §6.6 (`kernel_udp`), §6.7 (`sim`), §6.8 (latency classes), §6.9 (hash-then-forward steering)
- 06 §7.4–§7.5 (C shim build, `VYNS_ERR_LEN` messages), 06 §8 (port clocks for vyrn-timemon)
- 11 §4.1 (shim built with clang), 11 §10.1 (`[nic]` config section)

## Main public types

| Type | Role |
|---|---|
| `NicBackend` | One backend, picked once at start: `open`, `caps`, `rx_ring`, `tx_ring`, `port_clock` |
| `BackendKind` | `Efvi`, `DpdkMlx5`, `DpdkEna`, `AfXdp`, `Kernel`, `Sim` |
| `KernelUdp` | UDP sockets on Linux and macOS, for DEV, CI and tests; latency class E |
| `SimNic` | In-memory queues for `vyrn-sim` and benches; `rx_ts` is virtual time |
| `NicConfig`, `PortConfig`, `RxBind` | The `[nic]` config section, one port, one lane's receive binding |
| `Caps`, `Steering`, `LatencyClass` | Backend capabilities; `vyrn-seq` sequences only on class A, or C on AWS |
| `NicError`, `ShimMsg` | Cold-path failures; hot-path errors are counters |
| `ExtCounters` | Two counters `vyns_counters` has no field for |
| `PortClock` | PHC, `CLOCK_REALTIME`, or virtual time |

## Status on main (a9f0d61)

**Implemented (partial).** Version 0.1.0 from the workspace; `publish = false`. Only `kernel_udp` and `sim` are built. `BackendKind`'s doc: "This crate builds `Kernel` (`kernel_udp`) and `Sim`; the others need the C shim (Linux only) and are not built yet." The `shim` feature is off by default. The shim itself is a placeholder: [shim.c](https://github.com/bajpainaman/VYRN/blob/a9f0d61041cf37f220dc3ac8e7b26969d22ea6e0/c/vyrn-nic-shim/shim.c) (5 lines) holds only `vyns_abi_version`, and [shim.h](https://github.com/bajpainaman/VYRN/blob/a9f0d61041cf37f220dc3ac8e7b26969d22ea6e0/c/vyrn-nic-shim/shim.h) is 11 lines. `ffi` and `sys` are the only modules allowed `unsafe` (UNSAFE.toml).

Tests: [tests/backends.rs](https://github.com/bajpainaman/VYRN/blob/a9f0d61041cf37f220dc3ac8e7b26969d22ea6e0/crates/vyrn-nic/tests/backends.rs) (10 `#[test]`), [tests/conformance.rs](https://github.com/bajpainaman/VYRN/blob/a9f0d61041cf37f220dc3ac8e7b26969d22ea6e0/crates/vyrn-nic/tests/conformance.rs) (5), [tests/frame_vectors.rs](https://github.com/bajpainaman/VYRN/blob/a9f0d61041cf37f220dc3ac8e7b26969d22ea6e0/crates/vyrn-nic/tests/frame_vectors.rs) (1, with `frame_vectors.txt`), and unit tests in `src/frame.rs` and `src/lib.rs` (8). Total: 24 `#[test]` functions.

## Depends on

Workspace: `vyrn-types`, `vyrn-wire`. External: `libc`; build: `cc`. This matches 11 §1.4 (layer 3, `vyrn-nic (+ C shim) → vyrn-wire`).

## Links

- Source: [crates/vyrn-nic](https://github.com/bajpainaman/VYRN/tree/a9f0d61041cf37f220dc3ac8e7b26969d22ea6e0/crates/vyrn-nic)
- C shim: [c/vyrn-nic-shim](https://github.com/bajpainaman/VYRN/tree/a9f0d61041cf37f220dc3ac8e7b26969d22ea6e0/c/vyrn-nic-shim)
- Spec: [Spec-06-Platform](Spec-06-Platform), [Spec-11-Build](Spec-11-Build)
- Related: [Crate-vyrn-wire](Crate-vyrn-wire), [Building-Testing-Benchmarking](Building-Testing-Benchmarking), [Known-Gaps](Known-Gaps)
