# Spec 00: Index

Source: [spec/00-index.md](https://github.com/bajpainaman/VYRN/blob/a9f0d61041cf37f220dc3ac8e7b26969d22ea6e0/spec/00-index.md) at commit a9f0d61. The file is the source of truth; this page is a summary.

## What the chapter decides

00-index is the entry page of the specification, labeled draft 0.2, 2026-11-13. It states the five requirements VYRN must meet at the same time, the four hard constraints on every chapter, the reading order, the master diagram, the three kinds of number, and the draft 0.2 changelog.

## The requirements

- A fill at most **1 µs** after the order's first bit reaches the exchange NIC.
- **1B inbound messages per second on one book.**
- BFT finality within **10 ms**.
- A book that **moves between continents every 8 hours**.
- An optional **on-chain mode** with 5 validator operators.

## Hard constraints

| ID | Short form |
|---|---|
| `C-UNIX` | Every process runs on Unix. Production roles run on Linux; macOS is for development, tests and the reference book. |
| `C-NOCHIP` | No FPGA, purpose-built ASIC, P4 switch, SmartNIC/DPU logic or GPU on any path. |
| `C-COTS` | Only commercially available parts (x86-64 or aarch64 CPUs, off-the-shelf ASIC NICs, merchant switches with PTP, NVMe). |
| `C-ONEBIN` | The same binaries run on bare metal, AWS and a consumer box; configuration selects the NIC backend and core map. |

## Status of numbers

Every number is a **budget** (a target that a benchmark in 11 checks), **measured** (a benchmark result with its ID) or **vendor** (a published vendor figure). The file says "Draft 0.1 has none" for measured numbers, and 11 §0 says "Draft 0.2 has no measured numbers". This wiki reports no measured numbers.

## Other content

- **Reading order:** a table of chapters 00–14. Chapters 12–14 are draft 0.3.
- **Draft 0.3 rulings** (01 §14.19): the ingress scope of the 1 µs contract, the two ways a fill can be undone, and DAV-1 to DAV-4.
- **Master diagram:** reproduced on [Architecture](Architecture).
- **Draft 0.2 changelog:** a short list of the 01 §14 decisions, and the "Requests to 01" that are already resolved (`N_LANES_REF` = 49, `BBO_CROSS_NS` = 15, and others).

## Notes

The line counts in the reading-order table are out of date: for example, it lists 01 at 607 lines, while the file has 691 at a9f0d61. See [Known Gaps](Known-Gaps).
