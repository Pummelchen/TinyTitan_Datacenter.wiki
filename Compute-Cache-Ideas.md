# TTDD Compute-Cache / SQLite Cache Ideas (Ranked by Impact)

> **Status: IN RESEARCH** — idea list captured 2026-12-26; not implemented at engine level yet. The only implemented related pieces are the in-memory/pinned prompt KV snapshots (`2a45b8f2`, `295111b8`). Keys must include token IDs + model/binary/tokenizer/template/engine fingerprint (`TTDD_NANO_QUALITY_LOSS_PCT`, `TTDD_NANO_KV_BITS`, MTP flag, world size, rank). Node-local only.
>
> **Disk budget:** each node may use **up to 16 GB of disk space total for the cache (SQLite database + snapshot/blob files combined)**, with LRU/TTL eviction staying within that per-node quota.

| Rank | Cache idea | Impact | Notes |
|---:|---|---|---|
| 1 | Persistent token-prefix KV snapshot cache (SQLite index + SSD blobs) | ★★★★★ | Extends the 8,576-token snapshot across restarts/tier reboots. Measured cold 8,576-token prefill ~180–228 s → restore + residual ~4.7–7.5 s. SQLite stores hash/token_ids/blobs/LRU/TTL; per-rank snapshot blobs (~22 MiB/node) on local SSD. |
| 2 | Block-level prefix trie / multi-checkpoint snapshots | ★★★★ | Longest-common-prefix matching every ~512/1,024 tokens via chained block hashes; covers variable system/tool prompts and multi-turn histories beyond fixed milestones. |
| 3 | Expert warm-preload metadata per prefix hash | ★★★★ | Save top-N expert IDs/frequencies per MoE block from the original prefill; async-prefetch into L1/L2 on snapshot restore. Preserves decode speed when prefill is skipped. Very small SQLite rows. |
| 4 | Persistent expert hotness / LRU seed cache | ★★★ | Prefetch popular experts after restart/eviction; prefetch hints only (no correctness risk). |
| 5 | XGrammar compiled grammar / token-mask cache | ★★★ | `schema_hash + model_fp → compiled grammar/mask BLOB`; high hit rate for repeated tool catalogs (~87 tools in OpenCode CLI). |
| 6 | Tokenization / chat-template / rendered-prompt cache | ★★★ | `messages+tools+template_version hash → token_ids + rendered fragments`; safe, tiny, canonicalizes prefix keys. |
| 7 | Multimodal vision-embedding cache | ★★★ | `media_sha256 + vision_model_fp → projected embedding rows`; huge win when images/PDF pages repeat. |
| 8 | Quantized/preprocessed weight cache | ★★ | Persist inline Q8 trunk / preprocessing keyed by model + quality profile; startup/tier-switch saving only. |
| 9 | Exact deterministic response cache | ★★ | Only `temperature=0`/seeded or opt-in repeats; full canonical request hash; low hit for live coding agents, high for benchmarks/retries/FAQ. |
| 10 | Tool-catalog rendering cache | ★★ | Overlaps #6; only useful when tool fragments are large/changing independently. |
| 11 | Semantic / nearest-prompt FAQ cache | ★ | Risky for code/tool agents; opt-in, confidence-gated, controlled FAQ corpora only. |
| 12 | Per-layer activation / MoE GEMV output cache by input hash | ✗ | Not worth it: continuous activations change every token/context; hashing + I/O exceeds compute; KV/prefix snapshots are the correct attention-state cache. |

## Storage split
- **Per-node quota:** **up to 16 GB disk total per node for SQLite + cache files combined**; enforce a single shared quota/LRU across both stores.
- **SQLite (WAL, synchronous=NORMAL):** indexes, hashes, token IDs, metadata, LRU/TTL, grammar blobs, tokenization, embeddings, response cache.
- **Node-local files + SQLite index:** large KV snapshots (~20–25 MiB/rank); atomic temp-file→rename, checksum verify, fallback to compute on corruption.
- **Safety:** opt-in/versioned, quota + LRU/TTL, async writer, prompt privacy/retention policy.

## Recommended order
1. Persistent KV prefix snapshot cache
2. Block-level prefix trie
3. Expert warm-preload metadata + persistent expert hotness
4. Grammar-mask and tokenization/template caches
5. Vision embedding cache
6. Optional exact response cache for deterministic repeats
