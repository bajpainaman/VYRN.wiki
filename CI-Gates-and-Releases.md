# CI Gates and Releases

What CI runs on `main` at `a9f0d61`, against the stages of [spec/11-build.md](https://github.com/bajpainaman/VYRN/blob/a9f0d61041cf37f220dc3ac8e7b26969d22ea6e0/spec/11-build.md) §9. CI passed on this commit (all eight jobs green).

## Spec stages (11 §9.1)

S1 fast (≤ 15 min) → S2 full (≤ 60 min) → S3 perf gate (≤ 45 min) → merge; nightly S4 (8 h: fuzz, swarm, benchmarks, chaos); weekly S5 cluster; S6 release on a tag (reproducible builds ×2, compare, sign 2 of 3, publish). These durations are budgets.

## What `ci.yml` runs

[.github/workflows/ci.yml](https://github.com/bajpainaman/VYRN/blob/a9f0d61041cf37f220dc3ac8e7b26969d22ea6e0/.github/workflows/ci.yml) runs on every push to `main`, every PR and by hand. The file calls itself "S1 … the parts that exist today".

| Job | Runs | Spec |
|---|---|---|
| `fmt` | `cargo fmt --all --check` | 11 §9.2 S1 |
| `test` (ubuntu-24.04, ubuntu-24.04-arm) | `cargo clippy --locked --workspace --all-targets -- -D warnings`, `cargo test --locked --workspace`; on x86-64 also a per-crate release dry run of `vyrn-wire` | S1 |
| `gates` | `unsafe-audit`, `lint-engine`, `shim-gate`, `vx-friction` | S1 |
| `actionlint` | actionlint 1.7.12 on the workflows | — |
| `deny` | `cargo deny check` ([deny.toml](https://github.com/bajpainaman/VYRN/blob/a9f0d61041cf37f220dc3ac8e7b26969d22ea6e0/deny.toml)) | S1 |
| `vectors` | regenerates the protocol, reject, log, admin and data vectors with Python and diffs them against the committed files; reruns the trace-dump fixture generator | 04 §11, 11 §8.3 |
| `contracts` | `forge fmt --check`, `forge build --sizes`, `FOUNDRY_PROFILE=ci forge test --gas-report` | 09 §6 |

Third-party actions are pinned to commits.

## The gate tools (`tools/`)

| Tool | Checks | Spec | In CI? |
|---|---|---|---|
| [unsafe-audit](https://github.com/bajpainaman/VYRN/tree/a9f0d61041cf37f220dc3ac8e7b26969d22ea6e0/tools/unsafe-audit) | `unsafe` only in the modules of [UNSAFE.toml](https://github.com/bajpainaman/VYRN/blob/a9f0d61041cf37f220dc3ac8e7b26969d22ea6e0/UNSAFE.toml) (7 entries) | 11 §3.2, REQ-SEC-10 | yes |
| [lint-engine](https://github.com/bajpainaman/VYRN/tree/a9f0d61041cf37f220dc3ac8e7b26969d22ea6e0/tools/lint-engine) | engine crates keep to the dependency DAG and the engine source rules ([rules.toml](https://github.com/bajpainaman/VYRN/blob/a9f0d61041cf37f220dc3ac8e7b26969d22ea6e0/tools/lint-engine/rules.toml)) | 11 §1.4, §2.3, §3.3 | yes |
| [shim-gate](https://github.com/bajpainaman/VYRN/tree/a9f0d61041cf37f220dc3ac8e7b26969d22ea6e0/tools/shim-gate) | `shim.c` + `shim.h` ≤ 300 code lines | 11 §4.5, 01 §9 | yes |
| [vx-friction](https://github.com/bajpainaman/VYRN/tree/a9f0d61041cf37f220dc3ac8e7b26969d22ea6e0/tools/vx-friction) | every `VX-WORKAROUND W-nn` marker matches a row of `vx/FRICTION.md` | 11 §5.6 | yes |
| [asm-gate](https://github.com/bajpainaman/VYRN/tree/a9f0d61041cf37f220dc3ac8e7b26969d22ea6e0/tools/asm-gate) | hot symbols in [ASM-GATE.toml](https://github.com/bajpainaman/VYRN/blob/a9f0d61041cf37f220dc3ac8e7b26969d22ea6e0/ASM-GATE.toml) (11 entries) contain no forbidden calls in a release disassembly | 11 §4.4 (S2) | no: the hot wrappers do not exist yet in a release `vyrn-seq` |
| [perf-gate](https://github.com/bajpainaman/VYRN/tree/a9f0d61041cf37f220dc3ac8e7b26969d22ea6e0/tools/perf-gate) | the regression rule: worse than the median of the last 10 runs by more than max(2%, 3 × MAD) fails | 11 §9.3 (S3) | no: runs on lab runners, none exist |
| [trace-dump](https://github.com/bajpainaman/VYRN/tree/a9f0d61041cf37f220dc3ac8e7b26969d22ea6e0/tools/trace-dump) | offline reader of the per-core trace rings | 11 §8.3 | fixtures only |
| [repro-build](https://github.com/bajpainaman/VYRN/tree/a9f0d61041cf37f220dc3ac8e7b26969d22ea6e0/tools/repro-build) | BLAKE3 hash lists, toolchain hashes, `manifest.toml` | 11 §9.4–§9.5 | in `release.yml` |
| [sim-swarm](https://github.com/bajpainaman/VYRN/tree/a9f0d61041cf37f220dc3ac8e7b26969d22ea6e0/tools/sim-swarm) | — (empty `main`) | 11 §6.4 | no |

## Not in CI yet (named by 11 §9.2)

macOS builds and tests; `clang-format` on the shim; `cargo vet` (no `supply-chain/`); `vx/build.sh`; 2,000 proptest cases and 500 sim seeds; Miri, loom, TSan, ASan/UBSan (S2); fuzzing; B4 reduced; the asm gate; the `VX_TASK_SEED` sweep; the S3 perf gate; nightly S4 and weekly S5. The `ci.yml` header says these "join as the crates they cover land".

## Releases

Two kinds, both GitHub Releases only; every crate is `publish = false`, so nothing goes to crates.io ([deploy/release/README.md](https://github.com/bajpainaman/VYRN/blob/a9f0d61041cf37f220dc3ac8e7b26969d22ea6e0/deploy/release/README.md), bundle format [MANIFEST.md](https://github.com/bajpainaman/VYRN/blob/a9f0d61041cf37f220dc3ac8e7b26969d22ea6e0/deploy/release/MANIFEST.md)).

| Kind | Tag | Workflow | Bundle | Signed |
|---|---|---|---|---|
| Per-crate | `<crate>-v<version>` | [release-crate.yml](https://github.com/bajpainaman/VYRN/blob/a9f0d61041cf37f220dc3ac8e7b26969d22ea6e0/.github/workflows/release-crate.yml) | `.crate`, `CHANGELOG.md`, `manifest.toml` | optional |
| Final package | `v<version>` | [release.yml](https://github.com/bajpainaman/VYRN/blob/a9f0d61041cf37f220dc3ac8e7b26969d22ea6e0/.github/workflows/release.yml) | binaries per architecture, SBOMs, provenance, toolchain hashes, `CHANGELOG.md`, `manifest.toml` | 2 of 3, required (11 §9.5) |

**Published now:**

- [vyrn-types-v0.1.0](https://github.com/bajpainaman/VYRN/releases/tag/vyrn-types-v0.1.0), [vyrn-wire-v0.1.0](https://github.com/bajpainaman/VYRN/releases/tag/vyrn-wire-v0.1.0), [vyrn-crypto-v0.1.0](https://github.com/bajpainaman/VYRN/releases/tag/vyrn-crypto-v0.1.0): one `.crate`, `CHANGELOG.md` and `manifest.toml` each. These three crates have their own version; the rest inherit the workspace version 0.1.0.
- **VYRN v0.1.0: a draft**, tag `v0.1.0` at commit `4c92028`, built by a `workflow_dispatch` run of `release.yml`. It has the nine binaries for Linux x86-64 and aarch64, their CycloneDX SBOMs, two build hash lists per target, toolchain hashes, the changelog and an **unsigned** `manifest.toml`. The binaries it contains are the stubs of that commit; it predates the crates merged in PRs #32–#43.

**Cutting a final release:** bump `[workspace.package] version`, commit, tag `v<version>`, push the tag. `release.yml` builds each target twice from two checkouts and stops on any hash difference, then creates a draft. CI holds no release key. Two of three maintainers each sign the exact bytes of `manifest.toml` offline (Ed25519, hardware token) and upload `manifest.toml.<key-id>.sig`; a maintainer checks both with `vyrn-admin release verify --keys release-keys.toml` and publishes the draft. `release-keys.toml` is not in the repository yet.

**Versions:** the release version (`Cargo.toml`), the protocol version (`vyrn-wire`'s `PROTO_VERSION`, now 2) and the config schema version (`[workspace.metadata.vyrn] config_schema_version = 0`) are separate and all recorded in the manifest.

**Reproducibility, not yet done** (README §Reproducibility): a second build on a separate machine, the pinned OCI image of `deploy/image/`, `--offline` against `vendor/`, and `-ffile-prefix-map` for the C shim.
