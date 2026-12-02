<img src="https://raw.githubusercontent.com/Pummelchen/TinyTitan_Datacenter/main/TinyTitanDatacenter.png" alt="TinyTitan Datacenter" height="34">

# Roadmap

Read [current status](https://github.com/Pummelchen/TinyTitan_Datacenter/blob/main/docs/redesign/2026-12-02-current-status.md) and the [Project Tracker](Project-Tracker) for exact evidence and subtask progress.

## Current sequence

| Stage | Outcome | State |
| --- | --- | --- |
| Former implementation | Preserved under `legacy/pre-redesign/` for reference only | **Complete** |
| M0 — Foundations | Core identities and V3 package contracts | **100%** |
| M1 — Containment & Transport | TB4Net-only production ring, discovery, physical collectives, hardware ledgers | **100%** |
| M2 — Metal & Reference | Twelve composed operators, exact five-token EOS parity, KV8 qualification | **100%** |
| M3 — Source & Packaging | Verified SSDAI, deterministic packages, four-node base/BF16/Q4 deployment | **100%** |
| M4 — Phase A Runtime | Qualified K=0 execution, 2.789 tok/s, 3,391 MiB/node, zero swap, checkpoint/resume | **100%** |
| M5-1 — CLI & OpenAI service | Unified commands, telemetry, persistent four-rank HTTP/SSE service | **90% — live completion smoke remains** |
| M5-2 — Predictive prefetch | Implemented, but disabled after measured contention | **60% — not part of current performance claim** |
| M5-3 — MTP & final qualification | Real GPU K=1 and Q4 draft execution; acceptance remains 0% | **65% — useful acceptance and final gate remain** |
| M5-4 — ANE-only prefill | Generalized registry and real layer-3 Q/K/V ANE evidence | **30% — full artifacts/integration remain** |
| M6 — Post-release | LAN control plane, eight-node study, vision-input investigation | **0% — planned** |

## M5 execution order

1. **Restore useful MTP acceptance.** Compare the BF16 draft path layer-by-layer with TT's 86.9%-acceptance implementation. Q4 storage is already exonerated. Prove lossless K=1 before K=2/K=3.
2. **Reduce K=0 overhead.** Collapse remaining synchronization and overlap Metal I/O expert streaming with shared-expert GPU execution. Require paired, output-invariant release improvements.
3. **Deploy ANE-only prefill.** Generate and integrate every required Core ML partition; every executable operation must report ANE placement. CPU/GPU fallback fails this gate.
4. **Qualify the service.** Run a live four-rank `/v1/completions` request, including readiness, detokenization, SSE/error behavior, and clean recovery.
5. **Qualify the release.** Rebuild/attest current `main`, run the fresh full integrated suite, then demonstrate sustained **≥20.0 tok/s at 32K** with verified correctness, zero swap, and ≤5,120 MiB/node in the same configuration.

## Performance honesty

The latest qualified K=0 measurement is **2.789 tok/s**. Historical projections of 8.1–10.4 tok/s and isolated hardware ceilings are not achieved end-to-end throughput. The current 0% MTP acceptance provides no token multiplier.

**TT** means single-Mac TinyTitan. **TTDD** means TinyTitan Datacenter.
