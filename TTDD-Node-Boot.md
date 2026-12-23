# Node boot and TB4Net bootstrap scripts

TTDD now versions the node-side boot and TB4Net startup files in
[`node/`](https://github.com/Pummelchen/TinyTitan_Datacenter/tree/824d8380/node).
These are host provisioning files that configure the Thunderbolt ring and
pre-login housekeeping; they do not start the model service. The TTDD launcher
remains `start-ttdd.sh`.

## What is included

- Per-node `tinytitan-ring.sh` and `tinytitan-ring-watchdog.sh`.
- The `tinytitan-ring` and `tinytitan-ring-watchdog` LaunchDaemon plists.
- The post-login `tinytitan-ring-login.sh` helper and its Aqua LaunchAgent.
- The `audio-quiesce.sh` and `fan-keepalive.sh` implementations and their
  LaunchDaemon plists.
- `tinytitan-bpf-access.sh` and its LaunchDaemon, which keep `/dev/bpf*`
  accessible after a reboot.
- Per-node `com.pummelchen.tinytitan-monitor-agent` LaunchDaemons on nodes 2–4,
  which auto-start the monitor telemetry agents independently of `ttdd serve`.

The target paths, modes, and SHA-256 values are in
[`node/README.md`](https://github.com/Pummelchen/TinyTitan_Datacenter/blob/824d8380/node/README.md).

## Behavior

At boot, the root `com.pummelchen.tinytitan-ring` LaunchDaemon runs
`tinytitan-ring.sh` (serialized via `/var/run/tinytitan-ring.lock` since
`0b862e4c` so concurrent boot/watchdog invocations cannot race, and supporting
automatic per-node CW/CCW cable/peer discovery across `en2`/`en3` via
`TB4NetCableDiscovery` since `bc35a915`). It waits for `en2` and `en3`, assigns that node's MTU-9000
TB4 addresses and `10.44.0.N` loopback alias, enables IP forwarding, and installs
the ring routes. The per-node ring and watchdog scripts contain that node's
addresses and must not be interchanged. The watchdog runs every 60 seconds,
checks the node's ring addresses, and reapplies the ring script if they are
missing. The audio-quiesce and fan-keepalive daemons run housekeeping at load and
every 60 seconds. The BPF-access daemon runs at load and every 2 seconds to set
`/dev/bpf*` to `0666`; macOS recreates those devices as `0600` at boot, and
`ttdd-monitor`/the raw-L2 transport open them as the node user. The Aqua
LaunchAgent re-bootstraps the ring after a GUI login using the existing
passwordless sudo rules.

## Pre-GUI transition and automatic ring start

No installed script was found for entering the pre-GUI/login-window mode;
`guiboot` performs only the opposite GUI/autologin transition. The mode switch
is the root operation `sudo sysadminctl -autologin off` followed by a reboot.

Node1 was transitioned this way on 2026-12-15. After the reboot the console was
`root`, Finder and Dock were absent, and `sysadminctl -autologin status` reported
`Automatic login is OFF`. The boot LaunchDaemon applied the TB4 ring at
21:34:10; the first SSH login after boot was at 21:34:18 and its ring helper
reported `ring already up`. The boot completed at 21:33:56, so the ring started
without a GUI login or the SSH fallback. Nodes 2 and 4 also show ring application
a few seconds after their pre-GUI boot. Node2 was rebooted after installation;
its monitor agent auto-started via the LaunchDaemon. Node1's reboot also reproduced the
non-persistent BPF permission issue: `ttdd-monitor` returned
`openFailed("en2", 13)` until `sudo chmod 666 /dev/bpf*` was applied. The new
BPF-access daemon was installed on all four nodes and verified by setting
`/dev/bpf3` to `0600` and observing it return to `0666` within one interval.

## Validation

All included shell files pass `bash -n`; all included plists pass `plutil -lint`.
The shared files were byte-identical on nodes 1–4 and the copied hashes match the
live files. The target paths, modes, and hashes are in the linked README.

## Excluded credential-bearing helper

`/usr/local/sbin/guiboot-root` is intentionally not copied into the repository:
its source embeds the node account password in plaintext to rewrite
`/etc/kcpassword`. `/usr/local/bin/guiboot` is its readable wrapper. Keep the
helper only on the nodes and do not commit or publish it. Moving the autologin
credential out of the script is a separate hardening task.

See the [design record](https://github.com/Pummelchen/TinyTitan_Datacenter/blob/824d8380/docs/redesign/2026-12-15-node-boot-scripts.md)
and the related [TTDD TB4 file copy](TTDD-TB4-Copy) tool.
