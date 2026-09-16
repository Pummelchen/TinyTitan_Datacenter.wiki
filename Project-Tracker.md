<img src="https://raw.githubusercontent.com/Pummelchen/TinyTitan_Datacenter/main/TinyTitanDatacenter.png" alt="TinyTitan Datacenter" height="34">

# Project Tracker

One page for everything that is *not* finished: planned work, decisions still open,
risks and traps, and the record of what was closed and how. It is the authoritative
status of the project; the [Roadmap](Roadmap) is the plan, and the
[Architecture](Architecture) page is the design.

One page for everything that is *not* finished: **open work, decisions not yet taken, risks
and traps**. It is engineering-facing, and nothing here is a promise or a supported feature.

It is the authoritative status of the project: the plan is the [Roadmap](Roadmap), the design
is [Architecture](Architecture), the measurements are in `docs/`, and everything that has
**closed** — with what it cost and what it taught — is on [News](News).

## Current status

| | |
| --- | --- |
| Phase | **P2 — M1** (P0 in progress; **P1's M0 gate passed**) |
| M0 | **Gate passed** — `Qwen/Qwen3.5-2B` revision `15852e8c…`, three frozen prompts, **40,683,520 bytes of trace data identical** to the contract and every discrete decision matching the reference (`docs/m0-gate.md`) |
| M1 | **Gate open, and the sweep has now run.** On the real model at bank sizes 2, 8 and 16 the traces are **byte-identical** (`trace_diff`: 83 tensors, 0 differing elements, 40 discrete decisions), at **1,395 MB read per prefill token**, **7.90 s per token (0.127 prefill tok/s)** and a hit rate of **0.0000 at every size** — structural, because the banks are rebuilt per forward. What remains: a **generation** tok/s baseline (the 0.0191 figure is historical), the **contract comparison under `D11`'s flush** (the digest moved as predicted), and `D12` — may a bank survive a token, and at what total budget |
| Open tasks | **39** across the phases below; closed work and the dated record are on [News](News) |
| Language standard | **Swift 6.4** on **Xcode 27** with `swift-tools-version:6.4` — the only supported toolchain, enforced by `tools/check_toolchain.py`; **Python 3.14** |
| Tests | **105 Swift** (2 skipped — the Metal kernels need a GPU) and **174 Python**, both run on every push |
| Farm | Four identical Mac mini M2, 8 GB each, macOS 27.0, Xcode 27, Python 3.14.7 |
| Development link | 1 Gbit Ethernet: **0.49–0.64 ms** round trip measured; the mesh VPN path measures 1.4–1.8 ms |

## Phases at a glance

| Phase | Milestone | Objective | Gate | Status |
| --- | --- | --- | --- | --- |
| P0 | Foundation | Decisions, harnesses and conventions | ADRs, harness spec and conventions written | `In progress` |
| P1 | M0 | Staged: harness (M0a), Qwen3.5-2B bf16 (M0b), 4-bit (M0c) | Bit-matches reference golden traces at each stage | `Done` |
| P2 | M1 | Qwen3.6-35B-A3B, single node, 4-bit, SSD-streamed | Correct output + recorded tok/s baseline | `In progress` |
| P3 | M2 | 2 nodes, expert-parallel | Bit-identical to M1 | `Planned` |
| P4 | M3 | 4 nodes | ≥3x the M1 tok/s | `Planned` |
| P5 | M4 | DeepSeek-V4.1-Flash | Matches reference at 128K context | `Planned` |
| P6 | M5 | Qwen3.8-Flash-Next | Same protocol as M4 | `Planned` |

## How to read this page

- **Task IDs (`DC-nnn`) are stable and are never reused or renumbered.** A cancelled
  task keeps its ID and is marked `Dropped` with the reason.
- **Status** is one of `Planned` · `Next` · `In progress` · `Blocked` · `Done` ·
  `Dropped`. `Next` means it is the immediate queue, not that it has started.
- **"Done when" is the evidence**, not the activity. A task is done when the named
  artifact or measurement exists, and the row says where it is.
- **A gate is closed only by measurement.** When a status here disagrees with a gate on
  the [Roadmap](Roadmap), the measurement wins and this page is corrected.
- **Documentation sync rule (DC-082).** A commit that changes behaviour, the plan, or a
  decision updates the README, the affected wiki page and this tracker in the same
  push. A tracker row that has drifted from the repository is a defect.


## P0 — Foundation

Decisions that are expensive to reverse. Each ADR records the alternatives considered
and why the others were rejected.

| ID | Task | Depends on | Done when | Status |
| --- | --- | --- | --- | --- |
| DC-004 | CI gates: the Markdown link check and the tools suite now; a job carrying the pinned reference stack so the capture tests run instead of skipping; Swift build, lint, test and the release gate once code exists | — | A workflow runs on push and fails on a broken link, a failing tool test, or (later) a failing gate | `In progress` |
| DC-005 | ADR — deterministic reduction contract: fixed reduction order, fp32 accumulation, and the all-reduce shape | DC-009 | An ADR states the contract and the test that pins it | `Planned` |
| DC-008 | ADR — transport: Thunderbolt bridge vs LAN vs SFP/QSFP, measured latency and bandwidth per hop, and whether the bridge is mandatory | — | An ADR carries measurements, not assumptions | `Planned` |
| DC-009 | ADR — all-reduce wire protocol: framing, dtype, timeouts, retries, node-failure semantics | DC-008 | An ADR defines the protocol precisely enough to implement | `Planned` |
| DC-011 | ADR — shard policy data format: per-layer expert assignment, dense replication, versioning, compatibility check | DC-010 | An ADR defines a versioned, shareable policy format | `Planned` |
| DC-013 | Licence and provenance review: the sister project is Apache-2.0, this repository is MIT | — | The reusable units, their licence obligations and the NOTICE requirement are recorded | `Next` |
| DC-018 | Node provisioning: the same build of this project and the same verified model install on every node, checked against the readiness checklist before a cluster run | DC-012 | Two nodes then four nodes pass the checklist with matching version and install digests | `Planned` |
| DC-036 | A Swift gate that actually runs on a clean machine: GitHub's hosted macOS images carry Xcode 26.x (newest Swift 6.3.3) while the project standard is 6.4 on Xcode 27, so today the gate runs locally on the farm and CI reports the gap | DC-004 | `swift build && swift test` passes on a runner the project does not own | `Planned` |

**DC-004 status**: CI carries the repository's own gates on every push — the Markdown link
gate (`tools/check_markdown_links.py`: local links *and* `#anchors`, offline), the table gate
(`tools/check_markdown_tables.py`, over the repository **and** this wiki) and the whole tools
suite. The Swift workflow (`.github/workflows/swift.yml`) **fails** on a runner that cannot
meet the project toolchain instead of warning and skipping (`DC-103`): GitHub's `macos-26`
image carries Xcode 26.0–26.5, so that job is red by design until an image ships Xcode 27,
and the Swift gate runs locally until then. The tools runner has no torch, so the capture
tests **skip** there.


**Closed in this phase:** DC-001 Bootstrap the wiki: Home, Roadmap, Project Tracker, · DC-002 README correction pass: the Shard codename in the · DC-003 Repository scaffolding: .gitignore, AGENTS.md, · DC-006 ADR · DC-007 Golden-trace harness specification: trace schema, · DC-010 ADR · DC-012 Repository layout and SwiftPM target plan, consistent · DC-014 Language standard recorded and applied: Swift 6.4, · DC-015 The Swift language-feature register: which upcoming · DC-016 Core ML tooling installed and verified: coremltools · DC-017 Farm inventoried from this checkout: every node's · DC-019 Interconnect, storage and memory baselines measured, · DC-037 M1's numeric contract: the mixture of experts · DC-038 Expand the key and query heads up to the value head. Evidence on [News](News).

## P1 — M0: staged, dense Qwen3.5-2B and its harness

The harness is proven before the model, and the model is proven in the order that keeps one
variable at a time (D1):




**Closed in this phase:** DC-020 Choose and pin the M0 model: Qwen3.5-2B (Apache-2.0) · DC-027 Reference contracts for both M0 models: the official · DC-028 M0a: capture and diff harness, proven able to · DC-029 M0b: Qwen3.5-2B bf16 bit-exact, layer by layer, · DC-021 Reference runner that emits golden traces for the · DC-022 IR importer for the M0 models (name-to-role mapping · DC-023 Minimal single-node forward pass, driven by the IR, · DC-024 Trace-capture harness (per-layer activations, logits, · DC-025 Diff harness with bit-exact comparison and · DC-026 Gate M0: on the pinned model, zero differing bytes. Evidence on [News](News).

## P2 — M1: Qwen3.6-35B-A3B, single node, 4-bit, SSD-streamed

| ID | Task | Depends on | Done when | Status |
| --- | --- | --- | --- | --- |
| DC-033 | Metal kernels for attention, router, MoE and head | DC-030 | The mixture kernels and the family assembly are done: the engine runs the tiny `qwen3_5_moe` checkpoint **bit-for-bit** against the contract, router decisions included. Metal remains **Landed since:** the `int4` row read decodes one expert instead of the whole stack — one expert of eight reads 1184 of 9472 bytes, measured | `In progress` |
| DC-034 | Frozen prompt set and single-node throughput baseline | DC-033 | tok/s and the prompt set are recorded as a versioned artifact | `In progress` |
| DC-035 | **Gate M1**: correct output and a recorded tok/s baseline | DC-034 | The baseline is frozen and named as the M2/M3 comparison target | `Planned` |


**Closed in this phase:** DC-030 Importer for the Qwen3.6-35B-A3B · DC-031 Quantization/transcode · DC-032 SSD expert streaming with a bounded per-node expert. Evidence on [News](News).

**Sweep result (2026-09-16).** `capital`'s five tokens at bank sizes 2, 8 and 16 produced three
**byte-identical** traces — `trace_diff` reports 83 tensors, 0 differing elements and 40 discrete
decisions — with identical expert counters at every size: **6,977,224,704 bytes from SSD** (1,395 MB per
token), 2,218 requests, **0 hits**, 13.95 GB decoded in memory, and 39.3–39.9 s of prefill (7.90 s per
token, **0.127 prefill tok/s** — a prefill rate, not the gate's generation baseline). The digest moved
from the pre-`D11` `b8c976c5…` to `b0d382db…` exactly as `D11` predicted. Full numbers and the one
unexplained figure (2,218 requests against 320 selections per token) are in `docs/m1-gate.md`.

## P3 — M2: 2 nodes, expert-parallel

| ID | Task | Depends on | Done when | Status |
| --- | --- | --- | --- | --- |
| DC-040 | Shard planner for 1/N disjoint expert assignment with the dense backbone replicated | DC-011, DC-035 | Two nodes hold disjoint experts; the union is the full expert set | `Planned` |
| DC-041 | All-reduce over the chosen transport: fp32, fixed order, one reduction per MoE layer | DC-005, DC-009 | Reduction completes per layer with a measured latency | `Planned` |
| DC-042 | Cluster bring-up: discovery, handshake, config and version hash agreement, fail fast | DC-009 | A mismatched node is refused before generation starts | `Planned` |
| DC-043 | Node-failure and timeout semantics for a single-user run | DC-041 | A killed node produces a defined, logged outcome rather than a hang | `Planned` |
| DC-044 | Bit-identity gate harness: byte comparison against the M1 baseline plus exact top-k index sets | DC-006, DC-040 | A deliberately flipped top-k index fails the gate | `Planned` |
| DC-045 | **Gate M2** (the project's real gate): 2 nodes bit-identical to the M1 baseline | DC-044 | Bit-identical output and index sets, recorded | `Planned` |


## P4 — M3: 4 nodes

| ID | Task | Depends on | Done when | Status |
| --- | --- | --- | --- | --- |
| DC-050 | Shard planner generalised to N nodes of the same model type | DC-045 | 4 nodes hold disjoint experts; no node is idle per token | `Planned` |
| DC-051 | Per-token synchronisation budget: all-reduce latency per MoE layer against expert-read time | DC-045 | The measured budget explains the achieved scaling | `Planned` |
| DC-052 | Per-node cache and prefetch tuning at four nodes | DC-050 | Cache budget and prefetch depth are recorded per node | `Planned` |
| DC-053 | **Gate M3**: ≥3x the frozen M1 tok/s on the same prompt set | DC-050, DC-052 | The bit-identity gate still passes at four nodes | `Planned` |


## P5 — M4: DeepSeek-V4.1-Flash

| ID | Task | Depends on | Done when | Status |
| --- | --- | --- | --- | --- |
| DC-060 | DeepSeek importer with transcoding of native FP4 experts and FP8 dense weights | DC-045 | No requantization step exists in the path | `Planned` |
| DC-061 | Compressed / sparse hybrid attention and constant-size recurrent state | DC-060 | The model runs at the reference context length | `Planned` |
| DC-062 | MTP speculative decoding parity | DC-060 | Draft and verify match the reference protocol | `Planned` |
| DC-063 | Sparse-attention block-selection exactness check | DC-061 | Selections match the reference exactly, not approximately | `Planned` |
| DC-064 | **Gate M4**: matches the reference at 128K context | DC-063 | The exactness protocol passes at 128K | `Planned` |


## P6 — M5: Qwen3.8-Flash-Next

| ID | Task | Depends on | Done when | Status |
| --- | --- | --- | --- | --- |
| DC-070 | Importer and reference match for Qwen3.8-Flash-Next | DC-064 | Same exactness protocol as M4 | `Planned` |
| DC-071 | Sparse n-gram lookup table handling and per-node sharing | DC-070 | Table lookups are correct and bounded in memory per node | `Planned` |
| DC-072 | Expert-parallel scaling on the 125B-A6B shape | DC-070 | Gate M3's ratio is reproduced or explained on this shape | `Planned` |
| DC-073 | **Gate M5**: matches the reference, same protocol as M4 | DC-072 | Recorded, with the measurement | `Planned` |


## Cross-cutting

| ID | Task | Depends on | Done when | Status |
| --- | --- | --- | --- | --- |
| DC-080 | Shared quantization and shard policy data files, common across model families | DC-011 | One policy file drives more than one family | `Planned` |
| DC-081 | Observability: per-node tok/s, bytes read per token, all-reduce time, cache hit rate | DC-041 | The numbers are visible per node and per layer | `Planned` |
| DC-083 | Security posture: raw sockets on a trusted farm network only, nothing exposed beyond the nodes, no credentials or addresses committed | — | The posture is written down and holds for the first cluster run | `Planned` |
| DC-084 | Performance regression guard: recorded baselines re-checked, as the sister project does with golden baselines | DC-034 | A regression is detected by a check, not by noticing | `Planned` |
| DC-085 | Synchronisation with the sister project: track its releases, report cluster-relevant defects upstream | — | A defect found here has a linked upstream issue where it belongs there | `Planned` |
| DC-090 | **`D12`: does the contract distinguish `+0.0` from `−0.0`?** The whole of `DC-087`'s residue is that sign bit — 5 values across a 40-shape grid, zero on both sides otherwise. The GPU normalises some zero results; the CPU does not. Consistency with `D11` suggests defining it, but it changes what bit-identity means a second time | DC-087 | The tracker states a decided rule, applied on both sides and tested | `Planned` |
| DC-091 | **The slot banks are per-*call*, so M1's measured hit rate of 0.0000 over 2240 requests was structural.** The obvious fix — persist them across tokens — was **made, then reverted by audit**: `expertSlotsPerLayer = 16` is 201 MB per layer, and 40 layers of that is **8.05 GB** against ~4.5 GB usable, so it would have swapped the node during the run it was meant to improve. The fixture cannot see it (its experts are kilobytes). **The real fix needs a total budget** (`D12`): 1.5 GB across 40 layers is **2.98 slots per layer**, not sixteen | DC-034 | A bank whose *total* footprint is asserted against the node's budget, with a fixture test that pins the arithmetic | `In progress` |
| DC-092 | **`D12` — the bank's size — now has a measurement instrument instead of an argument.** 1.5 GB across 40 layers allows 2.98 slots per layer; the literal says 16, which `SlotBudgetTests` reports as an expected failure (8.05 GB against ~4.5 GB). `SHARD_EXPERT_SLOTS=<n>` sweeps the bank for one process, read once as a `static let` because Swift 6 forbids a mutable global, with the parse split out and tested (`"0"`, `"-3"`, `"many"`, `""` all fall back to 16 — a bank of zero would silently disable the cache being measured). **The mechanism is now pinned**: `ExpertSlotCacheTests` proves the bank is bounded (`peakResidentExperts <= 2` for a bank of two), that eviction is **LRU** as the brief requires, and that the hit rate is non-decreasing in capacity — measured at 1->2/48, 2->18/48, 4->26/48, 8->32/48, where 32 and not 48 is the arithmetic of sixteen compulsory first misses (my first assertion got that wrong, not the engine). **The decision now needs a real-model run, not another opinion** | DC-091 | A measured hit rate at more than one bank size, and the size chosen from it | `In progress` |
| DC-087 | **Metal flushes denormals, so a GPU kernel could not be bit-identical — resolved by `D11`** (partly-filled groups: 0 differences in 130 values). **The residue is fully diagnosed: it is the sign of zero.** Every remaining difference is a value that is `+0.0` on one side and `−0.0` on the other (`0x00000000` against `0x80000000`) — 5 cases across the grid, no NaNs left and no arithmetic difference. Part of the residue was also **NaN payloads in the synthetic test data** (two NaNs with different payloads are unequal by bit pattern), and the real install has **0 non-finite scales**, so that half was the fixture's fault, not the kernel's. What remains is a **contract decision** (`D12`): does bit-identity distinguish `±0.0`? | DC-033 | The GPU and scalar unpacks are bit-identical on the whole grid, or the tracker states a decided rule for the sign of zero | `In progress` |


**Closed in this phase:** DC-082 Documentation sync rule: README, wiki and this · DC-088 Per-slab digests, so a reader can verify the expert · DC-089 D11 option 1: flush denormal scales to zero in both · DC-093 WITHDRAWN · DC-094 The spec/config correspondence is a tool with tests · DC-095 The wiki's tables have never been gated in CI, and · DC-086 Uncached reads for model payloads: open the payload · DC-096 Audited the two largest unprobed engine surfaces and · DC-097 The brief's 16 KB alignment is unimplemented, and · DC-098 I6's two gaps are closed, all three items verified. · DC-099 Audited I4 and L2 and found both · DC-100 The M1 sweep is a script that refuses to start, not a · DC-101 The brief's own · DC-102 The public status claim is corrected in all five · DC-103 The toolchain is enforced, not documented: Xcode 27 · DC-104 Corrected the M0 status claim in six documents: M0 is. Evidence on [News](News).

## Risks and traps



## Open questions

Decisions that are not yet made. Each one is answered by an ADR or a task above, and the
answer is recorded here even when it is "not yet decided".



## Later / parked

Ideas that are not scheduled and not promised. They are written down so they are not
lost, and they are not tasks until they get a `DC-nnn` id.

- A `docs/` tree in the repository for runbooks and audit registers, mirroring the sister
  project's split between wiki (user/engineering documentation) and `docs/` (runbooks).
- Package the cluster launcher as a single script that reports per-node readiness before
  a run, in the spirit of the sister project's launcher.
- A public benchmark page once there is a number worth publishing — with the prompt set
  and the hardware named, or not published at all.
- Report the sister project's `SECURITY.md` defect upstream: its private vulnerability
  reporting link points at `github.com/drumih/turbo-fieldfare`, not at TinyTitan. Found
  on 2026-09-15 while writing this repository's own policy; it belongs in the sibling
  tracker or an upstream issue (DC-085).
