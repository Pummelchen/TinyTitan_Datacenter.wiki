<img src="https://raw.githubusercontent.com/Pummelchen/TinyTitan_Datacenter/main/TinyTitanDatacenter.png" alt="TinyTitan Datacenter" height="34">

# Testbed (Plan V3)

Hardware, topology, and measured envelopes for the TTDD four-node cluster (verified 2026-11-29). Per public-repository hygiene (`T9`), no credentials or external addresses are recorded here.

---

## Cluster Nodes (`node1` – `node4`)

All four cluster nodes are **hardware-identical**:

| Property | Measured Value (all 4 nodes) |
| --- | --- |
| Model | `Mac14,3` (Mac mini, Apple M2) |
| CPU | 8 cores (4 Performance + 4 Efficiency) |
| GPU | Apple M2 unified memory (`recommendedMaxWorkingSetSize = 5.333 GiB`, `maxBufferLength = 4.000 GiB`) |
| RAM | `8 GiB` unified (`~1.6 GiB` wired by idle macOS; **≤ 5.0 GiB** zero-swap TTDD budget) |
| Storage | `APPLE SSD AP0256Z` (`251 GB` NVMe, `245.1 GB` APFS container; after the 2026-12-16 cleanup **66 / 87 / 85 / 88 GiB free** on node1–node4; after the 2026-12-17 optional node1 toolchain install **60 / 87 / 85 / 88 GiB free** with the promoted package, the LZMESH pair, and the shared tokenizer/vision retained; Q8 text weights and test artifacts removed; FileVault off) |
| OS & Toolchain | `macOS 27.2.1`, `Apple Swift 6.4.2` |
| Project root | `~/Downloads/TTDD` (all node-side packages, binaries, and benchmarks stay strictly under this directory) |

## Cross-node administration

Cross-node SSH uses the **management network** (`en1`, `10.43.x`): every node's
`~/.ssh/config` pins `node1`–`node4` to their management addresses
(`10.43.1.103`, `10.43.1.178`, `10.43.0.41`, `10.43.0.130`). The earlier
ring-link pinning only resolved along directly connected Thunderbolt links — from
`node1`, `node4` pointed at the `node3`–`node4` link address and timed out, and
`node4`'s own `node1` entry pointed at itself. Pre-change configurations are
preserved on every node as `~/.ssh/config.bak-*`.

## Current GUI-Less Operations

**2026-12-16 node cleanup and Q8 retirement** — Q8 text weights (`models/qwen38-flash-next-hybrid-q8/nodeN`) were removed on all four nodes and no rollback is planned; the shared tokenizer and vision sidecars remain because the hybrid package symlinks to them, and the shared tokenizer was restored on nodes 2–4. Removed old source trees/workspaces (`audit-workspace`, `release-1045d87a-main`, `release-5ad1a4b7`, node2's `audit-verification-tools`), benchmark/qualification/tmp/media-test output, experimental ANE-prefill models, stale logs, and old binaries. Node1 retains `release-tool-history-81cb7dd0` (source plus `.build`) for compiling. Free space is **66 / 87 / 85 / 88 GiB** on node1–node4. NTP was verified within ±4 ms on all nodes and the MacBook; the running service was left untouched.

**2026-12-16 Vision ANE hardening (source only)** — `audit/2026-12-14` HEAD `3a4e7d22` validates ANE MLP inputs, outputs and model bindings, stamps exported models with layer/rows/sidecar-header SHA-256, and falls back per block to Metal in default mode; explicit ANE requests fail closed. `VisionANEMLPTests` was 5 passed and 1 opt-in parity skipped on node1. The deployed `ttdd` is still the `81cb7dd0` build; these changes are not yet in the running binary.

**2026-12-16 tool-call history rebuild** — commit `81cb7dd0` was built on node1 with `tools/build_m2_release.py` (Swift 6.4.2, `-O`, C `-O2`) and installed on all four nodes. All four `ttdd` ranks were restarted on the new binary, `/ready` returned 200, and a small chat completion succeeded. Only `ttdd` and its build metadata were rolled; `ttdd-monitor` was not rebuilt or deployed. The prior binary and its build log were subsequently removed by the 2026-12-16 node cleanup.

| File in `~/Downloads/TTDD/bin` | SHA-256 |
|---|---|
| `ttdd` | `57cf7cfde1dd4bfce424c812b638bfb0642d3d39ff13092303b9d7e92ca35373` |
| `ttdd.build-receipt.json` | `4f4413efa0f339f7e2577a099ede887528f8a1335825f7f7ce1b4b80eadfc237` |

**Historical 2026-12-16 production rebuild (superseded)** — commit `74f6d421` was built on node1 with `tools/build_m2_release.py` (Swift 6.4.2, `-O`, C `-O2`) and all release executables were installed on all four nodes with matching hashes. `ttdd info` passed on each node. Services were not started.

| File in `~/Downloads/TTDD/bin` | SHA-256 |
|---|---|
| `ttdd` | `a3a6d4cc937c78a0b36992b504a409cf796a2cf1b2f9cc157a97374d2ed4dcdd` |
| `ttdd-monitor` | `7621da55db8e113957193d573b92d05a175cedd56d22cb54495c48a5ee9066c9` |
| `ttdd-tb4-copy` | `cd54bdac9dc3a5b99230d2297fc3c06462e970cf7c97409d037641dce204bc7b` |
| `ttdd-swift-l2` | `87109e1ca19b6a38e44ac109f5fa75df2ebbdfa3cc8d15789e4777ab16a21eea` |
| `ttdd-swift-saturation` | `55bc0fadefb9da78bf0fe1e94c1744cd1e83ac30c837f082819127e31bcbd462` |
| `ttdd.build-receipt.json` | `684eacf43718fa61ebd6e8e05534ea19f77be8e8abbc1766dbf0a0971614a22b` |

**Historical 2026-12-14 release (superseded)** — [main `5ad1a4b7`](https://github.com/Pummelchen/TinyTitan_Datacenter/commit/5ad1a4b703b88dfb716ec0f1608266d5945cc06a) from [PR #9](https://github.com/Pummelchen/TinyTitan_Datacenter/pull/9) is installed on all four M2 nodes. The release was built on node1 with Swift 6.4.2 `-O` and C `-O2`. All executable hashes and signatures matched, and `ttdd info` passed on each node. Services were stopped at that recording; the current service runs from the entries above.

| File in `~/Downloads/TTDD/bin` | SHA-256 |
|---|---|
| `ttdd` | `3f50431ff2cc5fe8c31105ea5ebfef2f71c4a9d53d3f75f93ea673504df2185c` |
| `ttdd-swift-l2` | `2d28cc89e719fb913e5c712b0cbbe14a8c9896a4a4376eca6fac022f3a05666e` |
| `ttdd-swift-saturation` | `6d292fd85fe715f6bdcc7170183ca994cef49d8e5bebfe2b2d802e765313bba8` |
| `ttdd.build-receipt.json` | `5730bf121b246dbb8856cfee844dc8c0a07d07d1aa34bee0d6d9e1851e966937` |

Each node retains the previous binary and receipt in `bin/.release-5ad1a4b7/previous/`. The two standalone probes were installed without running network workloads.

**Previous power state (2026-12-13)** — all four nodes are **powered on** in GUI-less mode (`console=root`, Finder/Dock absent, `en1` default route, `0.00M` swap) with `bin/ttdd` SHA-256 `78beea4bb8eff6c007a581d5d9d46474c17b82a5ecd8b78aceaa91420fc30f04` (built from `93dc1f0d` on `node1`) deployed alongside `ttdd.build-receipt.json` (`2474056ee324f5072daa1777fa2357e56283bbc014048686cbdc5c07edbfaba9`), verified with both four-rank frozen gates and canonical-prompt serving benchmarks (`0` surviving `ttdd` processes left idle). Disk carries the 40 GiB promoted run package (`models/qwen38-flash-next-hybrid`), the Q8 rollback copy (`models/qwen38-flash-next-hybrid-q8`), since removed on 2026-12-16, and the 30 GiB LZMESH pair per node.

One operational note from the shutdown: a helper inspection accidentally executed `guiboot` on node1, which scheduled a reboot and wrote `/etc/kcpassword` plus `autoLoginUser`. The reboot happened, and the autologin state was reverted within seconds of the node returning (`kcpassword` absent, `autoLoginUser` absent, `sysadminctl -autologin status` = OFF) before it was halted. Do not run `guiboot` — or anything that sources it — unless GUI restoration is explicitly requested.

Process, swap, and ring state must be re-verified, and swap cleared, before any run. The established GUI-less configuration is login window (`console=root`), Finder/Dock absent, autologin OFF, standalone Tailscale `nodeN-1`, manual fan target 4000 rpm, full ring, and Wi-Fi `en1` as internet/default route. Re-verify every item and memory/swap immediately before each distributed run.

Tailscale runs as the terminal daemon (`com.tailscale.tailscaled`, binary `/usr/local/bin/tailscaled`) at **1.106.5** on all four nodes, backend `Running`; the binaries are Homebrew's bottles and the plist is unchanged, so the node identity survives an update.

Before every distributed run, SSH to all four (allowing the SSH ring hook to run), then repeat the full ring/fan/Tailscale/Wi-Fi/memory/process checks. Pause rather than run a degraded three-node workload. Operator recovery runbooks with private addresses remain local and gitignored; do not run `guiboot` unless GUI restoration is explicitly requested.

## Development & Reference Host

- **MacBook (24 GB RAM):** Used only for source editing, conversion/packing, and compilation. Do not execute TT/TTDD tests, capture, inference, or benchmark binaries on it. Reference execution belongs on nodes with all paths under `~/Downloads/TTDD`.
- **Execution devices:** Device placement is unrestricted. GPU/Metal, Metal I/O, ANE, and CPU may be used for production inference and compute tests wherever they are fastest and correct. The M5-4 correctness/performance gates remain open.

---

## Direct Thunderbolt 4 Ring Fabric

The four nodes form a physical two-port Thunderbolt 4 ring (`node1 -- node2 -- node3 -- node4 -- node1`) with dedicated `/30` RFC1918 links (`10.44.x.x`, MTU `9000`). Administration uses a separate control plane.

| Link | Endpoints | `iperf3` TCP (1 stream) |
| --- | --- | ---: |
| `1–2` | `node1` `en3` (`10.44.12.1`) ↔ `node2` `en2` (`10.44.12.2`) | `35.24 Gb/s` (0 retransmits) |
| `2–3` | `node2` `en3` (`10.44.23.1`) ↔ `node3` `en2` (`10.44.23.2`) | `35.22 Gb/s` (0 retransmits) |
| `3–4` | `node3` `en3` (`10.44.34.1`) ↔ `node4` `en2` (`10.44.34.2`) | `35.37 Gb/s` (0 retransmits) |
| `4–1` | `node4` `en3` (`10.44.41.2`) ↔ `node1` `en2` (`10.44.41.1`) | `35.20 Gb/s` (0 retransmits) |

---

## Current Full-Hardware Re-Measurement

See the [current node performance report](https://github.com/Pummelchen/TinyTitan_Datacenter/blob/main/docs/redesign/2026-11-29-current-node-performance.md) for accepted raw data, repeat spreads, and commands.

- **CPU/RAM:** ~1.36 TFLOP/s SGEMM, ~16.6 GFLOP/s vDSP dot, ~75.5 GiB/s RAM copy on every node.
- **Metal:** ~86.4 GiB/s copy; Qwen-shaped Q8/Q4 operator timings are tightly matched across nodes; empty submit/wait ~18 µs.
- **ANE:** Qualified FP16 CoreML matrix chain at ~6.7 TOPS. Every operation reports `MLNeuralEngineComputeDevice`; zero `mactop` ANE counters are a telemetry limitation, not qualification evidence.
- **Cold NVMe:** Prefer 2 readers — approximately 1.53–1.58 GiB/s for 544/816 KiB slices; 4 readers increase request latency without throughput benefit.
- **Loaded ring:** Full-token V3 schedule ~15.98–16.24 ms p50 over three concurrent SSD+Metal rounds; rank 0 p99 ≤16.74 ms. Concurrent per-node SSD ~1.22 GiB/s and Metal ~74 GiB/s.
- **Simultaneous full-duplex links:** ~20–30 Gb/s per direction across three rounds; isolated one-way 35.2 Gb/s is a separate baseline.
- **Post-run:** the dated 2026-11-29 hardware run reported ~5.2 GiB available RAM, zero swap, fans ~4000 rpm, and no surviving benchmark processes. Later model-run hosts had nonzero pre-existing swap; do not apply the older zero-swap observation to current qualification.
