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
| Storage | `APPLE SSD AP0256Z` (`251 GB` NVMe, `245.1 GB` APFS container; after the 2026-12-12 cleanup **75 / 81 / 79 / 82 GiB free** on node1–node4 with the run package, the Q8 rollback copy and the LZMESH sidecars installed, FileVault off) |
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

**Power state (2026-12-13 00:03):** all four nodes are **powered off**. Before that they served the canonical prompt from `bin/ttdd` SHA-256 `d44bf4b0e2139ab1856dbf64f8d2f329c54fa0807c6fa3c07668b12d01c2fa91`, built from `4a6b4c1c` on node1, with the frozen gate exact on every rank and the OpenCode CLI run completed end to end. The ranks were stopped with SIGTERM (each exited within a second) before the halt. On 2026-12-12 the old `bin/ttdd-<hash>` builds and their benchmark output were removed, so each node now carries only `bin/ttdd` plus `ttdd-d44bf4b0.build-receipt.json`. Disk after that cleanup: **75 / 81 / 79 / 82 GiB free** on node1–node4, with the rest of `~/Downloads/TTDD` being the 40 GiB run package, the 15 GiB Q8 rollback copy, and the 30 GiB LZMESH pair per node.

One operational note from the shutdown: a helper inspection accidentally executed `guiboot` on node1, which scheduled a reboot and wrote `/etc/kcpassword` plus `autoLoginUser`. The reboot happened, and the autologin state was reverted within seconds of the node returning (`kcpassword` absent, `autoLoginUser` absent, `sysadminctl -autologin status` = OFF) before it was halted. Do not run `guiboot` — or anything that sources it — unless GUI restoration is explicitly requested.

Process, swap, and ring state must be re-verified, and swap cleared, before any run. The established GUI-less configuration is login window (`console=root`), Finder/Dock absent, autologin OFF, standalone Tailscale `nodeN-1`, manual fan target 4000 rpm, full ring, and Wi-Fi `en1` as internet/default route. Re-verify every item and memory/swap immediately before each distributed run.

Tailscale runs as the terminal daemon (`com.tailscale.tailscaled`, binary `/usr/local/bin/tailscaled`) at **1.106.5** on all four nodes, backend `Running`; the binaries are Homebrew's bottles and the plist is unchanged, so the node identity survives an update.

Before every distributed run, SSH to all four (allowing the SSH ring hook to run), then repeat the full ring/fan/Tailscale/Wi-Fi/memory/process checks. Pause rather than run a degraded three-node workload. Operator recovery runbooks with private addresses remain local and gitignored; do not run `guiboot` unless GUI restoration is explicitly requested.

## Development & Reference Host

- **MacBook (24 GB RAM):** Used only for source editing, conversion/packing, and compilation. Do not execute TT/TTDD tests, capture, inference, or benchmark binaries on it. Reference execution belongs on nodes with all paths under `~/Downloads/TTDD`.
- **Execution policy:** Production inference and compute tests use GPU/Metal, Metal I/O, or ANE as appropriate. CPU tests are restricted to CPU-only manifest/protocol/transport/CLI code. Complete production prefill must be ANE-only; that M5-4 gate remains open.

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
