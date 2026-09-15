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
| Tasks | 54 total · 5 done · 2 in progress · 1 next · 46 planned · 0 blocked |
| Language standard | **Swift 6.4** with `swift-tools-version:6.4` on **Xcode 27**, Swift 6 language mode (DC-014) |
| Public surface | README, LICENSE, logo, wiki (this page + 5 others), `AGENTS.md`/`CONTRIBUTING.md`/`SECURITY.md`, issue and pull-request templates, twelve repository topics and the seven phase milestones on GitHub |
| Code | none — no source files, no build system; CI runs one gate, the Markdown link check |
| Development link | **1 Gbit Ethernet for now** — a developer limitation, not the design target; Thunderbolt remains the target transport (R4, DC-008) |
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
| DC-016 | Core ML tooling installed and verified: `coremltools` **9.0** on CPython **3.13.15** in the project venv, pinned in `tools/requirements-coreml.txt` | — | A MIL program converts, saves, loads and predicts on `CPU_ONLY` and on `CPU_AND_NE` | `Done` |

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
| R4 | **Transport reality versus documentation.** LAN, SFP/QSFP and a Thunderbolt bridge differ in latency and in what macOS permits; a bridge may need elevated entitlements. **Development currently runs over 1 Gbit Ethernet** — a developer limitation for now, not the design target — so early cluster timing is a floor, not what Thunderbolt would give. | DC-008 records measurements and the chosen transport; the README's topology claims are corrected if they do not hold. The all-reduce payload is ~4 KB per MoE layer, so this is a latency question before it is a bandwidth one. |
| R5 | **Licence mismatch.** The sister project is Apache-2.0; this repository is MIT. Reusing kernels, the repacker or format code carries Apache-2.0 obligations and a NOTICE. | DC-013 decides what is reused and records the obligation before any reuse. |
| R6 | **Top-k routing versus 1/N slicing.** With k experts selected per token and N nodes, an unlucky slice or routing imbalance leaves nodes idle — and with N greater than experts/k the sharding stops being meaningful. | The shard policy is validated on real routing statistics (DC-011, DC-040), and M3's ratio is the honest test. |
| R7 | **No reference to be exact against.** Bit-matching has no target until a reference implementation is chosen for the M0 model. | DC-020/DC-021 pin the model and the reference before the gate is attempted. |
| R8 | **Scattered reads on one SSD per node.** Sustained throughput on four Mac minis reading expert shards concurrently is not the burst number on one machine. | The M1 baseline is recorded on the same hardware class as the cluster (DC-034). |
| R9 | **Public-repository hygiene.** This wiki and the repository are public: host names, addresses, credentials and model-access keys must never be written down. | The Testbed page deliberately records hardware *class*, not instances; DC-083 keeps it that way. |

## Open questions

Decisions that are not yet made. Each one is answered by an ADR or a task above, and the
answer is recorded here even when it is "not yet decided".

| ID | Question | Answered by |
| --- | --- | --- |
| Q1 | Which dense model is M0's target, and which implementation produces its golden traces? | DC-020, DC-021 |
| Q2 | Is the IR a shared component with the sister runtime, or a new one built beside it? | DC-010 |
| Q3 | How does the 1-node M1 baseline run the *sharded* model for a bit-identical comparison — one shard holding every expert, or a separate unsharded path? | DC-006, DC-035 |
| Q4 | What exactly stays resident on each 8 GB node, and what is streamed? | DC-011, DC-032 |
| Q5 | Which transport is mandatory for M2/M3, and does the Thunderbolt bridge need elevated privileges? (Development runs on 1 Gbit Ethernet meanwhile — see R4.) | DC-008 |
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
| 2026-09-15 | **DC-016** — Core ML tooling installed: `coremltools` 9.0 on CPython 3.13.15 in `.venv`, pinned in `tools/requirements-coreml.txt`. CPython 3.14 was rejected because the only wheel there is the `9.1.dev1` pre-release | The reference machine ran the full round trip: MIL program → 95 conversion passes → `.mlpackage` → load → predict `[3.0, 4.0, 5.0, 6.0]`, on `CPU_ONLY` and on `CPU_AND_NE` |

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
