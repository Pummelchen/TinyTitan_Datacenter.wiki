# TTDD four-node monitor

`ttdd-monitor` is a standalone Swift executable in the TTDD repository. One
instance runs on node1 and renders four labelled panels (node1 local, node2,
node3, node4) with live prefill/decode rates, P-CPU/E-CPU, GPU, ANE, TB4
bandwidth and SSD read utilization, plus sparkline histories (default five
minutes). Gauges show fixed `xxx %` values to the right of their bars; no state,
age, or power readouts are shown.

## Data path

- Node1 samples its own hardware and local TTDD live-metrics file.
- Nodes 2–4 run the headless agent (`ttdd-monitor --agent --rank N`) launched by
  `start-ttdd.sh`.
- Node1 performs a periodic pull over raw L2 frames on the dedicated TB4
  interfaces `en2`/`en3` using EtherType `0x88B6`, separate from the model
  transport's `0x88B5`. Agents answer with their local sample; the ring forwards
  with a two-hop TTL. No SSH, HTTP, or Wi-Fi is used for telemetry.

## Native sources

No external macmon process is used. The native target reads IOReport CPU core
performance-state channels (`PCPU*` and `ECPU*` explicitly), GPU utilization
from IOKit `IOAccelerator`, ANE utilization from PMP residency (with energy and
bandwidth fallbacks), memory/swap from `sysctl`/`host_statistics64`, TB4 rates
from `getifaddrs` on `en2`/`en3`, and SSD rates from IOKit
`IOBlockStorageDriver`. Power values are not displayed. P and E labels follow
macOS channel names rather than an inferred ordering.

## TTDD live status

`ttdd serve` writes `~/Downloads/TTDD/run/ttdd-rank<N>.metrics.json` at 4 Hz
with state, prefill/decode token counts, elapsed times, tokens/s, retry attempt,
and last error. All four ranks write their local file.

## Usage

```sh
~/Downloads/TTDD/bin/ttdd-monitor
```

Keys: `q`/Escape quits; `r` clears history. Useful options include
`--interval-ms`, `--history-seconds`, `--once`, `--no-color`,
`--tb4-gbps` (default 80 for the aggregate two-link ring), and
`--ssd-max-gb-s` (default 1.9).

See the [monitor design document](https://github.com/Pummelchen/TinyTitan_Datacenter/blob/e873ef9c/docs/redesign/2026-12-15-ttdd-monitor.md).
