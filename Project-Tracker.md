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
| DC-117 | **Reach 7 tok/s decode on one node** — the operator's precondition for any further network work | — | **MET.** `D178` and `D181`: **7.30 tok/s** (median of two runs, node3 at load 3.6-3.9) and **7.292 tok/s** (median of three, node3 at load 0.95-1.33), on the reference's own install with `TinyTitanCLI --expert-cache-slots 40` (2.83 GB expert cache, the reference's 3 GB equivalent), against the reference's **7.075**. The slot sweep reproduces the reference's non-monotonic curve, peaking at 2.83 GB and collapsing at 4.53 GB | `Done` |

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
| DC-128 | **Build the 4-bit `qwen36` install and measure single-node decode at the reference's own configuration** | DC-129 | **DONE.** The install is built (`prepare_agentworld.py` affine snapshot, then `TinyTitanRepack`) and `--verify-install`ed: 46 files, 20,078,200,501 bytes, every SHA-256 recorded. Measured **7.292-7.30 tok/s**, engine (Metal `TinyTitanCLI`) and slot count (**40** = 2.83 GB) named, median over repeats. `D175` records the transfer and the four files a completeness check caught; `D176`-`D178` the measurement | `Done` |
| DC-129 | **Farm access.** | operator | **DONE.** All four nodes answer, and the session reaches them by name. Two findings worth keeping: node *names* resolve to Tailscale `100.x` while the LAN addresses are `192.168.18.x`, so `ssh nodeN` silently takes the VPN path (`D171`); and node4 cannot open a `192.168.x.x` connection at all under macOS Local Network privacy, worked around by running from the farm nodes (`D172`) | `Done` |
| DC-130 | **Measure the wired switch, not the Wi-Fi pair.** | DC-129 | **DONE, and it reversed the design.** The switch measures **118 MB/s** and a **0.565 ms** median RPC, against the Wi-Fi pair's **40 MB/s** and **14.992 ms** the earlier reasoning rested on. `D158`'s 26x-too-high latency bound was the whole basis for rejecting per-layer exchange, and `D173` re-derives it: per-step **17.3 ms -> 19.0 tok/s** beats per-layer **39.3 ms -> 13.4 tok/s** by 2.3x | `Done` |
| DC-131 | **Wire the shard plan into the expert path: filter the routed expert set by ownership before planning.** | DC-132 | **DONE.** `PreadExpertStreamer.ownedExpertFilter`, applied at the **top** of `makeExpertCachePlan`, so the slot-count check, the eviction choice and the read all see the owned set. `nil` means this node owns everything and the filter is *absent* rather than an identity, so the single-node path is the path it always was. **Verified on the real forward path**, not merely next to it: `encodeDecodeRoutedMoE` -> `planRoutedExperts` -> `planExpertsCached` -> `makeExpertCachePlan`, reachable for every layer via `ModelExpertIO.setOwnedExpertFilter` | `Done` |
| DC-132 | **Carry the expert exchange over the LAN peer channel.** | — | **Arithmetic done and proven; the call site is not.** `ShardReduce` sums zero-padded fp32 partials in slot order and is **exact by construction** - k is fixed at 8, partials are fp32, adding zero is exact, so any partition of the eight slots gives the identical bit pattern (tests assert `bitPattern`, not a tolerance). `ShardExchangeParticipant` asks each peer once per layer and returns their rows; `ShardPeerChannel` and `DecodeTCPSocket` are the wire. The kernel now takes the peer partials (`D180`), and `remote == nullptr` is verified bit-identical on the single-node path (`D181`). **Missing: the blocking round trip in `encodeDecodeRoutedMoE`** (`RealForwardRunner+Decode.swift:1773`) - read `moeActs` back, exchange, build the `[d][8]` buffer, pass it | `In progress` |
| DC-133 | **Choose the replicated expert set for the 4-node plan.** | DC-130 | **DONE, and it corrected the row.** `ShardReplication.replicatedExperts` picks the most-routed experts from **observed** counts, tie-broken by expert index so two nodes cannot disagree, refusing an over-large count rather than clamping. **The sizing in this row was wrong by 40x**: an expert ID is replicated in every layer, so R experts costs `R x 40 x 1,769,472 B` - **R = 64 is 4.53 GB, not 116 MB**, against `D178`'s measured 2.83 GB cache inside 8 GB. `D179` records it, and a test asserts the 4,529,848,320-byte figure so it cannot return quietly | `Done` |
| DC-134 | **Four-node run: bit-identical to single-node, and measured.** The target was **>=3x the 7.075 tok/s reference** across node1-node4 | DC-128, DC-131, DC-132, DC-133 | **CLOSED ON ITS MEASUREMENT, the target renegotiated by the operator (`D186`).** The phase budget is measured: the decode step is **139.6 ms** and only the mixture **divides** - `moe_phase1_hit` 165.0 + `moe_phase1_miss_fixup_phase2` 161.8 + `moe_phase1_2_routed` 113.5 = **440.3 ms, 13.2%** - while `head_logits` 221.1 + `shared_expert` 183.7 + `attn_tail_router` 163.6 = **568.4 ms, 17.0%** is replicated work every node repeats, and ~70% is the host loop sharding does not touch. A perfect, free four-way division gives **1.11x**; `D173`'s measured 17.3 ms exchange takes it to **0.98x**. **The four-node ratio is DERIVED from that measurement, not measured on four nodes** - no four-node run was completed, the call site in `encodeDecodeRoutedMoE` is unwritten, and the farm cannot hold the 19 GB install on all four nodes (node2 has 12 Gi). `D179` also removed the replication lever: R = 64 is 4.53 GB, not the 116 MB an earlier plan assumed. The repository's own `D84`/`DC-107` reached the same conclusion from a four-node run of its own engine (0.93x, then 1.13x, then 1.36x) | **Closed** |
| DC-135 | **The distributed implementation has no remote.** Resolved: the fork is pushed to `TinyTitan_Datacenter` as the branch **`distribution`** (`a701de7`), leaving this repository's MIT **`main`** untouched at `4571baa`. It is a **branch and not a merge** because the fork is derived from **Apache-2.0** TinyTitan while this repository is MIT: Apache-2.0 code may live in an MIT project only if it travels with the Apache-2.0 text and upstream NOTICE, and the branch carries both plus section 4(b) change notices on the six pre-existing files it modifies. Two things were found on the way: the fork was a **shallow clone**, which made the push fail with `did not receive expected object` and meant the earlier bundle was **not** the complete history it claimed - `git fetch --unshallow` fixed both, and the bundle is now 14.8 MB against 5.8 MB | operator | Done. A merge into `main` remains an operator decision, and would want `third_party/TinyTitan/` extended to cover the derived sources (`D100`, `D124`) | **Closed** |

---

## Risks and traps

Only live risks are listed; resolved ones are in the decision records.

| ID | Risk | Handling |
| --- | --- | --- |
| R2 | **The exchange may cost more than the reads it hides.** | **Realised, not merely possible** (`D182`, `D183`): the exchange is exact and on the forward path, but only **13%** of the step is expert work it can divide, so the four-node ceiling is **~1.0-1.1x** against a target of 3x, and `D173`'s 17.3 ms costs more than the division saves. `DC-051` measured the budget before any scaling claim; `DC-130` replaced the Wi-Fi latency the design rested on with the switch's 0.565 ms, and `D179` removed a replication cost that was 40x too low |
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
| Q11 | **What is the ~280 MB/s of per-step disk I/O that the expert path does not account for?** `D191`/`D193` measured the disk doing **1,050-1,171 MB/s** during a decode whose step is **137.8 ms** - about **152 MB per step** - against an idle baseline of 0.12-12.9 MB/s on the same node minutes apart. The engine's own `TINYTITAN_DECODE_IO_TRACE` accounts for **101.0 MiB/token = 106 MB**, which is 64 expert misses x 1,769,472 B plus rounding. So ~**46 MB per step, about 30%, is unattributed**. Candidates, none measured: the prefill's reads landing inside the iostat window (prefill is 1.5 s of an 8.8 s run), the dense payload being re-read rather than held (`SHARD_INSTALL_CACHED` is on by default per `D111`), KV or attention traffic, or iostat's 2-second windowing over a bursty pattern. **The answer decides the next lever**: if it is residency it is removable, and if it is the prefill polluting the window then `D193`'s 820 MB/s achieved rate is itself an underestimate and the read path is closer to its ceiling than it looks | `D191`, `D193` |
| DC-136 | **Reach 21 tok/s: the read-path levers are measured and closed; one factor of two is unexplained.** `D187`-`D197`, twelve rounds, node3 with the reference's install at 40 slots. **Measured:** the decode step is **132.7-137.8 ms** (7.256-7.537 tok/s over five runs); the expert path reads **91.4-101.0 MiB/token**; the disk does **~985 MB/s** in the steady state, of which the expert path is **73%** and ~35 MB/step is unattributed; the device is **~30% occupied** and the host **31-37% of one core**. **The identical demand reads with no compute interleaved run at 1,940 MB/s and at 2,940 MB/s at depth 8** (`D196`, a direct microbenchmark on the install's own layer file with `F_NOCACHE`). **Closed by measurement:** speculative decoding and every MTP knob (the install has no draft head, `D187`); prefetch depth beyond 1, which is **28% worse at depth 8** because depth is *speculative* and wrong guesses cost more than concurrency gains (`D197`); access order, identical scattered or ascending to 0.5% (`D196`); read size, already one whole expert per `pread` (`D193`); and the reader itself, where the serial `pread` is the right choice at this batch size by the repository's own numbers (`D193`). **Open:** why the demand reads achieve **985 MB/s where the same reads achieve 1,940** - a question about what the step does *between* reads, not about the reader. That factor of two is worth ~1.9x on one node if recovered, which is more than every sharding case measured this session combined | `D187`-`D197` | A step time under **68 ms** on node3 with the load, configuration and repeat count named, from making the demand reads overlap the step's compute, or a measurement showing where the half is lost | `Open` |
