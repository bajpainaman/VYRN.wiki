# Open Questions

The open items of the spec at `a9f0d61`. Each has an owner chapter and the benchmark or test that settles it, as the spec states. None is settled yet, because no benchmark has run. The chapter files are the source of truth; questions are condensed here to one line each.

## 01 §14.18: open items carried into draft 0.3

| # | Item | Owner | Settles it |
|---|---|---|---|
| O1 | Each stream core runs at ~0.41 load, above §14.15's ≤ 0.25. Fix: a third stream core, or record encoding in lane pass 1 | 07, 05 | B-REP-2, B3 |
| O2 | The cross fill at index 9 is 947 ns with 07's 142 ns worst-case frame gate, not 880 ns; 33 ns below the 980 ns threshold | 07, 05 | B3 |
| O3 | Linux may not allow core 0 (TX-C) in `nohz_full`; fallback is to remap TX-C | 06 | PLT jitter probe |
| O4 | At sustained peak the archive feed (≤ 25 Gbps) is below ingest (~180 Gbps) | 06, 07 | B-REP storage test |
| O5 | 09 and 07 both count closed blocks for the finality gate (`FIN_GATE_BLOCKS` = 8) | 07, 09 | B-CHN-3 |
| O6 | The 5 ns/msg pass-1 budget and the 15 ns BBO step are budgets, not measurements | 05 | B2, B6 |
| O7 | PTM cross-timestamping on X2541 / SP5 is unconfirmed; without it the X2541 fails qualification | 06 | PLT-B-PTM |

## Per chapter

Format: question — owner — settled by.

### [02 Requirements](Spec-02-Requirements) (9)
1. Makers behind a taker in a sweep's first steps: 18 at 16 ns on three TX cores or ~40 as 01 says; leaf pacing jitter ≤ 25 ns at 60% load — 03, 04, 06 — B3.
2. Hard bounds for the shared TX and stream cores, keeping dedicated `BUSY` ≤ 10⁻⁵ — 05, 07 — B10, B22.
3. Does the X2541 sustain `WL-REF`'s 36.4M pkt/s in and 40.9M out per port with echo max ≤ 560 ns — 06, 11 — B1, B9.
4. Which COTS capture NICs timestamp every frame at ~310M frames/s on 8 taps — 11 — B3 dry run.
5. ~230 Gbps WAN per follower home, or state diffs instead — 07, 08 — B37.
6. Metro loss can lose finalized fills (REQ-FIN-12): accept, or add a cross-home ack — 07, 08 — B26 drill, cost study.
7. Worst-case Simplex view change within 10 ms with one voter down — 07 — B11, B26.
8. Replica storage vs 01 §14.16's ≥ 6 h at sustained peak — 07, 06 — B32, B34.
9. Per-op budgets as maxima when ~61M resting orders exceed L3 — 05 — B6, B39.

### [03 Architecture](Spec-03-Architecture) (14)
1. Every stage within its maximum at index 9 under the peak mix; `BUSY` + drops within class bounds — 05, 06 — B3.
2. Stream cores drain ~89M records/s within the 60 ns gate — 07, 06 — B-ARC-2.
3. SipHash-2-4 over 176 B within 45 ns of pass 1 — 05 — B2.
4. Fabric load, 25-line cut sweep in 100 ns, prefetch padding, PHC skew ≤ 50 ns — 06 — B-ARC-1, B3.
5. How a `Rescan` `StepRecord` logs what it scanned — 05, 07 — B4.
6. Pool token CAS under the RX poll so pooled 10-message packets fit 980 ns — 05 — B3, B21.
7. Can `vyrn-vx-client` replay 1B msgs/s on `REF`; its core map — 07, 11 — B4 on the Vx build.
8. Out-of-order `resp_seq` across lane and TX cores — 04 — protocol conformance test.
9. Replica c1 demultiplexing 10M ORDER frames/s into 49 rings with `AcctTake` ordering — 07 — B4.
10. Regions with fewer AZs than n; unicast fan-out on AWS — 06 — AWS test, B16.
11. Exact form and proof of `predicted_path_ns` (never under-predicts) — 05 — `vyrn-sim` property test, B3.
12. CHAIN needs 10 `vyrn-seq` boxes per unit per home — 09 — threat-model review.
13. Replica D ports at 94% at peak: fetch, or a fifth port — 06, 07 — B4 with burst loss.
14. A per-level quantity bound for one-slice FOK checks — 05 — B3 with deep FOKs.

### [04 Protocol](Spec-04-Protocol) (12; Q13 and Q14 settled)
- Q1 V1–V8 and M1–M8 within pass-1 budgets — 05 — B2.
- Q2 Every index and type under `LAT_MAX_NS`; cancels-first slack — 05 — B3.
- Q3 B/L-packet reorder and `PROTO_RESP_GAP_WAIT_US` = 20 µs — 05, 06 — capture-NIC test.
- Q4 Maker fills of a sweep within `LAT_MAX_NS`; lane wait for fill events within 965 ns — 05 — B3 extended.
- Q5 Evidence for a CHAIN `BAD_MAC` close against a byzantine sequencer — 09 — `vyrn-sim`.
- Q6 One recovery replica writing ≤ 26 GB/s of responses — 06, 07 — recovery soak.
- Q7 Handle reuse interval at 20M allocations/s per lane — 05 — `vyrn-sim` trace.
- Q8 E1–E2 ACLs and E4 policers fit the switch; E4 drops ≤ 10⁻⁶ — 06 — switch lab test.
- Q9 Closing sessions on a lane move vs handle translation — 10, 05 — `vyrn-sim`, ops review.
- Q10 Equivocation detection across resends and epochs — 07 — `vyrn-sim`.
- Q11 Every `BUSY` within 1 µs at 2× overload — 05 — B3 overload sweep.
- Q12 Paced gap jitter ≤ 25 ns; 35 ns pacing overhead acceptable — 06, 10 — B3, MM review.

### [05 Engine](Spec-05-Engine) (14 open)
- Q1 Half-cut pass over 25 lines within 100 ns — 05 — cut-pass microbenchmark, B3.
- Q2 Stream-core throughput for records, steps, gating and `LaneCut` — 07 — B3.
- Q4 `Rescan` frequency on real quote flow — 05 — `vyrn-sim` replay of L3 data.
- Q5 `ENG_PHC_SKEW_NS` = 20 across X2541 NICs — 06 — PTP skew benchmark.
- Q6 3.3 s handle reuse vs a 16-bit generation — 04 — client survey, stale-cancel fuzz.
- Q8 16-B single-copy atomicity on Apple M-series for `LaneCut` — 06 — litmus test.
- Q9 Auction fees — 10 — fee-rule review.
- Q10 `CancelAll` scope — 04 — protocol review.
- Q11 Lane budget for K = 8 cold books per lane — 03 — B2.
- Q12' Cold-line waits turning packets into `BUSY` — 05 — B2.
- Q13 Dedicated `BUSY = 0` for ten-message packets: RX ≤ 305 ns or a ≤ 5 ns work unit — 01, 06 — B1, B2.
- Q14 Fill TX load ~0.33 and `MakerSeq` exhaustion — 01, 05 — B3.
- Q15 Maker fills beyond ~40 at index 9: cap or re-budget — 01 — decision, B3.
- Q16 Gate acks on the boundary record too — 07 — failover test.

### [06 Platform](Spec-06-Platform) (16)
1. X2541 meets `NIC_FLOOR_NS` and TX ≤ 240 in every slot — B1 per slot. 2. ConnectX-6/7 with `dpdk` reaches class A — B1 on mlx5. 3. phc2sys skew ≤ 25 ns p99.9 — PLT-B-SKEW. 4. Determinism slider cost — PLT-B-FREQ. 5. Mitigations/TSME impact — PLT-B-MIT, PLT-B-TSME. 6. RX DMA into L3 (TPH) — PLT-B-INJ. 7. AWS packet rate (02 publishes) — B16. 8. RSS key in 04 for AWS — PLT-B-ENA-RSS (owner 04). 9. PTM `getcrosststamp` on SP5 — PLT-B-XTS. 10. Zero interrupts and no gap > 20 ns for 600 s — quiet probe. 11. Data-tier fan-out shape (owner 07) — load test. 12. TX port backlog in `predicted_path_ns` (owner 05 with 06) — B3. 13. Core 0 in `nohz_full` — PLT-V-5. 14. Two CTPIO writers on one X2542 — B1, B-REP-2W. 15. Pool steal-lock waits within jitter (06 with 05) — PLT-B-POOL, B3. 16. Archive coverage at sustained peak (06 with 07) — B-REP-9. Owner 06 unless noted.

### [07 Replication](Spec-07-Replication) (12)
1. When a step's kind, source and cut are fixed for early `StepRecord` push — 05 — B-REP-13, T-REP-1. 2. Lane pre-encoding and batched BLAKE3 within 30 ns/msg — 05 — B2. 3. Wire-lead fraction (`lead < 0`) — 06 — B-REP-2W. 4. K_seq after a CHAIN failover; recovery K_out — 09 — `vyrn-sim`. 5. `vyrn-vx-client` at the 1.2× gate — 11 — B-REP-VX. 6. Spurious self-fences with one voter down — 06 — B-REP-11. 7. 4-hop finality ≤ 5.65 ms in the real metro — 02 — B-REP-1. 8. MACsec in v1 — 06 — B-REP-2W, B-REP-4. 9. Response entry ≤ 53 B — 05/04 — B-REP-14, B-REP-9. 10. Archive gap at peak — 06/07 — B-REP-9. 11. `AcctTake.ver` orders every pooled dependency — 05 — T-REP-1, B4. 12. Two CTPIO writers per X2542 keep the wire lead — 06 — B-REP-2W, B-REP-13.

### [08 Epochs](Spec-08-Epochs) (10)
1. Apply at 3 ns/msg — 05 — B14 variant. 2. 250 Gbps WAN per follower home — 03 — B13 staging. 3. `LAT_MAX_NS` in the first 150 ms after U — 04 — B9 during B13. 4. GTC TIF across the TYO open — 10 — `vyrn-sim`. 5. Price-time vs pro-rata at the marginal tick — 10 — `vyrn-sim`. 6. `EPO_HIST_HALF` = 4,096 — 05 — boundary replay. 7. Undo log within `EPO_RESPEC_MS` — 07 — EPO-T2. 8. 945 ns window ack during tail replay — 05 — B1 variant. 9. Window-block finality while replaying the tail — 07 — B13. 10. Pool cores without stealing in the window — 05 — EPO-T14.

### [09 Chain](Spec-09-Chain) (11)
1. One `REF` box for replay, `tag_com`, hashing and TESLA — 03 — B-CHN-1. 2. Net-diff rate and LtHash cost — 09, 11 — B-CHN-2. 3. One-fault worst case ≤ 9 ms with D = 8 — 07, 03 — B-CHN-3. 4. Custom Simplex leader function in Commonware — 07 — `vyrn-sim`. 5. `escapeClaim` gas — 09 — B-CHN-4. 6. Bust debt vs `CHN_INS_TARGET` — 10 — `vyrn-sim`. 7. WAN prices — 08 — vendor quotes. 8. Archive zstd ratio — 11 — B-CHN-6. 9. Front-running detectors FQ-1–FQ-3 — 11 — B-CHN-5. 10. Rust-only SMT/LtHash as common-mode risk — 11 — review. 11. Item ops at block boundaries — 05 — B3.

### [10 Accounts, Risk, MD](Spec-10-Accounts-Risk-MD) (12)
1. Pass 1 fits the 9 cycles risk leaves — 05 — B2, B-RSK1. 2. `MBO-C` bytes per record; one 100G port — 10 — B-MD1. 3. Allocation moves via the router path — 03, 07 — proof, `vyrn-sim`. 4. Withheld copies on AWS stall `MD_LAG` — 07 — `vyrn-sim`. 5. Splitting B1 in a step past `RSK_DRAIN_MAX` — 05 — B3. 6. CHAIN revert reaching settled lanes — 09 — `vyrn-sim`. 7. Priority of orders whose account changes lane — 05, 08 — handoff replay. 8. Fill-event grouping in `Rescan` steps — 05 — B4. 9. `lane_map` load metric and class churn — 10 — `vyrn-sim`. 10. Cross-asset routes — 10, 09 — v2 design. 11. Account-token CAS under multi-session load — 05 — pool test, B3. 12. Does `AcctTake` order `PoolRisk` and pooled settlement — 01, 07 — B4 on a pool log.

### [11 Build](Spec-11-Build) (15)
1. ef_vi fast paths behind a function table — 06 — asm gate, B1. 2. Engine output in the vote — 07 (09) — SF-24. 3. Which fills stand when the Rust engine is wrong — 07 — SF-24. 4. Failover onto a Vx box — resolved by 01 §14.4. 5. The Vx runtime inside a Rust host — 11 — M2 embedding test, TSan. 6. Is vxc output reproducible — 11 — `tools/repro-build`. 7. 128- or 64-byte alignment on x86-64 — 05, 01 — B7. 8. Owner of the canonical state encoding — 07 or 05 — B4 F, G. 9. `x86-64-v3` vs native — 06 — B2, B8. 10. Final B15 budget — 10 — B15, B-MD1. 11. `predicted_path_ns` — 05, 06 — B3, B6/B8. 12. B-GPU candidate — 06 — B-GPU. 13. Pool vs M/M/c — 05, 10 — B3, SF-30. 14. `AcctTake` coverage — 05, 07 — SF-33, B4. 15. Pacing SDK under background work — 05 — SF-34, B3.

### [12 Commitment](Spec-12-Commitment) (2)
1. Can a TX-side fence make `P(lead < 0)` zero, removing revert case (c) — 07, 06 — B-REP-2W. 2. A `Bust`-style reversal in BASE — 10 — policy.

### [13 Availability](Spec-13-Availability) (4)
1. DAV-1 closes a withholding session before the gate trips — 07 — `vyrn-sim` DAV-T1. 2. Is 16 packets per 10 ms the right threshold — 07, 06 — B10. 3. Raise `REP_SEQ_DATA_MAX_PPS` — 07, 05 — core-51 load. 4. DAV-1 checks on AWS — 07, 10 — `vyrn-sim`.

### [14 Envelope](Spec-14-Envelope) (3)
1. How far the BBO, TX and stream cores lower the R2 ceiling — 05, 07 — B3 R2 run. 2. Is R2's packet-rate ceiling the product — 10 — policy. 3. 65 ns per-packet lane cost at n = 1 — 05 — B2, B6.
