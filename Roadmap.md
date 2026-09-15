<img src="https://raw.githubusercontent.com/Pummelchen/TinyTitan_Datacenter/main/TinyTitanDatacenter.png" alt="TinyTitan Datacenter" height="34">

# Roadmap

This page is the plan: what each milestone is, what it delivers, and the **gate** it has
to pass. Status is not tracked here — the live state of every task lives in the
[Project Tracker](Project-Tracker). Terms are defined in the [Glossary](Glossary).

> [!IMPORTANT]
> Nothing on this page is built yet. The repository is in design phase: the gates below
> are the definition of done this project holds itself to, not a schedule.

## Milestones, phases and gates

Each milestone is one phase of the project. A phase ends when its gate passes **on real
hardware, with the evidence recorded** — not when the code exists.

| Phase | Milestone | Objective | Gate (definition of done) |
| --- | --- | --- | --- |
| P0 | Foundation | Decisions, harnesses and conventions that every later phase depends on | The ADRs, the trace/diff harness spec and the repository conventions are written and reviewed |
| P1 | **M0** | Single node, small **dense** model, bf16, through the IR | **Bit-matches the reference golden traces** |
| P2 | **M1** | Qwen3.6-35B-A3B, single node, 4-bit, SSD-streamed | Correct output **and** a recorded tok/s baseline on a frozen prompt set |
| P3 | **M2** | 2 nodes, expert-parallel, dense backbone replicated | **Bit-identical to the M1 baseline** — router top-k index sets included |
| P4 | **M3** | 4 nodes | **≥3x the M1 tok/s** on the same frozen prompt set |
| P5 | **M4** | DeepSeek-V4.1-Flash | Matches the reference at **128K context** |
| P6 | **M5** | Qwen3.8-Flash-Next | Same gate protocol as M4 |

M2 is the real gate for the project: it is the point at which sharding is proven either
to be transparent (bit-identical) or to be a source of silent numeric drift.

## P0 — Foundation

**Objective.** Fix the things that are expensive to change later: the reduction
contract, the trace format, the transport, the IR, and the shard policy format.

**Deliverables**

- Architecture decision records: deterministic reduction contract, transport, all-reduce
  wire protocol, model IR schema, shard policy data format.
- The golden-trace and diff harness specification — what is captured, where, in what
  format, and what tolerance (zero) is applied.
- The bit-reproducibility test protocol: how an N-node result is compared with the
  1-node result, including the comparison of discrete index sets.
- Repository conventions, licence/provenance review, and CI that can enforce the cheap
  gates (Markdown links) before any code exists.

**Gate.** Every decision above is written down, with the alternatives and the reason for
rejecting them, and the harness specification is concrete enough to implement against.

## P1 — M0: single node, small dense model, bf16

**Objective.** Prove the harness before the model. A dense (non-MoE) bf16 model is the
cheapest possible thing to be bit-exact about, so it isolates the trace/diff machinery
from expert routing.

**Deliverables**

- A pinned reference implementation that emits golden traces for the chosen model.
- The IR importer for that model — a pure name-to-role mapping.
- A minimal single-node forward pass on Metal that runs the model through the IR.
- The trace-capture harness and the diff harness, with first-divergence localisation.

**Gate.** The runtime's traces are **bit-identical** to the reference traces for the
pinned model and prompt set, with the diff harness reporting the exact first divergent
tensor when it is not.

**What it does not prove.** Expert routing, sharding, streaming, or 4-bit numerics.

## P2 — M1: Qwen3.6-35B-A3B, single node, 4-bit, SSD-streamed

**Objective.** Reproduce the single-node streaming capability of the sister project
inside this codebase, on the model family that M2 will shard.

**Deliverables**

- Importer for the Qwen3.6-35B-A3B family.
- The quantization/transcode path (native FP8/FP4 checkpoints are transcoded, not
  requantized).
- SSD expert streaming with a bounded per-node expert cache.
- Metal kernels for attention, router, MoE and head.
- A frozen prompt set and a recorded throughput baseline.

**Gate.** Correct output on the frozen prompt set, plus a recorded tok/s baseline. The
baseline and the prompt set are then **frozen** — they are the comparison target for M2
and M3, so changing either afterwards invalidates the later gates and must be recorded
in the tracker.

## P3 — M2: 2 nodes, expert-parallel

**Objective.** Prove expert parallelism is numerically transparent.

**Deliverables**

- The shard planner: disjoint 1/N expert assignment, dense backbone replicated.
- The all-reduce implementation over the chosen transport: fp32 accumulation, fixed
  reduction order, one reduction per MoE layer.
- Cluster bring-up: discovery, handshake, config/version hash agreement, fail fast.
- Node-failure and timeout semantics for a single-user run.
- The bit-identity gate harness.

**Gate.** **Bit-identical to the M1 baseline** — the generated text and the per-layer
tensors match byte for byte, **and** the discrete decisions match exactly:

- router top-k index sets per layer and per token,
- sparse-attention block selections, once a model with sparse attention is in scope.

A green per-tensor MSE check with a differing top-k index set is a **failure**, not a
pass: after the first flipped index the output diverges completely while every
smoothness metric still looks healthy.

## P4 — M3: 4 nodes

**Objective.** Turn a proof into a speedup.

**Deliverables**

- The shard planner generalised to N nodes of the same model type.
- A measured per-token synchronisation budget: all-reduce latency per MoE layer against
  the expert-read time it overlaps.
- Per-node cache and prefetch tuning at four nodes.
- Per-node observability: tokens/s, bytes read per token, all-reduce time, cache hit
  rate.

**Gate.** **≥3x the frozen M1 tok/s** on the same prompt set, with the bit-identity gate
from M2 still passing at four nodes.

## P5 — M4: DeepSeek-V4.1-Flash

**Objective.** Absorb a frontier family whose experts are natively FP4 and whose dense
weights are FP8.

**Deliverables**

- The DeepSeek importer, with **transcoding** rather than requantization.
- Compressed / sparse hybrid attention and constant-size recurrent state.
- MTP speculative decoding parity.
- Sparse-attention block-selection exactness checks.

**Gate.** Matches the reference at **128K context**, on the same exactness protocol as
M2 (tensors bit-exact where the reference is deterministic; discrete selections exact).

## P6 — M5: Qwen3.8-Flash-Next

**Objective.** The second frontier family, and the largest shape in scope.

**Deliverables**

- Importer, reference match, and the sparse n-gram lookup table path.
- Expert-parallel scaling on the 125B-A6B shape.

**Gate.** Same protocol as M4. An IR built around this shape should absorb the next
generation with importer changes only — if it does not, that is a design finding, not a
model problem.

## On ordering

- **Gates are not renegotiable in private.** If a gate turns out to be unattainable, the
  finding and the redefinition are recorded in the [Project Tracker](Project-Tracker)
  with the measurement that forced it. Silently weakening a gate is the one failure this
  project cannot afford, because every later claim is built on it.
- **Cheap before expensive.** M0 exists so the harness is trusted before the model is.
  The harness is what detects a conversion bug versus a scheduling artifact — on these
  models you will need that distinction.
- **Frozen baselines.** M1's prompt set and throughput baseline are frozen artifacts.
  Re-recording them is a documented event with a reason, never a convenience.
- **One sequence, one user.** Throughput work that only pays off under batching is out
  of scope; if a change does not help a single stream, it is not this project.
