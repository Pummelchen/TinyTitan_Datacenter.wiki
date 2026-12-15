# Node boot and TB4Net bootstrap scripts

TTDD now versions the readable node-side boot and TB4Net startup files in
[`node/`](https://github.com/Pummelchen/TinyTitan_Datacenter/tree/e1682f3b/node).
These are host provisioning files that configure the Thunderbolt ring and
pre-login housekeeping; they do not start the model service. The TTDD launcher
remains `start-ttdd.sh`.

## What is included

- Per-node `tinytitan-ring.sh` (Linux-style bash; four node-specific copies).
- The `tinytitan-ring` and `tinytitan-ring-watchdog` LaunchDaemon plists.
- The post-login `tinytitan-ring-login.sh` helper and its Aqua LaunchAgent.
- The `audio-quiesce` and `fan-keepalive` LaunchDaemon plists.

The target paths, modes, and SHA-256 values are in
[`node/README.md`](https://github.com/Pummelchen/TinyTitan_Datacenter/blob/e1682f3b/node/README.md).

## Behavior

At boot, the root `com.pummelchen.tinytitan-ring` LaunchDaemon runs
`tinytitan-ring.sh`. It waits for `en2` and `en3`, assigns that node's MTU-9000
TB4 addresses and `10.44.0.N` loopback alias, enables IP forwarding, and installs
the ring routes. The node-specific scripts differ in addresses/routes and must
not be interchanged. The watchdog plist schedules a 60-second check. The
audio-quiesce and fan-keepalive daemons run housekeeping at load and every 60
seconds. The Aqua LaunchAgent re-bootstraps the ring after a GUI login using the
existing passwordless sudo rules.

## Validation and gaps

All included shell files pass `bash -n`; all included plists pass `plutil -lint`.
The shared files were byte-identical on nodes 1–4 and the copied hashes match the
live files.

The actual implementation scripts for `audio-quiesce.sh`,
`fan-keepalive.sh`, and `tinytitan-ring-watchdog.sh` are mode `0700 root:wheel`
on the nodes and could not be read from the node account. The pre-login
mode-toggle script is also not present among the readable installed files;
`guiboot` only enables autologin and schedules a GUI reboot. Therefore the
copied audio/fan/watchdog plists are service definitions, not self-contained
deployments, and this set does not yet reproduce pre-login mode switching. A
follow-up with root access is required for those root-only files.

See the [design record](https://github.com/Pummelchen/TinyTitan_Datacenter/blob/e1682f3b/docs/redesign/2026-12-15-node-boot-scripts.md)
and the related [TTDD TB4 file copy](TTDD-TB4-Copy) tool.
