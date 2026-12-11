<img src="https://raw.githubusercontent.com/Pummelchen/TinyTitan_Datacenter/main/TinyTitanDatacenter.png" alt="TinyTitan Datacenter" height="34">

# Glossary (Plan V3)

| Term | Definition |
| --- | --- |
| **TT** | **TinyTitan** — the separate single-Mac sister project. |
| **TTDD** | **TinyTitan Datacenter** — this four-node distributed inference project. |
| **SSDAI** | The verified on-disk model format produced by TT's converter (`4-bit` routed experts, `16-bit` FP16 PLE table, `8-bit` rest, `BF16` norms/convs). |
| **4-Way Group-64 Sliced Experts** | Plan V3's lossless reshape splitting each expert's `640` intermediate channels (`10 × 64` quantization groups) as `192/192/128/128` across ranks `0..3`, rotated by `(layer + expert) % 4` (`layer % 4` for shared experts). Zero re-quantization, `544`/`816 KiB` 16 KiB-aligned records, `1.10×` straggler ratio. |
| **Inline Group-64 Tile** | Plan V3's Metal-native weight packing placing packed weights, `BF16` scale, and `BF16` bias contiguously per 64-weight group (`36 B` for Q4, `68 B` for Q8). |
| **Promoted bf16 record** | A dense placement marked `precision: "BF16"` in the package manifest: a raw row-major `bf16` matrix instead of an inline Q8 tile. Eight stems are promotable (router, shared gate, HC inject, GDN a/b, PLE key, QSA indexer q/k) at 102.4 MiB/node. Precision is a closed vocabulary at load, every inline-Q8 reader refuses such a record, and no package is patched yet. |
| **Bidirectional 2-Hop Ring** | Plan V3's uniform collective over the 4-node Thunderbolt ring: Hop 1 sends full-duplex to `next` and `prev`; Hop 2 forwards `prev → next` to reach opposite rank `(r + 2) % 4`. Uses direct physical links only (no IP forwarding) and fixed rank reduction `((p0+p1)+(p2+p3))`. |
| **Global Expert Cache** | Per-rank `O(1)` intrusive doubly-linked LRU with a 2-bit Clock-LFU shield (`TTDD_LFU_SHIELD=0` opts out), split by default into independent narrow `544 KiB` and wide `816 KiB` dual-stride pools. The `3,400` budget resolves to `2,040 + 2,040 = 4,080` slots/node. Fully synchronized 4-rank rotation-class pools exist only as an offline replay candidate. |
| **Per-Layer Straggler Penalty** | The ratio $\sum_l \max_r \text{bytes}_{l,r} / \sum_l \text{avg}_r \text{bytes}_{l,r}$ caused by per-layer synchronous barriers (`2.05×` for whole-expert ownership; reduced to `1.10×` by 4-way slicing). |
| **GDN** | **Gated DeltaNet** — linear-attention recurrence used in 36 of Qwen 3.8's 48 layers (`16` K-heads, `48` V-heads, `DK = DV = 128`, strictly per-head `[128]` RMSNorm). |
| **QSA** | **Query-Sparse Attention** — full attention with a 4-head block indexer (`budget = 2048`, `ratio = 4`) used in 12 of 48 layers (`24` Q-heads, `2` pairwise KV heads). |
| **HC** | **Hyper-Connections** — 4-stream wide residual (`4 × 2560 = 10240`) with two explicit read/write transitions per layer (`attn_hc`, `mlp_hc`) plus a final collapse mixer. |
| **PLE** | **Per-Layer Embedding (n-gram)** — layer-1 lookup of 16 prime-sized FP16 n-gram heads (`5,120 B/tok` gathered) followed by replicated projections and dilated conv. |
| **MTP** | **Multi-Token Prediction** — a Phase B2 technique. The unchanged 31-tensor BF16 source has four verified base-bound overlays, and GPU draft loading/primitives exist. **Dropped by owner direction:** no TT or TTDD Mac run showed a speedup and every K=1/K=2/K=3 configuration was slower than K=0. Code and historical measurements remain. |
| **TB4Net** | TTDD's sole production transport: raw Thunderbolt L2 message channels (BPF, EtherType `0x88B5`, hardcoded per-port NIC MACs) with CRC32C, XOR FEC, selective NACK/ARQ, SHA-256 integrity, bounded lifecycle, and exact frame identity. No TCP/UDP touches the ring; TCP is model download only. No Wi-Fi/LAN/USB fallback. |
| **Checkpoint identity** | Four-rank agreement over shared token/residual/cache state plus ordered member-state hashes; a position-only barrier is insufficient. |
| **Decode measurement window** | A common post-warmup sequence of completed target steps, validated across all four ranks with run identity, per-rank elapsed time, lifetime physical peaks, and host swap counters. |
| **`F_NOCACHE`** | macOS `fcntl` flag bypassing the Unified Buffer Cache (UBC); mandatory on **both write and read** for cold NVMe benchmarks and streaming. |
