<img src="https://raw.githubusercontent.com/Pummelchen/TinyTitan_Datacenter/main/TinyTitanDatacenter.png" alt="TinyTitan Datacenter" height="34">

# Closed decisions and tasks

Rows removed from the [Project Tracker](Project-Tracker) once they were closed. They are kept here so the decision and its evidence stay discoverable; the dated narrative is on [News](News) and the design documents under `docs/redesign/`.

## Closed execution tasks

| Order | Task | Progress | Closing evidence |
| ---: | --- | ---: | --- |
| **Done** | Complete and qualify live four-rank OpenAI `/v1/completions` service | **100%** | 41 focused tests and live idle/failure/recovery gates pass with zero swap |
| **Done** | Run the policy-compliant current-main integrated suite | **100%** | 445 behavioral passes on `684a3401` and re-run green on `eba753fa`; CPU-reference classes excluded by policy |
| **Done** | Localize and fix the third-token decode regression | **100%** | Root cause `c797802e` fused-router norm rounding; fixed in `eba753fa`; exact 5/5 EOS parity on all ranks, deterministic, zero swap |
| **Done** | Re-measure the fixed K=0 warmup-window baseline | **100%** | `a65d519f`: 2.392 tok/s, 47/47 steps, 4,070 MiB/node, zero swap, identical 64-token outputs, no I/O errors; harness regression test and four reports published (`558a2b5e`) |
| **Done** | Localize intermittent distributed `ioFailed(49)` | **100%** | Root-caused to sub-second bound-source loss (`present=0`) on fatal START. `2845feb2` retry passes 29 behavioral tests and four physical runs; run 4 naturally exercised START errno 49 and completed exact output with zero swap |

## Closed decisions

| # | Decision | Evidence |
| --- | --- | --- |
| **D1** | **Closed** — ticket buffer stays opt-in | Measured slower in 4/4 pairs on the `39c298d5`-fixed path (+2.24 to +7.16 ms/token) |
| **D2** | **Closed** — both switches rejected | Miss-wave: mixed on the final binary (+5.21 / −0.54 ms/token with a 5.2 ms candidate swing). Early miss-layer prefetch: +0.09 / −4.40 ms/token at 128 tokens and −0.11 / −0.18 at 512 tokens, both inside the control spread |
| **D4** | **Closed — discarded, not ported** | The stash's ticket-buffer wait path is superseded (ticket sync measured slower in 4/4 pairs) and its HC-norm kernel is unmeasured, so neither passes the retention rule. The stash is kept as history |
| **D5** | **Closed — defaults unified at 3,392** | `run`, `serve` and `ProductionRuntime` now default to the qualified 3,392 budget (4,070 slots); the old 2,880/3,700 defaults were never the measured configuration |
| **D6** | **Closed — retired** | `bin/ttdd-pp` hashes identically to `ttdd-dual-bcb0`; the documented Plan V4 artifact `0a8a8fc1…` is not that file, and the pipeline path is no longer a release candidate. The Plan V4 claim is retired rather than rebuilt |
| **D8** | **Closed — accepted risk (owner decision)** | The owner chose to keep the current node password. It remains in git history; the exposure is limited to the private cluster network. Revisit if the nodes are ever exposed |
| **D9** | **Closed (artifacts)** — promoted ANE sets regenerated | bf16 read path in both exporters (`93d30b3e`), base 15 + aux 2 models per rank stamped with the promoted digests and distributed; full-model ANE remains blocked by the pre-existing curated-set coverage gap (layer-0 HC-up missing), reproduced identically on Q8 → belongs to M5-4 |
| **D12** | **Closed — fixed, 0 failures** | The two QSA failures were a fixture gap (`0b95f6ee`). The four expert-slab `shortRead(835584)` were test isolation: `LZMESHSelection` defaulted to `~/Downloads/TTDD/lzmesh/rankN` for every package, so parity fixtures attached the production sidecar; the node sidecar is now only eligible for packages under the node root (`6c8e41f3`). The ten GDN-oracle assertions differed by exactly one Float16 ULP, below the flat 0.002 bound, so the comparison is now Float16-step-aware. The full suite then exposed 21 more red tests: 18 journal aborts from a required `TTDD_TEST_ROOT` (now defaults to the temp dir, which uncovered a real defect — a flipped key decoded to a default and re-encoded identically, so `readEnvelope` now requires a byte-exact canonical round trip), two ServeCommand expectations stale after the 256 K context change, and one runner assertion stale after growable KV8. Re-verified on `c949b8d4`: DistributedBackend, DistributedBackendAttention, DistributedObservation, LZMESHSelection, PersistentStateJournal, ServeCommand and DistributedProductionRunner — **70 tests, 0 failures**. No test is skipped. |

## Closed MTP subtasks

| Subtask | Progress | Why |
| --- | ---: | --- |
| M5-3.e — Real K=1 draft/acceptance correctness | **Closed — not pursued** | Warm acceptance 20/42 with exact output; L2 K=1 1.395 tok/s vs K=0 3.433. TT streaming evidence says MTP does not help; dropped by owner direction |
| M5-3.f — K=2–3 lossless acceptance | **Closed — not pursued** | K=2/K=3 preserved exact output but were slower than K=0 (23/79 and 23/118 accepted); dropped with MTP |
