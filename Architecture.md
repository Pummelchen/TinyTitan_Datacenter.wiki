<img src="https://raw.githubusercontent.com/Pummelchen/TinyTitan_Datacenter/main/TinyTitanDatacenter.png" alt="TinyTitan Datacenter" height="34">

# Architecture

> [!IMPORTANT]
> **There is no active TTDD architecture.** The previous implementation was retired on 2026-11-28. No replacement topology, runtime decomposition, model format, transport, or API has been approved.

## Reference implementation

The complete former tree is preserved at [`legacy/pre-redesign/`](https://github.com/Pummelchen/TinyTitan_Datacenter/tree/main/legacy/pre-redesign). Useful historical records include:

- [`docs/handover-tinytitan.md`](https://github.com/Pummelchen/TinyTitan_Datacenter/blob/main/legacy/pre-redesign/docs/handover-tinytitan.md): final state, measurements, open limitations, and operational traps.
- [`docs/v4-core-design.md`](https://github.com/Pummelchen/TinyTitan_Datacenter/blob/main/legacy/pre-redesign/docs/v4-core-design.md): historical runtime design and measured trade-offs.
- [`docs/sharded-phase2-reduce.md`](https://github.com/Pummelchen/TinyTitan_Datacenter/blob/main/legacy/pre-redesign/docs/sharded-phase2-reduce.md): expert-exchange reduction constraints.
- [`sources/TinyTitanDecodeProtocol/`](https://github.com/Pummelchen/TinyTitan_Datacenter/tree/main/legacy/pre-redesign/sources/TinyTitanDecodeProtocol): historical pipeline and shard wire protocols.

These are inputs to future evaluation, not decisions already made for the redesign. In particular, neither the old layer pipeline nor the unfinished expert-parallel design is the approved way forward.

## Sister project

**TT** is the single-Mac TinyTitan project. **TTDD** is TinyTitan Datacenter. TT can provide design lessons and integration prior art; no dependency or code-sharing decision exists for the TTDD redesign.
