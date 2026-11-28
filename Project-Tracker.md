# Project Tracker

This tracker contains only current TTDD redesign work. Legacy DC/Q tasks were retired with the former implementation on 2026-11-28; their evidence remains in the archived tree and dated [News](News) entries.

**Naming:** TT = TinyTitan (single Mac); TTDD = TinyTitan Datacenter.

## Tasks

| ID | Task | Type | Area | Size | Status | Owner | Next step |
| --- | --- | --- | --- | --- | --- | --- | --- |
| TTDD-001 | Define redesign requirements and measurable success criteria | Design | Product | M | Open | here | Establish target models, hardware envelope, single-user/cluster goals, non-goals, and acceptance measurements before selecting an architecture |
| TTDD-002 | Evaluate candidate TTDD architectures against the approved requirements | Design | Architecture | L | Blocked | here | Start after TTDD-001; compare distribution, runtime, model-format, transport, and verification approaches using legacy results as evidence rather than commitments |
| TTDD-003 | Write the approved architecture's implementation and verification plan | Planning | Engineering | M | Blocked | here | Start after TTDD-002; define module boundaries, interfaces, tests, hardware gates, and documentation requirements |

## Retirement record

| Item | State | Evidence |
| --- | --- | --- |
| Preserve former implementation as reference only | Complete | [`legacy/pre-redesign/`](https://github.com/Pummelchen/TinyTitan_Datacenter/tree/main/legacy/pre-redesign); all 874 historical Git blobs verified unchanged |
| Remove active root package and obsolete CI entry points | Complete | Root has no `Package.swift`; historical manifest and workflows are under the archive |
| Record retirement boundary and naming | Complete | [`AGENTS.md`](https://github.com/Pummelchen/TinyTitan_Datacenter/blob/main/AGENTS.md) and [`docs/redesign/`](https://github.com/Pummelchen/TinyTitan_Datacenter/tree/main/docs/redesign) |
| Human-owned README status text | Owner action needed | Root README still describes the former engine as active; agents are prohibited from editing it |
