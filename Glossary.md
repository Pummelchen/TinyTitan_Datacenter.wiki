<img src="https://raw.githubusercontent.com/Pummelchen/TinyTitan_Datacenter/main/TinyTitanDatacenter.png" alt="TinyTitan Datacenter" height="34">

# Glossary (Plan V3)

| Term | Definition |
| --- | --- |
| **TT** | **TinyTitan** — the separate single-Mac sister project. |
| **TTDD** | **TinyTitan Datacenter** — this four-node distributed inference project. |
| **SSDAI** | The verified on-disk model format produced by TT's converter (`4-bit` routed experts, `16-bit` FP16 PLE table, `8-bit` rest, `BF16` norms/convs). |
| **4-Way Group-64 Sliced Experts** | Plan V3's lossless reshape splitting each expert's `640` intermediate channels (`10 × 64` quantization groups) as `192/192/128/128` across ranks `0..3`, rotated by `(layer + expert) % 4` (`layer % 4` for shared experts). Zero re-quantization, `544`/`816 KiB` 16 KiB-aligned records, `1.10×` straggler ratio. |
| **Inline Group-64 Tile** | Plan V3's Metal-native weight packing placing packed weights, `BF16` scale, and `BF16` bias contiguously per 64-weight group (`36 B` for Q4, `68 B` for Q8). |
| **Bidirectional 2-Hop Ring** | Plan V3's uniform collective over the 4-node Thunderbolt ring: Hop 1 sends full-duplex to `next` and `prev`; Hop 2 forwards `prev → next` to reach opposite rank `(r + 2) % 4`. Uses direct physical links only (no IP forwarding) and fixed rank reduction `((p0+p1)+(p2+p3))`. |
| **Synchronized Global Expert Cache** | Identical deterministic LRU/S3-FIFO cache (`~2,035–2,345` global experts = `1.31–1.51 GiB/node`) maintained independently on all 4 nodes from the replicated router with zero cache-coherence traffic. |
| **Per-Layer Straggler Penalty** | The ratio $\sum_l \max_r \text{bytes}_{l,r} / \sum_l \text{avg}_r \text{bytes}_{l,r}$ caused by per-layer synchronous barriers (`2.05×` for whole-expert ownership; reduced to `1.10×` by 4-way slicing). |
| **GDN** | **Gated DeltaNet** — linear-attention recurrence used in 36 of Qwen 3.8's 48 layers (`16` K-heads, `48` V-heads, `DK = DV = 128`, strictly per-head `[128]` RMSNorm). |
| **QSA** | **Query-Sparse Attention** — full attention with a 4-head block indexer (`budget = 2048`, `ratio = 4`) used in 12 of 48 layers (`24` Q-heads, `2` pairwise KV heads). |
| **HC** | **Hyper-Connections** — 4-stream wide residual (`4 × 2560 = 10240`) with two explicit read/write transitions per layer (`attn_hc`, `mlp_hc`) plus a final collapse mixer. |
| **PLE** | **Per-Layer Embedding (n-gram)** — layer-1 lookup of 16 prime-sized FP16 n-gram heads (`5,120 B/tok` gathered) followed by replicated projections and dilated conv. |
| **MTP** | **Multi-Token Prediction** — a possible Phase B2 technique. A separate 31-tensor BF16 artifact is available, but it is not integrated into the verified base or existing packages. Conversion, execution, and throughput qualification remain open. |
| **`F_NOCACHE`** | macOS `fcntl` flag bypassing the Unified Buffer Cache (UBC); mandatory on **both write and read** for cold NVMe benchmarks and streaming. |
