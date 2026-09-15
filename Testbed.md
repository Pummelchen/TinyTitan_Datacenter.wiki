<img src="https://raw.githubusercontent.com/Pummelchen/TinyTitan_Datacenter/main/TinyTitanDatacenter.png" alt="TinyTitan Datacenter" height="34">

# Testbed

What the work is developed and verified on, and how a node is checked before a run.
**Nothing here has been built or benchmarked yet** — this page describes the target
configuration and the readiness checks, not measured results.

> [!IMPORTANT]
> **No operational secrets belong on this page.** Host names, addresses, passwords, keys
> and model-access tokens are deliberately absent — this wiki is public and stays that
> way (R9, DC-083). Nodes are referred to by role: `node 1 … node N`.

## Target configurations

| Configuration | Purpose | Notes |
| --- | --- | --- |
| 1 Mac (developer machine) | M0 and M1 — single node, harness, throughput baseline | Same hardware class as a cluster node wherever possible, so the baseline means something (R8) |
| 2 nodes | M2 — the bit-identity gate | The smallest configuration that can prove sharding is transparent |
| **4x Mac mini M2, 8 GB each** | **M3** — the development target | The configuration the design is written against |
| N nodes | M4/M5 and beyond | Same model type per cluster; the engine is intended to scale past four |

Class of hardware assumed: Apple Silicon Mac minis and Mac Studios, each with its own
SSD holding that node's expert shard, connected over LAN, SFP/QSFP or a Thunderbolt
bridge. Which of those is mandatory is an open decision (Q5, DC-008).

> [!NOTE]
> **The link actually in use during development is 1 Gbit Ethernet.** That is a
> developer limitation for now, not the design target: the transports above are what the
> design assumes and what DC-008 measures. Early cluster timing is a floor for that
> reason — and because the all-reduce payload is small (roughly 4 KB per MoE layer), the
> link shows up as latency before it shows up as bandwidth.

## What a node must provide

| Requirement | Why |
| --- | --- |
| macOS on Apple Silicon, same major version across the cluster | Kernel and Metal behaviour must not differ per node |
| Swift **6.4** toolchain and **Xcode 27** with the Metal toolchain | Kernels are compiled per node, so the toolchain version is part of the node contract |
| The same build of this project on every node | A version hash mismatch must refuse to start, not mis-compute (DC-042) |
| The same model install, verified on the node | An install receipt is bound to its absolute path; a moved install fails to load |
| Free SSD space for the node's shard | Experts stream from local storage; this is the resource the design leans on |
| Reachability to every peer with the chosen transport | Measured, not assumed (DC-008) |
| 8 GB of unified memory (target class) | The dense backbone, KV state, expert cache and macOS all fit inside it — the binding constraint (R3) |

**Toolchain**, stated once so a node check has something to compare against:
**Swift 6.4** (the reference machine reports `swiftlang-6.4.0.34.1`, 2026-09-15),
**Xcode 27.0** with the Metal toolchain, and `swift-tools-version:6.4` in the manifest
once it exists. The per-feature register — which upcoming 6.4 features are enabled and
which are deliberately not — is DC-015.

**Python for Core ML**: `coremltools` **9.0** on **CPython 3.13.15**, in a project venv
(`.venv`), pinned in `tools/requirements-coreml.txt`. The interpreter choice is not
arbitrary: 3.13 is the newest CPython with a *stable* coremltools wheel — 3.14 offers
only `9.1.dev1` at the time of writing — and a conversion toolchain that changes under
the project would make a converted model unattributable to the version that produced
it. Everything under `tools/` that gates the repository stays standard-library-only, so
the venv is needed only for conversion work.

Verified on the reference machine, 2026-09-15: a MIL program converts (95 passes),
saves as an `.mlpackage`, loads, and predicts `[3.0, 4.0, 5.0, 6.0]` on both `CPU_ONLY`
and `CPU_AND_NE`. Whether the Neural Engine belongs in a node's engine is still open
(Q8); installing the toolchain does not decide it.

## Node readiness checklist

Run before a cluster run, on each node. These are read-only checks; expected values are
recorded in the [Project Tracker](Project-Tracker) as evidence, not in this wiki.

```bash
sw_vers                      # macOS version — identical across nodes
swift --version              # toolchain — identical across nodes
xcodebuild -version          # Xcode / Metal toolchain
sysctl -n hw.memsize         # unified memory
sysctl -n machdep.cpu.brand_string
df -h /                      # SSD headroom for this node's shard
ping -c 3 <peer>             # reachability, and the latency the all-reduce will see
```

Also verify, once the code exists: identical build version hash, identical model install
digest, and that the node can read its own shard at the expected rate.

## Cross-checks and reference runs

A second, independent implementation is needed to produce golden traces — bit-exactness
has no meaning without a reference (R7, DC-021). Options, none chosen yet:

- a CPU reference path in the sister project,
- a separate reference implementation run on the developer machine,
- a virtualised or remote reference runner for an independent result.

Virtualisation is available on the farm and on the developer machine (a hypervisor on one
Mac, and QEMU elsewhere) if an independent platform is wanted for a cross-check. A
virtualised reference must never be the only evidence for a gate: the gate is passed on
real hardware.

## The sister project as a dependency

Single-node streaming, the install format, the repacker and the golden-baseline habit all
come from **[TinyTitan](https://github.com/Pummelchen/TinyTitan)**. Assumptions this
project makes about that dependency:

- it is installed and working on at least the developer machine before M1 starts,
- its model installs are already verified there,
- its licence obligations are understood before any of its code is reused (R5, DC-013),
- defects found here that belong to it are reported upstream rather than worked around
  (DC-085).
