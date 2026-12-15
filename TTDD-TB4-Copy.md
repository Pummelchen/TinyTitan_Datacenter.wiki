# TTDD TB4 file copy

`ttdd-tb4-copy` is a standalone Swift executable in the TTDD repository. It
copies a file or directory from **node1** to **nodes 2, 3 and 4** using the
TB4Net vendor bulk file transport. File bytes do not use Wi-Fi, `scp`, `rsync`,
or SFTP.

## Data path

- Node1 sends the payload with TB4Net's 4-lane connected-UDP bulk transport
  (FEC, selective NACK/ARQ, SHA-256 verification) over direct TB4 links:
  - node2: `10.44.12.1` → `10.44.12.2` (one hop);
  - node3: `10.44.12.1` → `10.44.23.2` (two hops via node2's TB4 routing);
  - node4: `10.44.41.1` → `10.44.41.2` (one hop).
- Each target runs a one-shot `ttdd-tb4-copy --receive` process. Node1 starts it
  over SSH on the same direct TB4 address; SSH carries only the receiver
  command and its exit status, never the payload.
- No persistent agent is needed; the receiver exits after one transfer. The
  helper uses the vendor `TB4BulkC` transport from `Vendor/TB4Net/swift`.
- The tool checks that node1's `10.44.12.1` and `10.44.41.1` addresses are local
  before it starts.

## Usage

Build and install as `~/Downloads/TTDD/bin/ttdd-tb4-copy` on all nodes, then run
on node1:

```sh
~/Downloads/TTDD/bin/ttdd-tb4-copy \
  ~/Downloads/TTDD/models/ane-prefill-b64-split \
  ~/Downloads/TTDD/models/ane-prefill-b64-split
```

The command copies a regular file, or a directory as a tar archive, to all
three nodes. A `~/` destination is expanded independently on each node; a
relative destination is rejected. Files are written via a temporary file and
atomically renamed; directories are extracted into the destination as a merge
(existing files are overwritten, extra files are not deleted). File modes are
preserved (masked to `0777`), and directories use tar metadata.

Options include `--port` (default 45100), `--timeout-seconds` (default 300),
`--chunk-bytes`, `--fec-k`, `--lanes`, and `--remote-binary`. The sender needs
key-based SSH access and known-host entries for the three direct TB4 addresses
(`node2@10.44.12.2`, `node3@10.44.23.2`, `node4@10.44.41.2`).

## Verification

Verified on 2026-12-15 while the TTDD serving API was up:

- A small file copied to nodes 2, 3 and 4 had identical SHA-256 on all four
  nodes.
- A nested directory copy matched both file hashes on nodes 2, 3 and 4.
- A final-binary 64 MiB noncompressible file copy measured 4.88 Gbit/s (node2),
  6.51 Gbit/s (node3, two hops) and 5.68 Gbit/s (node4), with all four SHA-256
  values equal to
  `2eaedeef19814b13a780bacad6f2f4426ace87f90ecc7352cdfb2acb62326ae0`.
- The final v1 binary SHA-256 is
  `9fc7c668991110bd453b2c1896131454ace25d06567e4631557f36c4bcd1e02b`.

## Boundaries

- Fixed to the four-node ring and node1 as sender.
- Node3 depends on node2's TB4 IP forwarding; the tool has no alternate-ring
  failover.
- Payloads are integrity-checked but are not encrypted by the vendor bulk
  transport; SSH control is encrypted.
- One source file/directory per invocation. Directory copy is a merge, not a
  mirror.

See the [design document](https://github.com/Pummelchen/TinyTitan_Datacenter/blob/79ba9657/docs/redesign/2026-12-15-ttdd-tb4-copy.md).
