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
| M4 — Phase A Runtime | Qualified K=0 execution, zero swap, checkpoint/resume; 2.789 tok/s / 3,391 MiB is a pre-fix ledger | **100%** |
| M5-1 — CLI & OpenAI service | Unified commands, telemetry, persistent four-rank HTTP/SSE, live failure/recovery | **100% — service scope qualified** |
| M5-2 — Predictive prefetch | Implemented, but disabled after measured contention | **60% — not part of current performance claim** |
| M5-3 — MTP & final qualification | Exact K=1 target sequence on fixed decode; warm useful acceptance is pending | **65% — acceptance and final gate remain** |
| M5-4 — ANE prefill integration | 14 qualified linear stages, HC-down Metal exemption, shared-DOWN/nonlinear/integration gates | **50% — integration and 32K gates remain** |
| M6 — Post-release | LAN control plane, eight-node study, vision-input investigation | **0% — planned** |

## M5 execution order

1. **Re-measure the fixed K=0 baseline.** Run the 64-token warmup-excluded ledger and publish decode tok/s, per-node memory, and zero swap. The 2.789 tok/s figure is pre-fix.
2. **Measure warm K=1 acceptance.** Use the same 256-token prompt and extract proposed/accepted counts and decode rate; keep the resolved reduced-sidecar pre-FC investigation closed.
3. **Optimize by paired A/B.** Reduce measured GPU, NVMe, ring, and host overheads only through reproducible, output-invariant, zero-swap wins.
4. **Complete M5-4 integration.** Resolve shared-expert DOWN, qualify nonlinear/state graphs, intercept the hot paths through the fail-closed registry, and pass distributed 32K gates. HC-down alone uses the owner-approved Metal exemption.
5. **Qualify the release.** Rebuild/attest current `main`, run the policy-compliant integrated suite, then demonstrate sustained **≥20.0 tok/s at 32K** with verified correctness, zero swap, and ≤5,120 MiB/node in the same configuration.

## Performance honesty

The recorded **2.789 tok/s** K=0 measurement is pre-fix and is not a current-main baseline. The interim post-fix datapoint is 1.886 tok/s at 256-token context; the 64-token ledger remains pending. Historical projections and isolated hardware ceilings are not achieved end-to-end throughput. The 0/4 short-gate MTP acceptance provides no measured multiplier.

**TT** means single-Mac TinyTitan. **TTDD** means TinyTitan Datacenter.
