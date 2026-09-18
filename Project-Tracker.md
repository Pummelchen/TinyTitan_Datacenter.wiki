## Current status

| | |
| --- | --- |
| Phase | **P4 — M3** (4 nodes). P0 in progress; M0, M1, M2 gates passed |
| This node | **node4** — four identical Mac mini M2, 8 GB, macOS 27.0, Xcode 27, Python 3.14.7 |
| Farm link | **wired, on a switch.** 1 Gbit Ethernet measured **0.49–0.64 ms** round trip; the mesh VPN path measures **1.4–1.8 ms** and is what node *names* resolve to |
| Tests | **266 Swift, 428 Python**, nothing skipped — the Metal kernel tests run on the node's GPU since `D34` |
| Toolchain | **Swift 6.4** on **Xcode 27**, `swift-tools-version:6.4`, enforced by `tools/check_toolchain.py` |
| Open tasks | **26** — the tables below. Everything closed, and the dated record, are on [News](News) |

**Status vocabulary:** `Planned` · `Next` · `In progress` · `Blocked` · `Done` · `Dropped`.
Task IDs are stable and are never reused. **"Done when" is the evidence**, not the activity. A gate is closed only
by measurement; when this page and a gate disagree, the measurement wins and this page is corrected. A commit that
changes behaviour, the plan or a decision updates the README, the affected wiki page and this tracker in the same
push (**DC-082**).

---

## P0 — Foundation

| ID | Task | Depends on | Done when | Status |
| --- | --- | --- | --- | --- |
| DC-127 | Wire the fused int4 matmul into the expert path, so a resident slab never becomes fp32 — the **precondition for residency**, because a packed slab can only avoid the fp32 materialisation if the matmul consumes the packed form. The obstacle is the interface, not the arithmetic: `WeightSource` exposes only fp32, while `ExpertSlotCache`/`ExpertBank` hold `[Float]` | `D108`–`D110` | A decode step whose expert matmuls run fused with the **trace digest unchanged**, measured lower **alternated on one binary**. Batching per layer is the open part: 640 synchronous dispatches remain | `Open` |
| DC-125 | A **deterministic** regression test for the `StreamHandle` race. `DC-124` was closed on a failure *rate* (3 of 4 → 0 of 5), which is a measurement rather than a test | — | A test that reads one checkpoint's `rowsStreaming` from many threads and asserts the values match the mapped read, so removing the lock turns the suite red rather than the farm flaky | `Open` |
| DC-123 | Take the sister project's decode mechanisms — int4 expert kernels, residency handling, prefetch ring — instead of writing them again, **with the attribution that requires**. Apache-2.0 obliges attribution, not thanks | operator authorisation 2026-09-18 | A file taken from TinyTitan is in the tree with its `NOTICE` and its marks, `check_provenance.py` requires that attribution instead of forbidding it, and the digest is unchanged | `Open` |
| DC-114 | Overlap the exchange wait with the next layer's decode — **one layer** of decoded weights held transiently, not a whole-model cache | DC-117 | A cluster step at or below 3.658 s/step with bit-identity intact, or a measurement showing the wait is too small to hide anything in | `Open` |
| DC-008 | ADR — transport: Thunderbolt bridge vs LAN vs SFP/QSFP, measured latency and bandwidth per hop. The implementation half is done; what remains is the per-hop measurement | DC-009 | The tabled latency and bandwidth come from measurements on the real links, not from the paper | `In progress` |

## P2 — M1: single node, and the operator's precondition

| ID | Task | Depends on | Done when | Status |
| --- | --- | --- | --- | --- |
| DC-117 | **Reach 7 tok/s decode on one node** — the operator's precondition for any further network work. This engine measured **0.230 tok/s** when the row opened and the gap is architectural, not tuning: the expert cache was born and died inside one layer load, the GPU was off, no I/O was hidden, and the per-token matmul ran on one core. Threading has taken it to about **0.55 tok/s** | — | **7 tok/s on this node**, with the engine, the slot count and the configuration named. DC-128 is how this row is now approached | `In progress` |

## P4 — M3: four nodes

| ID | Task | Depends on | Done when | Status |
| --- | --- | --- | --- | --- |
| DC-051 | Per-token synchronisation budget: all-reduce latency per MoE layer against expert-read time. The exchange measured **15.0%** of a step and later **71.5 / 69.5 / 11.2 / 63.1%** across four nodes — a 6× spread between nodes doing identical work, the signature of head-of-line blocking, because `allReduce` receives **sequentially in peer order, blocking** | DC-050 | A per-phase breakdown reconciling the ledger's `exchange_seconds` with the `ff` phase that contains it, and a receive that is concurrent | `In progress` |
| DC-052 | Per-node cache and prefetch tuning at four nodes. `load` is **30.5%** of a cached step and is **not I/O** — the same ~1 G parameters dequantised on every token, 160 times a generation. The decoded-layer cache is bit-identical and works, but **loses on an 8 GB node**, so its default budget is 0 | DC-050 | Cache budget and prefetch depth recorded per node | `Planned` |
| DC-053 | M1's restated claim checked by its own instrument, **and the ≥3× measurement in a quiet window** | DC-114 | Every frozen prompt IDENTICAL in both the checkpoint and the install forms, and a ≥3× cluster ratio measured with the farm quiet | `In progress` |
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
| DC-085 | Synchronisation with the sister project: track its releases, report cluster-relevant defects upstream. Its int4 is **unsigned with a bias** and its container family is `GTurbo*V1`, so a file from one is not readable by the other — arithmetic rather than opinion, and no defect to report | — | A defect found here has a linked upstream issue where it belongs there | `Planned` |

---

## The Datacenter port

The objective moved from grinding this engine to 7 tok/s **to taking the sister project's single-node runtime and
putting this repository's distribution on top of it** (`D122`, `D123`, `D135`). The reference already has a decode
service with a framed wire protocol on a Unix socket; what it lacks is **any notion of a node, a peer, ownership
or a plan** — a grep for `shardPlan|nodeID|nodeId` across its Swift tree returns nothing. That is this
repository's contribution, and these rows are it.

| ID | Task | Depends on | Done when | Status |
| --- | --- | --- | --- | --- |
| DC-128 | **Build the 4-bit `qwen36` install and measure single-node decode at the reference's own configuration.** The reference is **7.075 tok/s at a 3 GB expert cache**; `TinyTitanCLI` has **no `--ram`**, and the equivalent is **`--expert-cache-slots 40`** (40 × 1,818,624 B × 40 layers ≈ 2.91 GB). The install is **two steps** — `prepare_agentworld.py` writes an affine snapshot, `TinyTitanRepack` makes the `.gturbo` the CLI loads — and does not fit on an 8 GB node beside its own 67 GB source (`D159`) | DC-129 | A median over repeated runs at `--expert-cache-slots 40` on this node, **naming the engine (Metal) and the slot count**, compared against 7.075 tok/s and no other point on that curve | `Blocked` |
| DC-129 | **Farm access.** This session runs on **node4**; `node1`–`node3` answer on ssh:22 but **refuse authentication**, and macOS Local Network privacy stops this application opening **any** `192.168.x.x` connection, so node4 cannot initiate to a LAN peer either | operator | Credentials (or a key in `authorized_keys`) for node1–node3, **or** Local Network permission for this session's application — and a verification that node4 can reach a peer | `Blocked` |
| DC-130 | **Measure the wired switch, not the Wi-Fi pair.** Every throughput figure in `D165`/`D166`/`D168` rests on a **40 MB/s** link and a **15.0 ms** round trip measured to `macbook-ab`, which is **on Wi-Fi**; the farm is wired, where gigabit is ~125 MB/s and the round trip should be sub-millisecond | DC-129 | Round trip and throughput measured **node-to-node on the switch**, and `D158`'s per-layer-exchange conclusion re-derived from them — its justification was a Wi-Fi number | `Blocked` |
| DC-131 | **Wire the shard plan into the expert path: filter the routed expert set by ownership before planning.** An expert owned by a peer is not a slow read but work belonging to another machine, and marking it a miss would leave it occupying a cache slot sized per the routed set, evicting a resident expert this node needs. The seam is one field — `ExpertCachePlan.misses` | DC-132 | A decode on a sharded node whose **owned** experts read from local disk, whose peer-owned experts are satisfied by the exchange, and whose **trace digest is unchanged** | `Open` |
| DC-132 | **Carry the expert exchange over the LAN peer channel.** The data and wire layers exist and are tested: the plan with slots preserved, the replicated set, the **fp32** exchange frame (`D168`: a narrower encoding rounds the partials and the fixed-order fp32 sum stops being bit-identical), and the peer channel over a `(input, output)` pair that is a Unix socket or TCP without the channel knowing which | — | A contribution computed by one node, carried to another, and summed in **slot order** into a digest identical to the single-node forward | `Open` |
| DC-133 | **Choose the replicated expert set for the 4-node plan.** Replication is the only lever that reaches the throughput target *without* breaking bit-exactness, and the plan format now carries it. On the wired switch the estimate is **~64 replicated experts at 116 MB/node** for ~21.8 tok/s, against **19.6 tok/s with none** — both figures arithmetic, not measurement | DC-130 | A chosen set, in the agreed plan, with its memory cost measured against the reference's own 3 GB expert-cache optimum rather than assumed to fit beside it | `Planned` |
| DC-134 | **Four-node run: bit-identical to single-node, and measured.** The target is **≥3× the 7.075 tok/s reference** across node1–node4 | DC-128, DC-131, DC-132, DC-133 | A four-node forward whose `trace_diff` against the single-node result is **IDENTICAL**, and a tok/s ratio measured with the farm quiet and the configuration named | `Planned` |

---

## Risks and traps

Only live risks are listed; resolved ones are in the decision records.

| ID | Risk | Handling |
| --- | --- | --- |
| R2 | **The exchange may cost more than the reads it hides.** | `DC-051` measures the budget at four nodes before any scaling claim. `D165`–`D169` have since done the arithmetic: the wire carries **fp32** and a per-layer exchange is only viable on a **wired** link, which needs measuring (`DC-130`) |
| R3 | **8 GB per node bounds what is resident.** Dense backbone, shared expert, KV state and expert cache all have to fit beside macOS. | Shard policy and model choice are constrained by measured resident cost, not intent. Replication (`DC-133`) spends this budget directly and must be measured against the 3 GB cache optimum |
| R4 | **Transport reality versus documentation.** The farm has two paths — 1 Gbit Ethernet at **0.49–0.64 ms** and a mesh VPN at **1.4–1.8 ms** — and node *names* resolve over the VPN, so a run that binds what a host name resolves to **silently takes the slow path**. No Thunderbolt bridge is configured on any node despite two ports each. | `DC-008` records the measurements and the chosen transport. **`D170` adds**: node names resolve to **Tailscale** addresses (`100.x`), which is how every command in this session has reached the farm — the LAN path has never been exercised between these nodes |
| R7 | **A guard's configuration is live only when its process is restarted.** `D140` fixed the disk watchdog's pattern list and the fix was not in the running process; the same class bit twice more (`D132`, `D148`). | The restart is part of the fix, not an afterthought, and a marker is read before it is cleared |
| R9 | **Public-repository hygiene.** This wiki and the repository are public: credentials, addresses, access paths and model-access keys must never be written down. | Node names are labels (node1…node4) and nothing else identifies a machine; the Testbed page records hardware class, measurements and roles only (`DC-083`) |
| R10 | **Bit-identity across shard counts does not follow from "accumulate in fp32".** Pre-summing a node's own experts changes the association order: **11185 of 20000** random top-8 draws (56%) sum differently by 1 ULP. | The reduction must be canonical **by construction**. Measured in the reference (`D154`): its reduce is a fixed **k = 8** kernel that zero-pads unused slots, so a node contributes into its **own slots** and the sum order is preserved — which is why the ported plan returns slots rather than a filtered list |
| R11 | **bf16 router logits flip the top-k set.** Over 20,000 random 256-way routers, **922 (4.61%)** changed the top-8 index set. One flipped index diverges the output completely while per-tensor MSE still looks healthy. | Resolved as `D5`: router logits, normalisation, comparison and top-k run in **fp32** with an explicit ascending-expert-id tie-break on both sides. The I3 assertion is a separate test from any numeric tolerance and needs a fixture whose logits sit within 1 ULP, or it cannot fail |

## Open questions

| ID | Question | Answered by |
| --- | --- | --- |
| Q6 | Does "unlimited nodes" mean N is bounded by experts-per-layer divided by k, or is expert duplication allowed? **`D166` makes this live rather than theoretical**: replication is now the lever that reaches the throughput target, so duplication is not only allowed but required. What is open is the *set* and its memory cost | DC-011, DC-050, DC-133 |
| Q8 | Is Core ML / Neural Engine prefill part of a node's engine, and if so where is the sidecar produced and verified? The conversion toolchain is installed but installing it decides nothing | DC-033, DC-061 |
| Q9 | **Why 2,218 expert requests for a five-token prefill?** That is 221.8 per token against 8 experts × 40 layers = 320 selections. De-duplicating within a layer would land below 320, but that is an inference — settle it by counting distinct experts per layer in the mixture | DC-034 |
| Q10 | **Which node owns which expert, and does the plan survive contact with real routing?** The contiguous 4-node plan gives each node 64 of 256 experts, but the routed top-8 will favour some experts over others, and the exchange volume depends on how often a routed expert is **not** ours. The reference has routing statistics but no plan to compare them against | DC-131, DC-133 |
