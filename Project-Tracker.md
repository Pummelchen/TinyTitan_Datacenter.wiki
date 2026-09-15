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
| Phase | **P0 — Foundation** (the repository is in design phase; no code) |
| Milestone | none started — M0 has not been entered |
| Tasks | 58 total · 8 done · 2 in progress · 1 next · 47 planned · 0 blocked |
| Language standard | **Swift 6.4** with `swift-tools-version:6.4` on **Xcode 27**, Swift 6 language mode (DC-014); **Python 3.14** (DC-016) |
| Farm | Four identical Mac mini M2, 8 GB each, macOS 27.0, Xcode 27, Python 3.14.7, Docker and QEMU on every node; one node also has a hypervisor (DC-017) |
| Development link | 1 Gbit Ethernet segment: **0.49–0.64 ms** round trip measured; the node names resolve over a mesh VPN instead, at **1.4–1.8 ms** (R4, DC-008) |
| Public surface | README, LICENSE, logo, wiki (this page + 5 others), `AGENTS.md`/`CONTRIBUTING.md`/`SECURITY.md`, issue and pull-request templates, twelve repository topics and the seven phase milestones on GitHub |
| Code | none — no source files, no build system; CI runs one gate, the Markdown link check |
| Next focus | the remainder of DC-002, then the P0 decisions DC-010, DC-007 and DC-005 |

## Phases at a glance

| Phase | Milestone | Objective | Gate | Status |
| --- | --- | --- | --- | --- |
| P0 | Foundation | Decisions, harnesses and conventions | ADRs, harness spec and conventions written | `In progress` |
| P1 | M0 | Single node, dense model, bf16 | Bit-matches reference golden traces | `Planned` |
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
| DC-002 | README correction pass: the `Shard` codename in the thesis paragraph, the stale `NVMAI/TinyTitan` reference, the `Thunderbold`/`Macs Minis` typos, and the Qwen target-version mismatch between "Target models" and M1 | — | The README is internally consistent and names only existing projects | `In progress` |
| DC-003 | Repository scaffolding: `.gitignore`, `AGENTS.md`, `CONTRIBUTING.md`, `SECURITY.md`, issue and PR templates, repository topics, and GitHub milestones mirroring the phases | — | Files exist on `main`; the GitHub milestones match this table | `Done` |
| DC-004 | CI gates: Markdown link check now; Swift build, lint, test and the release gate once code exists | — | A workflow runs on push and fails on a broken link or a failing gate | `In progress` |
| DC-005 | ADR — deterministic reduction contract: fixed reduction order, fp32 accumulation, and the all-reduce shape | DC-009 | An ADR states the contract and the test that pins it | `Planned` |
| DC-006 | ADR — bit-reproducibility test protocol: N-node vs 1-node byte comparison, discrete index sets, capture points, artifact format | DC-007 | The protocol is written and implementable by the diff harness | `Planned` |
| DC-007 | Golden-trace harness specification: trace schema, per-layer capture points, storage layout, diff tooling, zero tolerance | — | A spec exists that M0 can be implemented against | `Planned` |
| DC-008 | ADR — transport: Thunderbolt bridge vs LAN vs SFP/QSFP, measured latency and bandwidth per hop, and whether the bridge is mandatory | — | An ADR carries measurements, not assumptions | `Planned` |
| DC-009 | ADR — all-reduce wire protocol: framing, dtype, timeouts, retries, node-failure semantics | DC-008 | An ADR defines the protocol precisely enough to implement | `Planned` |
| DC-010 | ADR — model IR schema: tensor role taxonomy, role-based dispatch, importer contract, transform-pass interface | — | An ADR defines the IR; importers are pure name-to-role maps | `Planned` |
| DC-011 | ADR — shard policy data format: per-layer expert assignment, dense replication, versioning, compatibility check | DC-010 | An ADR defines a versioned, shareable policy format | `Planned` |
| DC-012 | Repository layout and SwiftPM target plan, consistent with the sister project's conventions | DC-010 | The layout is written down before the first target is added | `Planned` |
| DC-013 | Licence and provenance review: the sister project is Apache-2.0, this repository is MIT | — | The reusable units, their licence obligations and the NOTICE requirement are recorded | `Next` |
| DC-014 | Language standard recorded and applied: **Swift 6.4**, `swift-tools-version:6.4`, Swift 6 language mode, on **Xcode 27**. Supersedes the earlier 6.3.3 target | — | `AGENTS.md`, `CONTRIBUTING.md` and the Testbed page state the same standard | `Done` |
| DC-015 | Language-feature register: which upcoming features are enabled, which are deliberately not, and the diagnostic cost of each, measured from the real manifest | DC-012 | A measured register exists, in the shape of the sister project's `docs/swift-language-standard.md` | `Planned` |
| DC-016 | Core ML tooling installed and verified: `coremltools` **9.1.dev1** on CPython **3.14.7** in the project venv, pinned in `tools/requirements-coreml.txt` | — | A MIL program converts, saves, loads and predicts on `CPU_ONLY` and on `CPU_AND_NE` | `Done` |
| DC-017 | Farm inventoried from this checkout: every node's model, chip, memory, macOS build, SSD headroom and toolchain, plus the measured latency of each available network path | — | The inventory is in the Testbed page and every node answered over SSH | `Done` |
| DC-018 | Node provisioning: the same build of this project and the same verified model install on every node, checked against the readiness checklist before a cluster run | DC-012 | Two nodes then four nodes pass the checklist with matching version and install digests | `Planned` |
| DC-019 | Interconnect, storage and memory baselines measured, and the three target models' configurations verified against their own checkpoints | — | Testbed's measured baselines and Target models' revision-anchored table exist | `Done` |

**DC-002 remaining** (deferred by the operator on 2026-09-15, tracked here rather than
fixed silently): the `Shard` codename in the thesis paragraph of the README,
`Macs Minis/Studio's` in the opening line, and the Qwen target-version mismatch between
§Target models and M1.

**DC-004 status**: the Markdown link gate is live — `tools/check_markdown_links.py`,
which checks local links *and* `#anchors` offline, with 17 tests of its own, run by
`.github/workflows/markdown-links.yml` on every push to `main` and on pull requests.
The Swift build, lint, test and release gates land with the code they gate.

## P1 — M0: single node, small dense model, bf16

The harness is proven before the model: a dense, non-routed model isolates trace and
diff machinery from expert routing.

| ID | Task | Depends on | Done when | Status |
| --- | --- | --- | --- | --- |
| DC-020 | Choose and pin the M0 dense model (small, bf16) and its revision | — | The model, revision and licence are recorded | `Planned` |
| DC-027 | Reference contract for M0's model: the official implementation read at a pinned tag, every dtype boundary and op order recorded, the easy-to-miss details named | — | `docs/m0-reference-contract.md` exists, cites file and line per fact, and no op has to be guessed | `Done` |
| DC-021 | Reference runner that emits golden traces for the pinned model | DC-020 | Traces are reproducible across two runs on the reference | `Planned` |
| DC-022 | IR importer for the M0 model (name-to-role mapping only) | DC-010, DC-020 | Every source tensor maps to a declared role; unmapped tensors fail loudly | `Planned` |
| DC-023 | Minimal single-node forward pass on Metal, driven by the IR | DC-022 | The model generates coherent text on one Mac | `Planned` |
| DC-024 | Trace-capture harness (per-layer activations, logits, discrete index sets) | DC-007, DC-023 | Traces are written in the specified schema | `Planned` |
| DC-025 | Diff harness with bit-exact comparison and first-divergence localisation | DC-024 | A deliberately seeded divergence is located to the exact tensor | `Planned` |
| DC-026 | **Gate M0**: bit-match the reference golden traces on the pinned model | DC-021, DC-025 | Zero differing bytes on the frozen prompt set | `Planned` |

## P2 — M1: Qwen3.6-35B-A3B, single node, 4-bit, SSD-streamed

| ID | Task | Depends on | Done when | Status |
| --- | --- | --- | --- | --- |
| DC-030 | Importer for the Qwen3.6-35B-A3B family | DC-010, DC-013 | Role mapping complete; MoE and shared-expert tensors are distinguished | `Planned` |
| DC-031 | Quantization/transcode path, reusing the sister project's install format where the licence allows | DC-013, DC-030 | An install is produced from a native checkpoint without a second requantization | `Planned` |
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
| R11 | **bf16 router logits flip the top-k set.** I3 says discrete decisions must match exactly and keeps routers at "bf16 or higher". Measured: over random 256-way routers, a marginal pair of logits collapsed under bf16 rounding and **the top-8 index set changed within 22 draws** (fp32 chose expert 102 at 5.424064; bf16 rounded it to the same value as expert 85 at 5.413122 and chose 85). One flipped index diverges the output completely while per-tensor MSE still looks healthy. | Router logits are computed, compared and top-k selected in **fp32**, with a documented tie-break rule; bf16 weights feeding an fp32 accumulation are fine, bf16 logits are not. The I3 assertion is a separate test from any numeric tolerance and needs a fixture whose logits sit within 1 ULP of each other, or it cannot fail. |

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
| 2026-09-15 | **DC-014** — the project's language standard is **Swift 6.4** on **Xcode 27** (`swift-tools-version:6.4`, Swift 6 language mode); the earlier 6.3.3 line is superseded | `AGENTS.md`, `CONTRIBUTING.md`, the Testbed page and the Architecture stack row; the reference machine reports Apple Swift 6.4 / Xcode 27.0 |
| 2026-09-15 | **DC-016** — Core ML tooling installed: `coremltools` **9.1.dev1** on CPython **3.14.7** in `.venv`, pinned in `tools/requirements-coreml.txt`. It was first installed on 3.13 with the stable 9.0, then moved to 3.14 when the operator set the project's Python standard; 3.14 has no stable coremltools wheel, so the pin is an exact pre-release | The reference machine ran the full round trip on 3.14.7: MIL program → `.mlpackage` → load → predict `[3.0, 4.0, 5.0, 6.0]`, on `CPU_ONLY` and on `CPU_AND_NE` |
| 2026-09-15 | **DC-017** — the farm was inventoried over SSH: all four nodes identical (Mac mini M2, 8 GB, macOS 27.0, Xcode 27, Swift 6.4, Python 3.14.7, Docker running, QEMU present, 81–107 GB free SSD), node 4 being this checkout's machine; both network paths measured, and no Thunderbolt bridge found configured | The Testbed page's Farm inventory, built from each node's own answer rather than from the brief |
| 2026-09-15 | **DC-019** — baselines measured and the target models verified: 4 KB round trip 645 µs TCP / 687 µs UDP against a 515 µs empty ping (latency-bound, not bandwidth-bound); internal SSD 1161 MB/s sequential but **108 MB/s random 16 KB at QD1**; ~2.5 GB reclaimable memory on an idle node; no external NVMe attached; all three target configs fetched from their own checkpoints with revision hashes | Testbed's "Measured baselines" and the Target models page. Each probe was built to fail loudly — the first attempts produced 13 µs round trips (a dead echo server) and 13 GB/s reads (a file that fit in cache), and both were discarded rather than reported |
| 2026-09-15 | **DC-027** — the M0 reference contract is written: `docs/m0-reference-contract.md` records all 17 steps of a `qwen3` dense layer with their dtype boundaries, from `transformers` v5.17.0 (file sha256 recorded) at model revision `70d244cc`. It names the traps the brief warns about rather than leaving them to be guessed: the per-head QK-norm applied before RoPE, the norm casting back to bf16 *before* the weight multiply, softmax as the only fp32 island, rotate-half RoPE with bf16 cos/sin, the tied head, and the legacy `rope_theta` key the v5 reference translates but the checkpoint still ships | The document itself, cited by line number; `torch==2.14.0` and `transformers==5.17.0` pinned in `tools/requirements-reference.txt` so a trace stays comparable to the build that produced it |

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
