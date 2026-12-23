# TTDD cluster watchdog (2026-12-20)

`ttdd-watchdog.sh` runs on node1 and supervises the four-rank serving cluster.

## What it checks

Every 15 seconds:

- all four rank processes are alive;
- the rank-0 HTTP `/v1/models` endpoint returns 200 (health failures are
  retried once by default);
- the local `ttdd-rank0.metrics.json` is fresh while a request is active (45 s default stale threshold); and
- an active prefill/decode request is still making token progress (600 s default stall threshold so uncached 76k–1M long-context prefill/vision passes are not interrupted).

## Recovery

A missing/crashed rank, two consecutive health failures, stale active metrics,
or stalled progress triggers a coordinated restart:

1. TERM every `ttdd serve` rank on all four nodes, then KILL survivors.
2. Start ranks 1–3 first, then rank 0.
3. Wait up to 180 s for all four processes plus `/v1/models`.

The service mode is auto-detected from the live rank-0 command line:
`mistral-run/ttdd serve` selects Mistral (port 8089), `bin/ttdd serve` selects
Qwen (port 8080). The selected mode is stored in
`run/ttdd-watchdog-service`. `TTDD_WATCHDOG_SERVICE` forces a mode.

## Files and installation

- `ttdd-watchdog.sh` — the cluster watchdog.
- `node/install_watchdog.sh` — installs the node1 LaunchDaemon.
- `node/node1/Library/LaunchDaemons/com.pummelchen.tinytitan-watchdog.plist` —
  root LaunchDaemon (runs as the node1 user through loopback SSH because macOS
  TCC blocks launchd from directly executing the script in Downloads).

Installed as `com.pummelchen.tinytitan-watchdog`. Verified:

- active LaunchDaemon: `state = running`, `active count = 1`;
- dry-run with a forced bad port reported
  `DRY-RUN would restart: health endpoint failed 1 times`;
- normal dry-run returned 0;
- the current long prompt remained untouched and progressed
  (`prefill 829/11191` at ~5.6 tok/s) while the watchdog was active.

The restart path is installed but was not fault-injected during an active user
prompt; a live fault test would abort that prompt. Process/health/stall
detection was exercised in dry-run mode.

## Emergency fallback binary (`ttdd-test`)

All four nodes (`node1`–`node4`) carry a permanent, known-good native Apple M2
production release binary named **`ttdd-test`** (`-O`, `-target-cpu apple-m2`,
`TB4NetC` `-O2`, macOS 27.3 / Swift 6.4.4) promoted from clean `main` commit
[`83eece9e`](https://github.com/Pummelchen/TinyTitan_Datacenter/commit/83eece9e)
(verified **`14.00–14.19 tok/s`** warm decode across `ttdd serve` and `run-mistral`,
**`13.54–13.65 tok/s`** cold decode, **`81.1–83.5 ms`** cached prefill,
exact `liveMetrics` prefill rate reporting, 5-second SSE prefill keepalive +
lockstep 4-rank client-disconnect cancellation + `[THINK]`/`tools` coding-agent
support, and **`0` swapouts** across all four ranks).

Unlike `ttdd`, **`ttdd-test` is not overwritten when new `ttdd` builds are
deployed**, providing an always-ready fallback if a future build has an issue.

> **Policy — explicit promotion only:** never promote, overwrite, or replace
> `ttdd-test` automatically during builds, releases, deployments, verification,
> or agent workflows. Normal `ttdd` deployments update only `ttdd` and its
> receipt. Promotion/replacement of `ttdd-test` requires an explicit user
> instruction (recorded in repository `AGENTS.md`).

### Installed paths on `node1`–`node4`

- `~/Downloads/TTDD/bin/ttdd-test`
- `~/Downloads/TTDD/bin/ttdd-test.build-receipt.json`
- `~/Downloads/TTDD/mistral-run/ttdd-test`
- `~/Downloads/TTDD/mistral-run/ttdd-test.build-receipt.json`
- **SHA-256 (all 4 nodes, both paths):**
  `8f350c8bae16d03f2fd5d7861c6fd6d4ab3b477110a3566535eef34b5d03e477`

### Option A — Emergency launcher script on `node1` (recommended)

Run the checked-in launcher from the `node1` TTDD root:

```bash
~/Downloads/TTDD/start-ttdd-test.sh --dry-run   # inspect what will happen
~/Downloads/TTDD/start-ttdd-test.sh
```

The script prompts for `sudo`, pauses `com.pummelchen.tinytitan-watchdog`, stops
existing `ttdd`/`ttdd-test` ranks on `node1`–`node4`, starts
`mistral-run/ttdd-test` on ranks 1–3 then 0 on port `8089`, waits for
`/v1/models`, and prints per-rank PIDs/logs. It never modifies `ttdd` or
`ttdd-test` binaries. The production watchdog stays paused while the emergency
session runs.

#### Manual equivalent (bypassing the script)

Run on `node1` to pause the watchdog, stop any broken `ttdd` ranks, and launch
`ttdd-test` directly across all four nodes on port `8089`:

```bash
# 1. Pause watchdog on node1 and stop existing ttdd processes on all 4 nodes
sudo launchctl bootout system/com.pummelchen.tinytitan-watchdog 2>/dev/null || true
pkill -TERM -f 'ttdd.*serve' 2>/dev/null || true
for h in node2@10.44.12.2 node3@10.44.23.2 node4@10.44.41.2; do
  ssh -F /dev/null -T -i ~/.ssh/id_ed25519 "$h" "pkill -TERM -f 'ttdd.*serve' 2>/dev/null || true"
done
sleep 2

# 2. Launch worker ranks 1..3 first, then rank 0 using ttdd-test
ssh -F /dev/null -T -i ~/.ssh/id_ed25519 node2@10.44.12.2 'cd ~/Downloads/TTDD && nohup ./mistral-run/ttdd-test serve --engine mistral --rank 1 --packages ~/Downloads/TTDD/models/mistral5nano-fast --port 8089 --timeout 300 >> /tmp/ttdd-emergency-rank1.log 2>&1 < /dev/null &'
ssh -F /dev/null -T -i ~/.ssh/id_ed25519 node3@10.44.23.2 'cd ~/Downloads/TTDD && nohup ./mistral-run/ttdd-test serve --engine mistral --rank 2 --packages ~/Downloads/TTDD/models/mistral5nano-fast --port 8089 --timeout 300 >> /tmp/ttdd-emergency-rank2.log 2>&1 < /dev/null &'
ssh -F /dev/null -T -i ~/.ssh/id_ed25519 node4@10.44.41.2 'cd ~/Downloads/TTDD && nohup ./mistral-run/ttdd-test serve --engine mistral --rank 3 --packages ~/Downloads/TTDD/models/mistral5nano-fast --port 8089 --timeout 300 >> /tmp/ttdd-emergency-rank3.log 2>&1 < /dev/null &'
sleep 1
cd ~/Downloads/TTDD && nohup ./mistral-run/ttdd-test serve --engine mistral --rank 0 --packages ~/Downloads/TTDD/models/mistral5nano-fast --port 8089 --timeout 300 >> /tmp/ttdd-emergency-rank0.log 2>&1 < /dev/null &
```

### Option B — Promote `ttdd-test` back under automatic watchdog supervision (explicit user instruction only)

Only when the user explicitly asks to promote `ttdd-test` back, atomically restore it as the active watchdog-managed `ttdd` binary
(creating a fresh Mach-O inode on each node so macOS vnode code-signing never
issues `SIGKILL`, while keeping `ttdd-test` itself intact):

```bash
# Run on node1:
for dir in ~/Downloads/TTDD/mistral-run ~/Downloads/TTDD/bin; do
  cp "$dir/ttdd-test" "$dir/ttdd.fresh" && rm -f "$dir/ttdd" && mv "$dir/ttdd.fresh" "$dir/ttdd"
done
for h in node2@10.44.12.2 node3@10.44.23.2 node4@10.44.41.2; do
  ssh -F /dev/null -T -i ~/.ssh/id_ed25519 "$h" '
    for dir in ~/Downloads/TTDD/mistral-run ~/Downloads/TTDD/bin; do
      cp "$dir/ttdd-test" "$dir/ttdd.fresh" && rm -f "$dir/ttdd" && mv "$dir/ttdd.fresh" "$dir/ttdd"
    done'
done
sudo launchctl bootstrap system /Library/LaunchDaemons/com.pummelchen.tinytitan-watchdog.plist 2>/dev/null || \
  sudo launchctl kickstart -k system/com.pummelchen.tinytitan-watchdog
```
