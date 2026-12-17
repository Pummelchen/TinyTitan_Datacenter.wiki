# TTDD four-node monitor

`ttdd-monitor` is a standalone Swift executable in the TTDD repository. One
instance runs on node1 and renders four labelled panels (node1 local, node2,
node3, node4) with live prefill/decode rates, P-CPU/E-CPU, GPU, ANE, TB4
bandwidth and SSD read utilization, plus sparkline histories (default five
minutes). Gauges use 20 un-bracketed cells with a fixed right-aligned integer
percentage; no state, age, or power readouts are shown. The current version is
**v45**.

## Current layout (v45)

The current layout is a 2×2 grid of rounded dark cards on a `#090F17`
background (`#101624` cards). The top line is `TTDD / CLUSTER MONITOR v45`
with `● LIVE`, `4/4 ONLINE` and `POLL 1.0s`; the subheader carries `NODE`,
`TRANSPORT`, `HISTORY`, `TB4 MAX` and `SSD MAX`; card headers show a green
latency in milliseconds (`node1 • SSH` measures the SSH control path with the
median of three probes; `node2/3/4 • TB4` shows a minimal raw-L2 pong RTT)
instead of `ONLINE`, with offline as `● OFFLINE`;
the footer carries
`[n] Now  [h] 5m History  [r] Reset  [q] Quit  [t] Theme` and
`TB4 polling • Wi-Fi disabled`. Header labels are blue, the rule is
`#A9B2CB`, GPU is cyan, ANE/TB4 teal, CPU lavender, RAM/SSD amber, and empty
gauge cells are dotted. Card header/closing rules are bright `#9BADC1`, and
bright group-separator rules appear after ANE, E-CPU, TB4Net and DECODE in the
color theme; the monochrome theme omits those rules. At
134×38 each card is 15 rows with eleven content rows, with an empty line before Cluster Prefill and no trailing blank below the footer; the card grid starts directly below the subheader rule. See the repository monitor
design document for the exact palette and source details.

`t` toggles the classic two-color black/neon-green theme: all text, rules,
borders, gauges and status use one truecolor neon green (`#39FF14`) on
truecolor black, with bold removed and `□` empty gauge cells as in the older
minimal monitor. The black/neon-green theme is the default; `t` switches to the
truecolor layout theme. The footer shows `[t] Theme`. Continued refreshes emit only changed lines (with DEC 2026
synchronized-output markers), rather than repainting the whole terminal every
second.

## Data path

- Node1 samples its own hardware and local TTDD live-metrics file.
- Nodes 2–4 run the headless agent (`ttdd-monitor --agent --rank N`). A per-node
  `com.pummelchen.tinytitan-monitor-agent` LaunchDaemon starts it automatically,
  independent of `ttdd serve`.
- Node1 performs a periodic pull over raw L2 frames on the dedicated TB4
  interfaces `en2`/`en3` using EtherType `0x88B6`, separate from the model
  transport's `0x88B5`. Agents answer with their local sample; the ring forwards
  with a two-hop TTL. No SSH, HTTP, or Wi-Fi is used for telemetry.
- The LaunchDaemon itself starts the node-user agent through a loopback SSH
  session because macOS TCC denies a launchd-spawned process access to
  `~/Downloads/TTDD` (needed to read `run/ttdd-rank*.metrics.json`). This is only
  the agent launch mechanism; telemetry stays on raw TB4 L2.

## Live-data rules (v18)

Prefill/decode values are shown only from a **live active request**:

- the metrics file must have been updated within 3 seconds;
- the writing TTDD PID must still be alive;
- state must be `prefill` or `decode`.

When the service is idle, dead, or stale, the PREFILL/DECODE lines show
`0 tok/s` instead of the last request's numbers. During prefill DECODE is
`0 tok/s`; during
decode both the current decode rate and the completed prefill rate are shown.
Remote telemetry is dropped after `max(2.5 s, 3 × poll interval)` without a new
frame, so a dead agent no longer leaves frozen gauges or an inflated reporting
count. Histories receive zero for unavailable samples.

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
and last error. All four ranks write their local file. The monitor's freshness,
PID, and active-state checks mean an old file left by a stopped service is not
displayed.

## Usage and install

```sh
~/Downloads/TTDD/bin/ttdd-monitor
```

Keys: `q`/Escape quits; `r` clears history. Useful options include
`--interval-ms`, `--history-seconds`, `--once`, `--no-color`,
`--tb4-gbps` (default 80 for the aggregate two-link ring), and
`--ssd-max-gb-s` (default 1.5 for the 256 GB single-NAND M2 Mac mini SSD).
`--version` reports `v45`.

Install the agent LaunchDaemons from the per-node
`node/nodeN/Library/LaunchDaemons/com.pummelchen.tinytitan-monitor-agent.plist`
files (nodes 2–4). The existing `start-ttdd.sh` fallback still starts agents if
the daemon is not installed, but skips its old agent management when the daemon
is present. A monitor process that was already running before the visual-refresh binary
replacement must be restarted (`q`, then rerun) to load the new behavior.

See the [monitor design document](https://github.com/Pummelchen/TinyTitan_Datacenter/blob/37efec46/docs/redesign/2026-12-15-ttdd-monitor.md) and the
[node boot scripts page](TTDD-Node-Boot).
