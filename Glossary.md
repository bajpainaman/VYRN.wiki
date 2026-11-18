# Glossary

Drawn from [spec/01-conventions.md](https://github.com/bajpainaman/VYRN/blob/a9f0d61041cf37f220dc3ac8e7b26969d22ea6e0/spec/01-conventions.md) §1 (words), with a few names from §3, §7 and §14. 01 is the source of truth.

## Words (01 §1)

| Term | Meaning |
|---|---|
| **book** | One instrument's central limit order book with price-time priority. One book runs on exactly one sequencer box at a time. |
| **home** | The region whose facilities run the active book: `TYO`, `LDN` or `NYC`. |
| **epoch** | One 8-hour period in which one home is active, numbered by `Epoch` (u32). |
| **facility** | One data center in a home's metro: `F1…Fn` (n = 4 in base mode, 5 in chain mode). |
| **sequencer** | The box (process `vyrn-seq`) that receives orders, matches them and sends fills. Exactly one per book per epoch. |
| **replica** | A box (process `vyrn-replica`) that replays the order stream with the same engine and votes in consensus. In chain mode a replica is a **validator** (`vyrn-validator`). |
| **lane** | A pinned core in the sequencer that owns a fixed shard of accounts: their sessions, risk and resting orders. Identified by `LaneId`. |
| **lane FIFO** | A lane's own queue of its own resting orders at one price level, on one side. |
| **level FIFO** | The book's queue at a price level: the merge of all lane FIFOs at that level, ordered by (rx timestamp, lane id). Never stored; the BBO core computes it as it consumes. |
| **cut** | A vector with one `LaneSeq` per lane. Lane ops at or below the cut are ordered before a step, later ops after it. |
| **cut core** | The pinned core that reads lane counters and publishes cuts. There are two (01 §14.3). |
| **BBO core** | The pinned core that executes every step. The only writer of fills and of the BBO. |
| **step** | One atomic action of the BBO core, identified by `StepId`. Every step logs the cut it used. |
| **join** | A passive order priced at or behind its lane's BBO snapshot on its own side. Stays in its lane. |
| **improve** | A passive order priced strictly inside the spread of its lane's snapshot. Goes to the BBO core. |
| **cross** | An order priced at or through the opposite side of its lane's snapshot. Goes to the BBO core. |
| **depletion** | A step in which the best level on one side is empty, so the BBO core rescans for the new best level. |
| **rescan** | A step in which the BBO core scans lane FIFOs over a price range: the slow path of the crossing lemma (05). |
| **snapshot** | A versioned BBO `(bid, ask, version)` that the BBO core publishes. Lanes classify orders against it. |
| **order stream** | The sequencer's ordering records: per-packet and per-step records. It has no client payloads. |
| **data** | The client payloads (packets), stored by hash. |
| **block** | 1 ms of order stream with a header. The unit of consensus. |
| **certificate** | Signatures from a quorum of replicas over a block header or a handoff record. |
| **data tier** | The `vyrn-data` processes that receive the client's copy of each packet and fan it out to replicas. |
| **mode** | `BASE` (off-chain, n = 4) or `CHAIN` (on-chain, n = 5). Same binaries; the mode is configuration. |

## Other names used on this wiki

| Term | Meaning | Source |
|---|---|---|
| `BUSY` | Reject reason 24: the explicit answer when a packet cannot be answered within 1 µs. | 01 §14.1, §14.10 |
| deadline admission | The lane and BBO tests that shed a packet or op whose predicted path would miss `LAT_MAX_NS`; the decision is logged. | 01 §14.1 |
| dedicated / pooled lane | A lane that serves one firm, or one of the 7 cores of a CCD that share small clients. | 01 §14.15 |
| `AcctTake` | The record that logs a pool core taking an account token, so replay knows the order. | 01 §14.17 item 4 |
| `Segment16` | A lane FIFO block of 16 order slots with an active mask. | 01 §14.13 item 1 |
| frame gate | A response leaves only after the records it depends on are on both replication paths. | 01 §14.5, §14.16 |
| `FIN_GATE_BLOCKS` | 8: the sequencer never runs more than 8 blocks ahead of finality. | 01 §14.9 |
| revert / bust | The two ways a fill can be undone: log exclusion before finality, or (CHAIN only) a compensating reversal. | 01 §14.19 B |
| received packet | One that passed edge ACLs and policers E1–E4 and reached the live sequencer's NIC; REQ-LAT-1 covers each one. | 01 §14.19 A |
| DAV-1 … DAV-4 | Rules that attribute and contain withheld data copies. | 01 §14.19 C, 13 |
| Vx | The language of `vyrn-vx-oracle` and `vyrn-vx-client`; see [Vx oracle and client](Vx-Oracle-and-Client). | 01 §9, 11 §5 |
| `C-UNIX`, `C-NOCHIP`, `C-COTS`, `C-ONEBIN` | The four hard constraints. | 00, 01 §2 |
| budget / measured / vendor | The three kinds of number. Nothing is measured yet. | 00 |
