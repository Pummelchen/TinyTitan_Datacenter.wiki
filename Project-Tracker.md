<img src="https://raw.githubusercontent.com/Pummelchen/TinyTitan_Datacenter/main/TinyTitanDatacenter.png" alt="TinyTitan Datacenter" height="34">

# Project Tracker

One page for everything that is *not* finished: planned work, decisions still open,
risks and traps, and the record of what was closed and how. It is the authoritative
status of the project; the [Roadmap](Roadmap) is the plan, and the
[Architecture](Architecture) page is the design.

This page is engineering-facing. Nothing here is a promise, a roadmap commitment or a
supported feature — and at the time of writing **no source code exists at all**. Every
claim carries the evidence it came from, and anything unmeasured says so.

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

## Current status

| | |
| --- | --- |
| Phase | **P1 — M0** (M0a complete; the IR and its first importer are in place) |
| Milestone | **M0**, staged: **M0a done, and the engine now matches the contract end to end including generation**; M0b (Qwen3.5-2B bf16 bit-exact) and M0c (4-bit) remain |
| Tasks | 61 total · 20 done · 2 in progress · 1 next · 38 planned · 0 blocked |
| Language standard | **Swift 6.4** with `swift-tools-version:6.4` on **Xcode 27**, Swift 6 language mode (DC-014); **Python 3.14** (DC-016) |
| M0 model | Dense **Qwen3.5-2B** (Apache-2.0, revision `15852e8c…`) — 24 layers, **18 Gated DeltaNet + 6 full attention**; the harness-validation model is Qwen3-1.7B (DC-020, DC-027, D1) |
| Farm | Four identical Mac mini M2, 8 GB each, macOS 27.0, Xcode 27, Python 3.14.7, Docker and QEMU on every node; one node also has a hypervisor (DC-017) |
| Development link | 1 Gbit Ethernet segment: **0.49–0.64 ms** round trip measured; the node names resolve over a mesh VPN instead, at **1.4–1.8 ms** (R4, DC-008) |
| Public surface | README, LICENSE, logo, wiki (this page + 6 others), `AGENTS.md`/`CONTRIBUTING.md`/`SECURITY.md`, issue and pull-request templates, twelve repository topics, the seven phase milestones, and `docs/` (decision record, two reference contracts, the trace-format spec) |
| Code | The IR layer in Swift (`sources/DatacenterIR`, both importers) with **21 tests**, the engine in Swift (`sources/DatacenterEngine`: the contract's ops, the Gated DeltaNet kernel, the safetensors reader, the IR-driven `qwen3` forward, greedy generation, the trace writer) with **24 tests**, plus the M0 harness in `tools/` — including the transcribed Gated DeltaNet — with **80 Python tests**. Both Swift suites and the Python suite run in CI on every push; the checkpoint-dependent end-to-end gate runs where the checkpoint is |
| Next focus | DC-029 (M0b): the same bit-exactness on the pinned Qwen3.5-2B, conventional layers first and the Gated DeltaNet after — plus the frozen prompt set DC-026 needs |

## Phases at a glance

| Phase | Milestone | Objective | Gate | Status |
| --- | --- | --- | --- | --- |
| P0 | Foundation | Decisions, harnesses and conventions | ADRs, harness spec and conventions written | `In progress` |
| P1 | M0 | Staged: harness (M0a), Qwen3.5-2B bf16 (M0b), 4-bit (M0c) | Bit-matches reference golden traces at each stage | `In progress` |
| P2 | M1 | Qwen3.6-35B-A3B, single node, 4-bit, SSD-streamed | Correct output + recorded tok/s baseline | `Planned` |
| P3 | M2 | 2 nodes, expert-parallel | Bit-identical to M1 | `Planned` |
| P4 | M3 | 4 nodes | ≥3x the M1 tok/s | `Planned` |
| P5 | M4 | DeepSeek-V4.1-Flash | Matches reference at 128K context | `Planned` |
| P6 | M5 | Qwen3.8-Flash-Next | Same protocol as M4 | `Planned` |

## P0 — Foundation

Decisions that are expensive to reverse. Each ADR records the alternatives considered
and why the others were rejected.

| ID | Task | Depends on | Done when | Status |
| --- | --- | --- | --- | --- |
| DC-001 | Bootstrap the wiki: Home, Roadmap, Project Tracker, Architecture, Testbed, Glossary, navigation and footer | — | The wiki pages exist and every internal link resolves | `Done` |
| DC-002 | README correction pass: the `Shard` codename in the thesis paragraph, the stale `NVMAI/TinyTitan` reference, the `Thunderbold`/`Macs Minis` typos, and the Qwen target-version mismatch between "Target models" and M1 | — | The README is internally consistent and names only existing projects | `Done` |
| DC-003 | Repository scaffolding: `.gitignore`, `AGENTS.md`, `CONTRIBUTING.md`, `SECURITY.md`, issue and PR templates, repository topics, and GitHub milestones mirroring the phases | — | Files exist on `main`; the GitHub milestones match this table | `Done` |
| DC-004 | CI gates: the Markdown link check and the tools suite now; a job carrying the pinned reference stack so the capture tests run instead of skipping; Swift build, lint, test and the release gate once code exists | — | A workflow runs on push and fails on a broken link, a failing tool test, or (later) a failing gate | `In progress` |
| DC-005 | ADR — deterministic reduction contract: fixed reduction order, fp32 accumulation, and the all-reduce shape | DC-009 | An ADR states the contract and the test that pins it | `Planned` |
| DC-006 | ADR — bit-reproducibility test protocol: N-node vs 1-node byte comparison, discrete index sets, capture points, artifact format | DC-007 | The protocol is written and implementable by the diff harness | `Done` |
| DC-007 | Golden-trace harness specification: trace schema, per-layer capture points, storage layout, diff tooling, zero tolerance | — | A spec exists that M0 can be implemented against | `Done` |
| DC-008 | ADR — transport: Thunderbolt bridge vs LAN vs SFP/QSFP, measured latency and bandwidth per hop, and whether the bridge is mandatory | — | An ADR carries measurements, not assumptions | `Planned` |
| DC-009 | ADR — all-reduce wire protocol: framing, dtype, timeouts, retries, node-failure semantics | DC-008 | An ADR defines the protocol precisely enough to implement | `Planned` |
| DC-010 | ADR — model IR schema: tensor role taxonomy, role-based dispatch, importer contract, transform-pass interface | — | An ADR defines the IR; importers are pure name-to-role maps | `Done` |
| DC-011 | ADR — shard policy data format: per-layer expert assignment, dense replication, versioning, compatibility check | DC-010 | An ADR defines a versioned, shareable policy format | `Planned` |
| DC-012 | Repository layout and SwiftPM target plan, consistent with the sister project's conventions | DC-010 | The layout is written down before the first target is added | `Done` |
| DC-013 | Licence and provenance review: the sister project is Apache-2.0, this repository is MIT | — | The reusable units, their licence obligations and the NOTICE requirement are recorded | `Next` |
| DC-014 | Language standard recorded and applied: **Swift 6.4**, `swift-tools-version:6.4`, Swift 6 language mode, on **Xcode 27**. Supersedes the earlier 6.3.3 target | — | `AGENTS.md`, `CONTRIBUTING.md` and the Testbed page state the same standard | `Done` |
| DC-015 | Language-feature register: which upcoming features are enabled, which are deliberately not, and the diagnostic cost of each, measured from the real manifest | DC-012 | A measured register exists, in the shape of the sister project's `docs/swift-language-standard.md` | `Planned` |
| DC-016 | Core ML tooling installed and verified: `coremltools` **9.1.dev1** on CPython **3.14.7** in the project venv, pinned in `tools/requirements-coreml.txt` | — | A MIL program converts, saves, loads and predicts on `CPU_ONLY` and on `CPU_AND_NE` | `Done` |
| DC-017 | Farm inventoried from this checkout: every node's model, chip, memory, macOS build, SSD headroom and toolchain, plus the measured latency of each available network path | — | The inventory is in the Testbed page and every node answered over SSH | `Done` |
| DC-018 | Node provisioning: the same build of this project and the same verified model install on every node, checked against the readiness checklist before a cluster run | DC-012 | Two nodes then four nodes pass the checklist with matching version and install digests | `Planned` |
| DC-019 | Interconnect, storage and memory baselines measured, and the three target models' configurations verified against their own checkpoints | — | Testbed's measured baselines and Target models' revision-anchored table exist | `Done` |
| DC-036 | A Swift gate that actually runs on a clean machine: GitHub's hosted macOS images carry Xcode 26.x (newest Swift 6.3.3) while the project standard is 6.4 on Xcode 27, so today the gate runs locally on the farm and CI reports the gap | DC-004 | `swift build && swift test` passes on a runner the project does not own | `Planned` |

**DC-002 closed** on 2026-09-15: all four README findings are fixed — the `Shard` codename
(naming settled as TinyTitan Datacenter by D7), the stale `NVMAI/TinyTitan` reference, the
`Thunderbold`/`Macs Minis` typos, and the target-model list, which now names the three
models the wiki verified rather than two "Editions".

**DC-004 status**: the Markdown link gate is live — `tools/check_markdown_links.py`,
which checks local links *and* `#anchors` offline, with 18 tests of its own, run by
`.github/workflows/markdown-links.yml` on every push to `main` and on pull requests.
The same job runs the whole tools suite (48 tests). A second workflow,
`.github/workflows/swift.yml`, builds and tests the Swift package on a clean macOS
runner — and it immediately earned its place by failing: **GitHub's `macos-26` image
carries Xcode 26.0 through 26.5 and no Xcode 27, so the newest toolchain available there
is Swift 6.3.3**, while the project standard is 6.4. The job now prints the toolchain,
gates when it is 6.4 or newer, and otherwise warns by name; it switches itself on when an
image ships Xcode 27. Until then the Swift gate runs locally on the farm, which is why
that gap is `DC-036` and not a footnote. The tools runner also has no torch, so eleven
capture tests **skip** there.

## P1 — M0: staged, dense Qwen3.5-2B and its harness

The harness is proven before the model, and the model is proven in the order that keeps one
variable at a time (D1):

| Stage | Model | What it proves |
| --- | --- | --- |
| **M0a** | synthetic + Qwen3-1.7B (conventional) | the harness works **and can fail** — seeded 1-ULP, transposed-tensor and flipped-top-k fixtures are each located |
| **M0b** | Qwen3.5-2B, bf16 | the real architecture bit-exact, conventional path first, Gated DeltaNet second |
| **M0c** | Qwen3.5-2B, 4-bit | the quantization/transcode path as a separate variable, with I5 provenance |

| ID | Task | Depends on | Done when | Status |
| --- | --- | --- | --- | --- |
| DC-020 | Choose and pin the M0 model: **Qwen3.5-2B** (Apache-2.0) at revision `15852e8c…`, 24 layers of which 18 are Gated DeltaNet; Qwen3-1.7B retained as the M0a harness model | — | The model, revision and licence are recorded, and the architecture is verified from the checkpoint rather than the card | `Done` |
| DC-027 | Reference contracts for both M0 models: the official implementation read at a pinned tag, every dtype boundary and op order recorded, the easy-to-miss details named | — | `docs/reference-qwen35-2b.md` and `docs/reference-qwen3-dense.md` exist, cite file and line per fact, and no op has to be guessed | `Done` |
| DC-028 | **M0a**: capture and diff harness, proven able to fail — synthetic fixtures (1-ULP perturbation, transposed tensor, flipped top-k) plus an end-to-end bit-match on the conventional model | DC-007, DC-021 | Every seeded defect is located to the exact tensor and index; the conventional model matches | `Done` |
| DC-029 | **M0b**: Qwen3.5-2B bf16 bit-exact, layer by layer, conventional path first and the Gated DeltaNet layers after | DC-028, DC-022 | Zero differing bytes per layer against the pinned reference | `In progress` |
| DC-021 | Reference runner that emits golden traces for the pinned model, layer by layer with fp32 compute and memory-mapped weights (D3, D6) | DC-020 | Traces are reproducible across two runs on the reference | `Done` |
| DC-022 | IR importer for the M0 models (name-to-role mapping only), text tower only — non-text tensors are filtered by a **declared** prefix | DC-010, DC-020 | Every source tensor maps to a declared role or is excluded by name; unmapped tensors fail loudly | `Done` |
| DC-023 | Minimal single-node forward pass, driven by the IR, accumulating in the order `tools/ordered_reference.py` states (the bit-exactness contract) | DC-022 | The model generates coherent text on one Mac | `Done` |
| DC-024 | Trace-capture harness (per-layer activations, logits, discrete index sets), recording which delta-rule path produced each trace | DC-007, DC-023 | Traces are written in the specified schema | `Done` |
| DC-025 | Diff harness with bit-exact comparison and first-divergence localisation | DC-024 | A deliberately seeded divergence is located to the exact tensor | `Done` |
| DC-026 | **Gate M0**: on the pinned model, zero differing bytes against the contract on a frozen prompt set, **plus** the renegotiated oracle half — exact discrete decisions and recorded per-tensor closeness against the HuggingFace trace (bit-matching torch is impossible: D3, R13) | DC-029, DC-025 | Zero differing bytes against the contract on the frozen prompt set, and exact discrete agreement with the reference on the same prompts | `Planned` |

## P2 — M1: Qwen3.6-35B-A3B, single node, 4-bit, SSD-streamed

| ID | Task | Depends on | Done when | Status |
| --- | --- | --- | --- | --- |
| DC-030 | Importer for the Qwen3.6-35B-A3B family | DC-010, DC-013 | Role mapping complete; MoE and shared-expert tensors are distinguished | `Planned` |
| DC-031 | Quantization/transcode path — for the M0 model this is stage **M0c** (Qwen3.5-2B at 4-bit, gated separately from the bf16 match so two error sources are never confounded), and for M1 the 4-bit experts of the streaming milestone; the sister project's install format is reused where the licence allows | DC-013, DC-030 | An install is produced from a native checkpoint without a second requantization, and the 4-bit model still matches its reference | `Planned` |
| DC-032 | SSD expert streaming with a bounded per-node expert cache | DC-030 | Resident memory stays inside the configured budget while experts stream | `Planned` |
| DC-033 | Metal kernels for attention, router, MoE and head | DC-030 | Logits match the reference within the agreed protocol | `Planned` |
| DC-034 | Frozen prompt set and single-node throughput baseline | DC-033 | tok/s and the prompt set are recorded as a versioned artifact | `Planned` |
| DC-035 | **Gate M1**: correct output and a recorded tok/s baseline | DC-034 | The baseline is frozen and named as the M2/M3 comparison target | `Planned` |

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
| DC-082 | Documentation sync rule: README, wiki and this tracker updated in the same push as the change | — | The rule is recorded here and applied from 2026-09-15 | `Done` |
| DC-083 | Security posture: raw sockets on a trusted farm network only, nothing exposed beyond the nodes, no credentials or addresses committed | — | The posture is written down and holds for the first cluster run | `Planned` |
| DC-084 | Performance regression guard: recorded baselines re-checked, as the sister project does with golden baselines | DC-034 | A regression is detected by a check, not by noticing | `Planned` |
| DC-085 | Synchronisation with the sister project: track its releases, report cluster-relevant defects upstream | — | A defect found here has a linked upstream issue where it belongs there | `Planned` |

## Risks and traps

| ID | Risk | Handling |
| --- | --- | --- |
| R1 | **Bit-identity may not be attainable on Metal.** Nondeterministic reduction order or driver scheduling can make two runs differ. | The deterministic reduction contract (DC-005) is written before M0, and M0's gate is where the claim is first tested. If it cannot be met, the gate is renegotiated **in this tracker, with the measurement that forced it** — never quietly. |
| R2 | **The all-reduce may cost more than the reads it hides.** One reduction per MoE layer against tens of expert reads: if synchronisation is not small relative to the read time, scaling flattens and the 4–10x thesis is wrong. | DC-051 measures the budget at four nodes before any scaling claim is made. |
| R3 | **8 GB per node bounds what is resident.** Dense backbone, shared expert, KV state and expert cache all have to fit beside macOS. | The shard policy and the model choice are constrained by measured resident cost, not by intent (DC-011, DC-032). |
| R4 | **Transport reality versus documentation.** LAN, SFP/QSFP and a Thunderbolt bridge differ in latency and in what macOS permits; a bridge may need elevated entitlements. **Measured 2026-09-15: the farm has two paths — a 1 Gbit Ethernet segment at 0.49–0.64 ms round trip and a mesh VPN at 1.4–1.8 ms — and the node *names* resolve over the VPN, so a run that binds what a host name resolves to silently takes the slow path.** No Thunderbolt bridge is configured on any node, despite two ports each. | DC-008 records measurements and the chosen transport; the README's topology claims are corrected if they do not hold. The all-reduce payload is ~4 KB per MoE layer, so this is a latency question before it is a bandwidth one — which makes the 2.5x between the two paths a first-order number, not a footnote. |
| R5 | **Licence mismatch.** The sister project is Apache-2.0; this repository is MIT. Reusing kernels, the repacker or format code carries Apache-2.0 obligations and a NOTICE. | DC-013 decides what is reused and records the obligation before any reuse. |
| R6 | **Top-k routing versus 1/N slicing.** With k experts selected per token and N nodes, an unlucky slice or routing imbalance leaves nodes idle — and with N greater than experts/k the sharding stops being meaningful. | The shard policy is validated on real routing statistics (DC-011, DC-040), and M3's ratio is the honest test. |
| R7 | **No reference to be exact against.** Bit-matching has no target until a reference implementation is chosen for the M0 model. | DC-020/DC-021 pin the model and the reference before the gate is attempted. |
| R8 | **Scattered reads on one SSD per node.** Sustained throughput on four Mac minis reading expert shards concurrently is not the burst number on one machine. | The M1 baseline is recorded on the same hardware class as the cluster (DC-034). |
| R9 | **Public-repository hygiene.** This wiki and the repository are public: credentials, addresses, access paths and model-access keys must never be written down. | Node names are used as labels (node1…node4) and nothing else identifies a machine; the Testbed page records hardware class, measurements and roles only (DC-083 keeps it that way). |
| R10 | **Bit-identity across shard counts does not follow from "accumulate in fp32".** If each node pre-sums the experts it owns and the partials are then combined, the association order differs from a single-node pass. Measured: **11185 of 20000** random top-8 draws (56%) sum differently — by exactly 1 ULP — under the two orders. The M2 gate would fail on arithmetic alone, with every per-tensor check still green. | The reduction must be canonical *by construction*: nodes exchange their per-expert contributions and every node accumulates in fixed expert-id order, so a single-node pass and an N-node pass perform the same additions in the same sequence. The payload grows to `top-k × 4 KB` (≤ 40 KB) — affordable, since the transport is latency-bound (Testbed). This is a P0/P3 decision, not an implementation detail. |
| R11 | **bf16 router logits flip the top-k set.** I3 says discrete decisions must match exactly and keeps routers at "bf16 or higher". Measured over 20,000 random 256-way routers with **round-to-nearest-even** bf16: **922 (4.61%) changed the top-8 index set**. A concrete pair: fp32 logits 5.363673687 and 5.385571480 both round to bf16 5.375, so the ordering that separates them is gone. One flipped index diverges the output completely while per-tensor MSE still looks healthy. *(Correction, 2026-09-15: an earlier version of this row quoted a pair at 5.424064/5.413122 — those came from mantissa **truncation**, which is not what a bf16 cast does. The rate is unchanged in substance; the example was wrong and is replaced.)* | Resolved as D5: router logits, normalization, comparison and top-k run in **fp32**, with an explicit ascending-expert-id tie-break applied identically on both sides; bf16 or quantized router *weights* are fine because the accumulation is fp32. The I3 assertion is a separate test from any numeric tolerance and needs a fixture whose logits sit within 1 ULP of each other, or it cannot fail — `test_bf16_rounding_reproduces_the_router_hazard` is that fixture. |
| R12 | **M0's model is not the conventional one the milestone was designed around.** D1 chose Qwen3.5-2B, whose first layer is a chunked Gated DeltaNet: the bit-exactness harness would be first exercised against a chunked delta rule with cumulative decay, a depthwise causal conv and a gated norm — the kernel family the brief assigns to M4/M5 — and, if 4-bit lands in the same step, against a new quantization path at the same time. Two independent error sources in the first proof of the harness is how a harness gets quietly distrusted. | The milestone is staged (M0a harness + conventional model, M0b bf16 on the real architecture, M0c 4-bit) so exactly one variable moves at a time; the work is not wasted, because M1's Qwen3.6-35B-A3B is 30-of-40 layers of the same Gated DeltaNet family, and the sister project already runs that family single-node as a comparison point. |
| R13 | **PyTorch's matmul order is not reproducible by any other implementation.** Measured on a real layer's shapes (8×1024 by 512×1024, fp32): an explicitly ordered accumulation differs from torch's in **3544 of 4096 outputs** (mean 17 ULP, max 22587 ULP), while both sit exactly **3.148e-07** from an fp64 computation of the same product. The difference is summation order, not accuracy, and the order belongs to torch's BLAS kernels rather than to the model. A gate defined as "bit-match torch" would fail forever, for a reason that has nothing to do with the engine. | Resolved in D3 by splitting the references: `tools/ordered_reference.py` states the order of every sum and is the bit-exactness target, while the torch trace is the semantic oracle — exact discrete decisions (I3) and per-tensor closeness. The engine's kernels must accumulate in the contract's order (no split-K, no FMA, no reassociation), and I2 compares our implementation to itself. Confirmed on the real model: the ordered forward's logits argmax agrees with torch at every position while the last bits differ from the first matmul onward. |

## Open questions

Decisions that are not yet made. Each one is answered by an ADR or a task above, and the
answer is recorded here even when it is "not yet decided".

| ID | Question | Answered by |
| --- | --- | --- |
| Q1 | Which dense model is M0's target, and which implementation produces its golden traces? | DC-020, DC-021 |
| Q2 | Is the IR a shared component with the sister runtime, or a new one built beside it? | DC-010 |
| Q3 | How does the 1-node M1 baseline run the *sharded* model for a bit-identical comparison — one shard holding every expert, or a separate unsharded path? | DC-006, DC-035 |
| Q4 | What exactly stays resident on each 8 GB node, and what is streamed? | DC-011, DC-032 |
| Q5 | Which transport is mandatory for M2/M3, and does the Thunderbolt bridge need elevated privileges? (Measured: 1 Gbit Ethernet 0.49–0.64 ms vs mesh VPN 1.4–1.8 ms; no bridge is configured — see R4 and DC-017.) | DC-008 |
| Q6 | Does "unlimited nodes" mean N is bounded by experts-per-layer divided by k, or is expert duplication allowed? | DC-011, DC-050 |
| Q7 | Where do golden traces live — in the repository, or in external storage? Trace size decides it. | DC-007 |
| Q8 | Is Core ML / Neural Engine prefill part of a node's engine, and if so where is the sidecar produced and verified? (The conversion toolchain is installed — DC-016 — but installing it decides nothing.) | DC-033, DC-061 |

## Recently closed

| Date | Item | Evidence |
| --- | --- | --- |
| 2026-09-15 | **DC-001** — the wiki was bootstrapped with Home, Roadmap, Project Tracker, Architecture, Testbed and Glossary, plus sidebar and footer navigation | The wiki repository's own history; every internal link resolves |
| 2026-09-15 | **DC-082** — the documentation sync rule was recorded and applies from this date | This page, "How to read this page" |
| 2026-09-15 | **DC-003** — repository scaffolding: `.gitignore`, `AGENTS.md`, `CONTRIBUTING.md`, `SECURITY.md`, issue and pull-request templates, twelve repository topics and the seven phase milestones on GitHub | The files are on `main`; the milestones list as #1–#7 in the GitHub API, each named after a phase |
| 2026-09-15 | README fixes — the stale `NVMAI/TinyTitan` reference (finding 2), the logo that was both committed and hosted from `user-attachments` (finding 4: the README now renders the committed file), and the `Thunderbold` typo | The README diff of the same date; the remainder of DC-002 is listed above under P0 |
| 2026-09-15 | **D1–D7 decided, and `DC-002` closed with them.** The operator chose the M0 model (dense Qwen3.5-2B at 4-bit), kept Qwen3.6-35B-A3B as M1, restricted the reference to the four M2 nodes, and settled the name as TinyTitan Datacenter; the three delegated decisions were taken on evidence — fp32 compute on both sides for the gate, per-expert exchange with ascending expert-id accumulation, fp32 router logits with a documented tie-break | `docs/m0-decisions.md`; the README now names the project and lists the three verified target models, so all four original README findings are fixed |
| 2026-09-15 | **DC-007 and DC-025** — the golden-trace harness exists and is proven able to fail: `tools/trace_format.py` (64-byte-aligned container, a sha256 per tensor, a whole-trace digest, and a refusal if the trace was edited after capture), `tools/trace_diff.py` (first-divergence localisation with the element index and fp32 ULP distance, plus discrete decisions compared separately and exactly), `tools/make_synthetic_trace.py` (a model-free deterministic fixture carrying a per-layer router decision), and **37 tests** that CI runs on every push | `docs/trace-format.md` and the tests themselves: a one-ULP change is located to the element, a *later* change is not reported, a transposed tensor is a shape finding rather than a byte diff, a flipped top-k is caught with every float identical, and a trace edited after capture is refused |
| 2026-09-15 | **Correction: R11's bf16 example was wrong.** It quoted two logits at 5.424064 and 5.413122 collapsing to the same bf16 value; those numbers came from mantissa *truncation*, which is not what a bf16 cast does. Re-measured with round-to-nearest-even over 20,000 random 256-way routers: **922 (4.61%)** flip the top-8 set, e.g. 5.363673687 and 5.385571480 both become 5.375. The conclusion is unchanged — D5's fp32 routers stand — but the evidence is now accurate, and the pair is an executable fixture rather than a sentence | The corrected R11 row, `docs/m0-decisions.md` D5, and `test_bf16_rounding_reproduces_the_router_hazard`. Found by writing the test for a claim that had only been asserted |
| 2026-09-15 | **The reference is now measurable, and it is reproducible.** `tools/trace_capture.py` runs one forward pass with hooks at every layer boundary — fp32 compute, `eager` attention, deterministic algorithms, pinned threads and seed, all recorded in the trace — with a `--tiny` mode that needs no download, which is how the plumbing was settled before a 4.5 GB fetch. Measured on that model: two captures are **bit-identical**, and **one thread versus four produced the same bytes** (still pinned, and re-measured on the real checkpoint, because a fact about a 164k-parameter model is not a fact about 2 B). The same run quantifies what a tolerance would have cost: bf16 differs from fp32 in **every element**, with the absolute divergence growing through the stack (1.2e-4 at the embedding → 2.8e-2 at the final norm) while *relative* error reaches 13285% on near-zero activations — unmeasurable, and blind to a top-k flip. The differ also now **refuses traces from different reference stacks**, which is not theoretical: this machine carries an unpinned `transformers 5.16.1` in its system interpreter beside the venv's pinned `5.17.0` | `docs/m0-decisions.md` D3 and `docs/trace-format.md`; the tests are the evidence — `test_two_captures_are_bit_identical`, `test_thread_count_did_not_change_this_model`, `test_bf16_diverges_from_fp32_everywhere_and_grows_with_depth`, `test_mixed_reference_stacks_are_refused` |
| 2026-09-15 | **M0a is complete: the reference is captured two ways and the ways agree.** `trace_capture.py` gained the layer-by-layer path (`--from-disk`): the model is built on the `meta` device and one decoder layer is loaded, used and released at a time. On the real `Qwen3-0.6B` the resident and streaming paths are **bit-identical** (87 tensors, same digest). On the real M0 model `Qwen3.5-2B` — 18 Gated DeltaNet layers, ~9.2 GB of fp32 weights — **two independent runs are bit-identical** (75 tensors, digest `72793ffc…`) at a peak RSS of **2.78–3.17 GiB**; the resident path could not have produced that trace on this hardware at all. The trace records `delta_rule_path: chunked`, 18 linear-attention layers and `optional_kernels: {causal_conv1d: false, fla: false}`, so a consumer knows the reference used its own PyTorch fallback rather than a fused kernel | `docs/trace-format.md`, `docs/m0-decisions.md` D3/D6, and the runs themselves. The tool also refuses two things rather than guessing: a checkpoint tensor no module claims, and a `tie_word_embeddings: true` config whose shipped `lm_head.weight` differs from `embed_tokens` — which `Qwen3-0.6B` ships separately, so the check was not hypothetical |
| 2026-09-15 | **Three defects found by running the tool, not by reading it.** (1) A forward **pre-hook that returns non-None replaces the module's arguments**, and the weight-loading hook was returning `load_into`'s tensor count — the first real capture failed with an `int` where the hidden state should have been. (2) Assigning a meta tensor to `param.data` is refused by PyTorch's variable hooks, so releasing a layer replaces its parameter table instead of mutating it. (3) The disk path named its determinism record `record`, the same name as its tensor-recording closure, so the manifest tried to serialize a function. All three are fixed, and the first two are now regression-tested (`test_disk_capture_matches_the_resident_capture`, `test_disk_capture_refuses_a_tensor_no_module_claims`) | 48 tests, green under both the pinned venv and the system interpreter |
| 2026-09-15 | **The D1 model verified before anything is built on it** — Qwen3.5-2B is not a conventional transformer (24 layers, **18 Gated DeltaNet + 6 full attention**, depthwise conv k=4, `chunk_size=64`, `beta=sigmoid(b)`, `g=-exp(A_log)·softplus(a+dt_bias)`, gated RMSNorm), it is a vision-language checkpoint whose text tower is the part we need, and it is Apache-2.0. The conflict with M0's purpose is recorded as **R12** and answered with the M0a/M0b/M0c staging | `docs/reference-qwen35-2b.md`, read from `transformers` v5.17.0 (`modeling_qwen3_5.py`, sha256 recorded) at checkpoint revision `15852e8c…` |
| 2026-09-15 | **DC-014** — the project's language standard is **Swift 6.4** on **Xcode 27** (`swift-tools-version:6.4`, Swift 6 language mode); the earlier 6.3.3 line is superseded | `AGENTS.md`, `CONTRIBUTING.md`, the Testbed page and the Architecture stack row; the reference machine reports Apple Swift 6.4 / Xcode 27.0 |
| 2026-09-15 | **DC-016** — Core ML tooling installed: `coremltools` **9.1.dev1** on CPython **3.14.7** in `.venv`, pinned in `tools/requirements-coreml.txt`. It was first installed on 3.13 with the stable 9.0, then moved to 3.14 when the operator set the project's Python standard; 3.14 has no stable coremltools wheel, so the pin is an exact pre-release | The reference machine ran the full round trip on 3.14.7: MIL program → `.mlpackage` → load → predict `[3.0, 4.0, 5.0, 6.0]`, on `CPU_ONLY` and on `CPU_AND_NE` |
| 2026-09-15 | **DC-017** — the farm was inventoried over SSH: all four nodes identical (Mac mini M2, 8 GB, macOS 27.0, Xcode 27, Swift 6.4, Python 3.14.7, Docker running, QEMU present, 81–107 GB free SSD), node 4 being this checkout's machine; both network paths measured, and no Thunderbolt bridge found configured | The Testbed page's Farm inventory, built from each node's own answer rather than from the brief |
| 2026-09-15 | **DC-019** — baselines measured and the target models verified: 4 KB round trip 645 µs TCP / 687 µs UDP against a 515 µs empty ping (latency-bound, not bandwidth-bound); internal SSD 1161 MB/s sequential but **108 MB/s random 16 KB at QD1**; ~2.5 GB reclaimable memory on an idle node; no external NVMe attached; all three target configs fetched from their own checkpoints with revision hashes | Testbed's "Measured baselines" and the Target models page. Each probe was built to fail loudly — the first attempts produced 13 µs round trips (a dead echo server) and 13 GB/s reads (a file that fit in cache), and both were discarded rather than reported |
| 2026-09-15 | **DC-027** — the reference contract was written, first for `qwen3` dense and then, after D1 moved the milestone to Qwen3.5-2B, for that family too: `docs/reference-qwen3-dense.md` (17 steps of a dense layer, all dtype boundaries) and `docs/reference-qwen35-2b.md` (the Gated DeltaNet wiring), both read from `transformers` v5.17.0 with file sha256 recorded at revision `70d244cc` and `15852e8c` respectively. Between them they name the traps the brief warns about rather than leaving them to be guessed: the per-head QK-norm applied before RoPE, the norm casting back to bf16 *before* the weight multiply, softmax as the only fp32 island, rotate-half RoPE with bf16 cos/sin, the tied head, the legacy `rope_theta` key the v5 reference translates but the checkpoint still ships, and the gated norm that activates its gate in fp32 | The documents themselves, cited by line number; `torch==2.14.0` and `transformers==5.17.0` pinned in `tools/requirements-reference.txt` so a trace stays comparable to the build that produced it |

| 2026-09-15 | **The IR is defined, implemented and tested against a real checkpoint (`DC-010`, `DC-012`).** `docs/ir-schema.md` is the contract: the spec file's shape, a closed role vocabulary with a shape contract per role, per-role quantization and sharding tables, provenance, and the seven diagnostics a spec can raise. `docs/repository-layout.md` records the layout. In Swift, `sources/DatacenterIR/` holds the types, the validator and the `qwen3` importer, with 13 tests. The importer was tested against the **real** inventory of `Qwen3-0.6B` — 311 tensors with their shapes, dumped from the safetensors header and committed as a fixture — and maps every one of them, with QK-norm landing on `[headDim]` and not `[hiddenSize]` | The tests are the evidence. A mapping tested only against names we invented would be a mapping of our own assumptions, and this one was written to fail on the real file instead |
| 2026-09-15 | **Swift has a CI job.** `.github/workflows/swift.yml` builds and tests the package on a clean macOS runner and prints the toolchain first, because the manifest asks for `swift-tools-version:6.4` and the runner's version is the one thing that can silently disagree. Also found while writing the manifest: SwiftPM resolves `Sources/`/`Tests/` **case-insensitively** on macOS, so the lower-case directories this repository uses (matching the sister project) would have failed on a case-sensitive filesystem or on a runner — the target paths are now declared explicitly | The workflow itself, and `docs/repository-layout.md` under "Rules that came out of building it" |

| 2026-09-15 | **The Swift gate exists, and its first run found the toolchain gap (`DC-036`).** `.github/workflows/swift.yml` failed with the exact diagnosis it was written to produce: `package 'tinytitan_datacenter' is using Swift tools version 6.4.0 but the installed version is 6.3.3`. A probe step then listed the image's Xcodes — 26.0, 26.0.1, 26.1, 26.1.1, 26.2, 26.2.0, 26.3, 26.3.0, 26.4, 26.4.1, 26.5, 26.5.0 and no 27 — so GitHub-hosted runners cannot build this project at all today. Options weighed: lower the manifest to 6.3 (contradicts the project standard and silently permits an older toolchain), move the gate to a self-hosted runner on the farm (the right long-term answer, needs a registration token and changes the operator's infrastructure), or make the job self-documenting. It now prints the toolchain, gates when it is 6.4+, and otherwise warns by name; it switches itself on when an image ships Xcode 27. Until then the real gate is `swift build && swift test` on the farm | The workflow and its runs; `DC-036` carries the gap |

| 2026-09-15 | **The gate's numeric definition was pinned by a measurement, not by a preference (`DC-006`, `R13`).** Before any kernel was written, the obvious question was asked: can a controlled accumulation reproduce PyTorch's matmul? On a real layer's shapes, an explicitly ordered fp32 sum differed from torch in **3544 of 4096 outputs** (mean 17 ULP) while both sat **3.148e-07** from fp64 — so the difference is summation order, not accuracy, and it belongs to torch's BLAS rather than to the model. M0 therefore has **two references**: `trace_capture.py` (torch) as the semantic oracle, and the new `tools/ordered_reference.py` as the numeric contract, in which every sum has a stated order (ascending index, one product per step, no reassociation, no FMA). Validated on the real `Qwen3-0.6B`: the ordered forward's **logits argmax agrees with torch at every position**, mean |Δ| 8.6e-6 at the final norm, while the last bits differ from the first matmul onward. Finding this *before* the engine exists turned an unachievable gate into a defined one | `docs/m0-decisions.md` D3, `docs/trace-format.md`, and six tests in `tools/test_ordered_reference.py` — including the one that asserts the divergence still exists, so the reasoning cannot quietly expire |

| 2026-09-15 | **The engine's ops reproduce the contract bit-for-bit, in a different language (`DC-023`, first half).** Before writing a forward pass, the question that decides whether cross-language bit-exactness is possible at all was measured: numpy's float32 `sin`/`cos` differ from Swift's in **12–18%** of cases, and Swift's differ from libm's own `sinf`/`cosf` in **~1%** — so `exp` (0/3510) and `pow` (0/64) were safe while RoPE's trigonometry was not. The fix is a contract sentence rather than a tolerance: **transcendentals are computed in double precision and rounded to `Float`**, which agreed in **0 of 6000** samples. `sources/DatacenterEngine` now implements ordered matmul, ordered sum, RMSNorm, silu, sigmoid, softmax, the RoPE tables and rotate-half, and `tools/make_contract_vectors.py` emits golden **bit patterns** that nine Swift tests assert. All 22 Swift tests pass. Audited by mutation, because a gate that cannot fail is not a gate: reversing the accumulation order fails the matmul test, and swapping in native `cosf`/`sinf` fails the RoPE test, while `exp` is provably indifferent (0/3510) — which is exactly why the rule is stated uniformly instead of as a list of exceptions | The fixture and the tests are committed; the measurements are in D3 in `docs/m0-decisions.md` |

| 2026-09-15 | **The engine's forward pass is bit-identical to the contract, on a real model (`DC-023`).** `sources/DatacenterEngine` now reads safetensors (memory-mapped, bf16/f16/f32), builds its spec through the IR importer, runs the `qwen3` dense forward dispatching on **role** rather than tensor name, and writes a trace; `datacenter-trace` is the executable and `tools/check_engine_contract.py` is the one-command gate. On `Qwen/Qwen3-0.6B` at revision `c1899de2…`, 8 tokens: **87 of 87 tensors byte-identical**, whole-trace digest `101195ec6be8839c…` computed independently by each implementation, **7,680,000 bytes of `data.bin` identical**, 5.7 s at `-O`, peak resident set 2.43 GB. The project's own differ agrees. This is the first time the engine's *wiring* — not just its ops — has been checked: a transposed weight or a norm on the wrong side would have left every op-level test green. Two real defects were found by running it rather than by reading it: the safetensors header's `__metadata__` block is not a tensor, and dtype names are upper case in real checkpoints | `tools/check_engine_contract.py` reruns the whole claim; `docs/trace-format.md` records the numbers and the two traps |

| 2026-09-15 | **The engine generates coherent text, and every token matches the contract (`DC-023` closed).** `datacenter-generate` runs greedy decoding — the whole sequence re-run each step, because M0 deliberately has no KV cache and a cache would be a second numeric path before the first one is trusted — and records the generated tokens as a **discrete decision** in the trace. On `Qwen3-0.6B` with the prompt "The capital of France is": the engine produced ` Paris. The capital of Italy is Rome`, **8 of 8 token ids identical to the contract**, and the trace identical (87 tensors, 1 discrete decision, matching digests). This is I3 exercised for real for the first time: the sampled token is the most consequential discrete decision in the model, a 1-ULP logit difference can flip it, and it is compared as an index set rather than as a number. Also fixed en route: `TraceWriter.Discrete` had no public initialiser, so it could not be constructed from another module at all — a library type that only its own module can use is a type with no callers | `tools/check_engine_generation.py` reruns the claim and prints the decoded text; five new tests pin the sampler's window and tie-break, including that two traces differing only in generated tokens have different digests |

| 2026-09-15 | **The `qwen3_5` importer, checked against all 632 tensors of the real checkpoint (`DC-022` closed).** Qwen3.5-2B's text tower is `model.language_model.*` — and only 320 of its 632 tensors are text. The mapping was written from the safetensors header rather than from a reading of the reference, which settled four things the documentation had left open: full attention is exactly `index % 4 == 3` (3, 7, 11, 15, 19, 23); `q_proj` is `[4096, 2048]` because `attn_output_gate` puts the gate in the same tensor as `[query \| gate]`; `A_log` and the Gated DeltaNet's `norm` are stored **fp32** among bf16 neighbours; and **there is no `lm_head` at all**, the embeddings being tied. Two IR changes fell out and both are load-bearing: `attn.q`'s shape contract is now gate-aware, and 312 non-text tensors (297 vision, 15 MTP) are excluded by a *named prefix with a reason* rather than skipped — the tests assert every tensor is either mapped or excluded, because a third category is where a silently unused weight would hide | `tests/DatacenterIRTests/Qwen3_5ImporterTests.swift` (8 tests) and the 47 KB inventory fixture; `docs/reference-qwen35-2b.md` records what the checkpoint settled and, still explicitly, the six things it did not |

| 2026-09-15 | **The Gated DeltaNet is transcribed from the reference, and the transcription is checked against the reference's own function (`DC-029` under way).** Every step of `Qwen3_5GatedDeltaNet.forward:550` and `torch_chunk_gated_delta_rule:301` is now recorded in `docs/reference-qwen35-2b.md` with line numbers: the depthwise conv (kernel 4, **no bias**, left padding 3, silu, truncate), `beta = sigmoid(b)` in the model dtype, `g = −exp(A_log)·softplus(a + dt_bias)` in fp32, the chunked rule itself (padding to 64, `cum_decay`, the `-inf` mask applied **before** the `exp`, the UT transform, the unit-lower-triangular solve, the sequential chunk scan), and the gated norm whose whole point is two orderings — the normalised value is rounded to bf16 **before** the weight multiply and the gate is activated in fp32 **after** it. `tools/ordered_gdn.py` implements it in the contract's order and six tests compare it against `transformers`' actual `torch_chunk_gated_delta_rule` across one chunk, several chunks, a small chunk size, an initial state and the returned final state — the tests pass. One trap caught by reading rather than by running: the attention's output gate is split **per head** (`[tokens, heads, 2·head_dim]` halved along the last axis), not into all queries then all gates; the global reading produces identical shapes and a wrong model. Also fixed: `ordered_matmul` only handled 2-D operands, which the delta rule's per-head contractions exposed | The transcription is in `docs/reference-qwen35-2b.md`; the implementation and its 10 tests are in `tools/ordered_gdn.py` and `tools/test_ordered_gdn.py`. The dense golden vectors are byte-identical after the `ordered_matmul` generalisation, which is the check that the fix did not disturb the qwen3 contract |

| 2026-09-15 | **The Gated DeltaNet layer and this family's RoPE are transcribed and checked against the reference module (`DC-029`).** `Qwen3_5TextRotaryEmbedding` turned out to hold two facts that would have been silently wrong if guessed: `partial_rotary_factor` is **0.25**, so only the first **64 of 256** head dims rotate, and `rope_theta` is **1e7**, not `qwen3`'s `1e6`. `apply_rotary_pos_emb:674` is partial by construction — it rotates the first `rotary_dim` dims and passes the rest through — so a full-head rotation would have been wrong. The multimodal `recomposition_frequencies` machinery is a **no-op for text-only input**, and that is a fact about the caller (`Qwen3_5TextModel.forward:1260` expands `arange(seq)` to four identical grids), recorded with its line numbers rather than as a conclusion. `tools/ordered_qwen35.py` then implements the whole GDN layer and 7 tests compare it against `transformers`' own `Qwen3_5GatedDeltaNet` at 20, 37 and 70 positions — the last spanning more than one chunk — plus conv causality, `softplus`'s threshold and the sign of the decay. A latent bug was found and fixed on the way: the conv loop indexed batch 0 from inside the loop, so a batch of two would have returned the first sequence twice, and shapes hid it | `tools/ordered_qwen35.py`, `tools/test_ordered_qwen35.py`, and the transcription in `docs/reference-qwen35-2b.md`; the whole family's forward is what remains before the Swift kernel |

| 2026-09-15 | **The whole `qwen3_5` text tower now matches the reference model, and doing so found a trap a shape check could not (`DC-029`).** `Qwen3_5RMSNorm:841` is **weight-offset**: its parameter is initialised to **zeros** and the multiply is by `(1 + weight)`, so a zero weight is the identity and a checkpoint's stored values are offsets from one. The same file contains the *ordinary* kind inside the Gated DeltaNet, and the `qwen3` family uses the ordinary kind too — three norms, two conventions. Assuming they agreed gave a **5 % error at layer 0** while every shape stayed right, and it was caught by comparing against the reference module rather than by reading the code. Two independent confirmations are recorded: a fresh module with an all-zero weight returns a non-zero output, and the real checkpoint's `layers.0.input_layernorm.weight` is centred near **zero** (mean 0.0956, min −0.2051, max 1.0859) where a plain weight would be centred near one. `tools/ordered_qwen35.py` now carries the offset convention, and 9 tests check the whole tower against `transformers`' own model: the final hidden state at two seeds, a 70-position sequence spanning a chunk boundary, **every layer individually** so error cancellation cannot hide a wrong one, the tied head's logits and argmax, the partial RoPE's width and pass-through, and the offset itself | `tools/ordered_qwen35.py`, `tools/test_ordered_qwen35_model.py`, and the convention table in `docs/reference-qwen35-2b.md`; next is the same forward in Swift, which needs per-layer weight loading because 2 B parameters do not fit in fp32 on an 8 GB node |

| 2026-09-15 | **The Gated DeltaNet kernel runs in Swift, bit-identical to the contract (`DC-029`).** `sources/DatacenterEngine/GatedDeltaNet.swift` implements the whole layer — the projection, the depthwise causal conv, the per-head gates, the chunked delta rule with its padding and sequential chunk scan, the gated norm and the output projection — and `GatedDeltaNetTests` asserts golden **bit patterns** from `tools/make_contract_vectors.py` for a single-chunk case *and* a **70-position, two-chunk** case, because the scan over chunks only runs in the second. It passes under `-Onone` **and** `-O`: a compiler that contracted `a * b + c` into an FMA would break every invariant here silently, so "optimisation does not disturb the numerics" is a test rather than an assumption. Two real defects came out of the cross-language check: the gate and decay arrays were written once per position instead of once per **head**, and the contract itself carried a second `silu` with a different branch structure, which appeared as a 1-ULP disagreement and is now imported from one place | `sources/DatacenterEngine/GatedDeltaNet.swift`, `tests/DatacenterEngineTests/GatedDeltaNetTests.swift`, and the vectors in `tests/DatacenterEngineTests/Fixtures/contract-vectors.json`. What remains for M0b is the family's whole-model forward in Swift plus per-layer weight loading, since 2 B parameters do not fit in fp32 on an 8 GB node |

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
