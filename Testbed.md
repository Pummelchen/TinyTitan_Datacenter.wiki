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
| RAM | `8 GiB` unified (`~1.6 GiB` wired by idle macOS; **≤ 3.6–3.8 GiB** zero-swap TTDD budget) |
| Storage | `APPLE SSD AP0256Z` (`251 GB` NVMe, `245.1 GB` APFS container, `180–184 GB` free, FileVault off) |
| OS & Toolchain | `macOS 27.2.1`, `Apple Swift 6.4.2` |
| Project root | `~/Downloads/TTDD` (all node-side packages, binaries, and benchmarks stay strictly under this directory) |

## Current GUI-Less Operations

Latest live four-node verification found every node at the login window (`console=root`), Finder/Dock absent, autologin OFF, standalone Tailscale `nodeN-1` online, manual fan target 4000 rpm, and all four current ring endpoints responding (`1111`). Wi-Fi `en1` remains the internet/default route; Thunderbolt has no default route. No `ttdd` workload was running.

Before every distributed run, SSH to all four (allowing the SSH ring hook to run), then repeat the full ring/fan/Tailscale/Wi-Fi/memory/process checks. Pause rather than run a degraded three-node workload. Operator recovery runbooks with private addresses remain local and gitignored; do not run `guiboot` unless GUI restoration is explicitly requested.

## Development & Reference Host

- **MacBook (24 GB RAM):** Used for development, SSDAI conversion/packing, and **Task 3 unsharded FP16/KV8 reference parity** (which requires `~5.97 GiB` before expert slots and does not fit swap-free on an 8 GB node).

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

## Verified Hardware Envelopes (2026-11-29)

- **Loaded Swift 6.4 Bidirectional 2-Hop Ring:** `171.8 µs` p50 (`248.9 µs` p99) per `10 KiB` all-reduce under concurrent SSD + Metal load → **`~16.8 ms/token`** for V3's 99 collectives (`96 × 10 KiB` + embed/PLE/argmax).
- **Cold `F_NOCACHE` NVMe (`APPLE SSD AP0256Z`):** Symmetric across all 4 nodes — **`1.62 GiB/s`** at 4 concurrent readers for V3 `544/816 KiB` sliced expert records (`0.55–0.73 ms` single-miss latency, 98.9% of full NVMe throughput).
- **M2 Metal Bandwidth & GEMV:** `85.5 GiB/s` idle copy (`72.6 GiB/s` under concurrent I/O + ring load); `21.25 ms` sharded Q8 dense + HC + LM head GEMV; `70.94 GiB/s` fused 10-expert Q4 GEMV (`~4.6 ms/tok`).
