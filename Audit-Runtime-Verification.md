# Audit runtime verification — 90 open checks

As of audit branch `audit/2026-12-14` head `cddc0a43` (2026-12-14), the audit ledger has all 134 items dispositioned, but **90 tasks still have runtime verification marked `NOT RUN`**. They are all 91 new static-cycle tasks **0044–0134** except **0084** (documentation/lint only). Every task below is `DONE (STATIC)`: the static review/fix is recorded, but the runtime verification has not been executed.

**Release readiness remains NOT VERIFIED.** No full Swift test suite, sanitizers, or swift-format run is recorded.

Authoritative data: [AUDIT/ledger.json](https://github.com/Pummelchen/TinyTitan_Datacenter/blob/cddc0a433c72e7f4e829b42c1f50879c0cccc549/AUDIT/ledger.json) and [AUDIT/ledger.md](https://github.com/Pummelchen/TinyTitan_Datacenter/blob/cddc0a433c72e7f4e829b42c1f50879c0cccc549/AUDIT/ledger.md).

| ID | Severity | Task | Runtime verification required |
| --- | --- | --- | --- |
| 0044 | S1 | Do not abort the cluster on client read or error-response write failures | Yes: run node-side HTTP disconnect/reset and existing server tests. NOT RUN. |
| 0045 | S1 | Do not abort the cluster when a streaming SSE client disconnects | Yes: streaming client disconnect on node cluster. NOT RUN. |
| 0046 | S1 | Reject pipeline HTTP prompts that exceed maxContext before GPU positions reach kernels | Yes: send oversized prompt with small --max-context; run pipeline tests. NOT RUN. |
| 0047 | S1 | Reject network-derived shard filenames that escape the work directory | Yes: run the checksum unit tests and a fake traversal index. NOT RUN. |
| 0048 | S1 | Stop benchmarking tests from overwriting GPU outputs with the Swift baseline before comparison | Yes: run affected tests with a perturbed kernel. NOT RUN. |
| 0049 | S1 | Do not run concurrent GDN batch kernels against duplicate stream state | Yes: compare batched vs single-token prefill and frozen parity for B>1. NOT RUN. |
| 0050 | S1 | Preserve per-token QSA raw indexer state during batch prefill | Yes: batch positions spanning a block boundary vs token-by-token output. NOT RUN. |
| 0051 | S1 | Keep expert slab slots pinned through both halves of the batch MoE pipeline | Yes: saturated-cache ping-pong run with forced eviction. NOT RUN. |
| 0052 | S1 | Validate LZMESH sidecar entries before NVMe pread or decode | Yes: ASan crafted idx on node1. NOT RUN. |
| 0053 | S1 | Validate Q3 manifest entries and binary size before reads | Yes: truncated/stale fixtures and ASan. NOT RUN. |
| 0054 | S2 | Fail closed on invalid serve-pipeline bind hosts and CLI values | Yes: CLI parser checks and bind-host test. NOT RUN. |
| 0055 | S2 | Do not delete the prior release artifact before the replacement is validated | Yes: simulated failed build leaves prior outputs intact. NOT RUN. |
| 0056 | S2 | Verify process identity before restart and confirm startup success in start-ttdd.sh | Yes: run restart/failed-start behavior on a node. NOT RUN. |
| 0057 | S2 | Stop interpolating environment values into remote shell command text | Yes: benign marker injection test on an isolated host. NOT RUN. |
| 0058 | S2 | Keep cleanup active after benchmark launch and stop all launched ranks on request/reference failure | Yes: failure-injection with SSH doubles on a node. NOT RUN. |
| 0059 | S2 | Publish the model index only after all snapshot artifacts are complete | Yes: inject failure after index write and rerun. NOT RUN. |
| 0060 | S2 | Enforce HTTPS transport and verify downloaded weight integrity/pinned revisions | Yes: tamper/redirect tests and checksum verification. NOT RUN. |
| 0061 | S2 | Validate standalone C++ tool arguments and spec sizes before array/heap indexing | Yes: ASan malformed-input runs on node1. NOT RUN. |
| 0062 | S2 | Do not truncate the input package when --output resolves to the same directory | Yes: temp-copy output==package test. NOT RUN. |
| 0063 | S2 | Validate and isolate serve-pipeline request semantics and fan-out state | Yes: concurrent fan-out and multimodal request tests. NOT RUN. |
| 0064 | S2 | Bound pipeline server connections and avoid blocking the batch loop on slow clients | Yes: slow-client and connection-flood tests on node cluster. NOT RUN. |
| 0065 | S2 | Do not accept request timeouts that truncate to zero seconds | Yes: CLI timeout unit test. NOT RUN. |
| 0066 | S2 | Coordinate rank-0 tokenizer/server startup failures with worker ranks | Yes: induced tokenizer/bind failure on four ranks. NOT RUN. |
| 0067 | S2 | Verify every ANE model placement and required stage, fail closed on fallback | Yes: substitute CPU-fallback model and inspect device usage. NOT RUN. |
| 0068 | S2 | Keep speculative MTP caches/state consistent on read, verification and rollback failures | Yes: injected short read/rejected draft/verification failure. NOT RUN. |
| 0069 | S2 | Size the full-vocabulary lm_head logits buffer correctly | Yes: Metal validation test for full stage batch. NOT RUN. |
| 0070 | S2 | Copy all QSA affine scale/bias bytes when cloning pipeline stream state | Yes: clone at position P and compare decode with source. NOT RUN. |
| 0071 | S2 | Reject sequence capacities beyond maxSeqLen instead of clamping silently | Yes: request position > maxSeqLen. NOT RUN. |
| 0072 | S2 | Avoid a distributed deadlock when one rank’s measurement payload is too large or fails encoding | Yes: force one rank oversized report and observe timeout. NOT RUN. |
| 0073 | S2 | Preserve JSON nulls and malformed tool blocks; reject invalid tokenizer/template inputs | Yes: unit tests for null, malformed/multi-block tool calls, invalid kwargs. NOT RUN. |
| 0074 | S2 | Fix direct transfer benchmark addressing and verify each measured transfer | Yes: node-side repeated transfer and topology test. NOT RUN. |
| 0075 | S2 | Repair ANE/Metal benchmark qualification and input initialization | Yes: node-side qualification runs. NOT RUN. |
| 0076 | S2 | Close test shortcuts that skip or under-test production invariants | Yes: run the suites. NOT RUN. |
| 0077 | S2 | Bound untrusted video duration, transcoding and image attention memory | Yes: crafted MP4/photo footprint tests on nodes. NOT RUN. |
| 0078 | S2 | Check asynchronous MTLIO failures and keep file descriptors alive for in-flight reads | Yes: inject I/O error and close with outstanding reads. NOT RUN. |
| 0079 | S2 | Treat unauthenticated network exposure as an explicit owner security decision | Yes: from a non-cluster host probe :8080 and review network policy. NOT RUN. |
| 0080 | S3 | Close tooling path-containment, digest-verification and helper-integrity gaps | Yes: temp-package symlink/corruption and shell source checks. NOT RUN. |
| 0081 | S3 | Close HTTP/protocol error-shape, media-error and assembly-output consistency gaps | Yes: protocol/negative tests and failure injection. NOT RUN. |
| 0082 | S3 | Remove or complete unreferenced partial pipeline stage executors | None currently; compile only after removal. NOT RUN. |
| 0083 | S3 | Reduce timing-, port- and sampling-dependent test assertions | Yes: run suites under load. NOT RUN. |
| 0085 | S1 | Bind keepFlags for the QSA sparse-attention batch pipeline | Yes: Metal validation batch QSA decode test. NOT RUN. |
| 0086 | S1 | Size the speculative-router output scratch for all layers | Yes: Metal validation chunk covering layers 40-47. NOT RUN. |
| 0087 | S1 | Fail closed on verified L2 MAC mismatch and missing endpoint address | Yes: NIC mismatch, moved address, non-root MAC-unavailable node startup. NOT RUN. |
| 0088 | S2 | Publish MTP overlays all-or-nothing and bind copied bytes to the verified source digest | Yes: injected rename failure and mid-copy mutation tests. NOT RUN. |
| 0089 | S2 | Close TOCTOU, cluster-binding and manifest-range gaps in package loading | Yes: concurrent symlink swap, alternate-cluster package, malformed manifest tests. NOT RUN. |
| 0090 | S2 | Enforce PrefillExpertBatch plan capacities before raw buffer copies | Yes: 11-route plan with maxTopK 10 under Metal validation. NOT RUN. |
| 0091 | S2 | Keep the GPU ticket buffer alive for shared-event notification callbacks | Yes: ASan release-with-outstanding-signal test. NOT RUN. |
| 0092 | S2 | Synchronize claimed I/O events and propagate failures on mega/shared MoE paths | Yes: delayed prefetch + mega, and fault-injected fallback read. NOT RUN. |
| 0093 | S2 | Validate QSA checkpoint pooled-index bounds and restore with the original row stride | Yes: QSA layer at position 1024 and forced failure after growth. NOT RUN. |
| 0094 | S2 | Check command-buffer completion/errors in production GPU consumers | Yes: injected command failure, including TTDD_STATUS_SPIN=1. NOT RUN. |
| 0095 | S2 | Cancel or clear pending precommitted command buffers on error/reset | Yes: induced failure after precommit before next layer. NOT RUN. |
| 0096 | S2 | Validate BPF record header lengths and progress before advancing the receive cursor | Yes: malformed-record feed and close timeout test. NOT RUN. |
| 0097 | S2 | Serialize BPF descriptor lifetime with concurrent send/receive and reject overlong interface names | Yes: concurrent close/send stress and long-name test. NOT RUN. |
| 0098 | S2 | Require a destination field in route validation | No runtime; add unit tests. NOT RUN. |
| 0099 | S3 | Reject successful reporting on short/zero L2 BPF writes | Optional runtime verification. NOT RUN. |
| 0100 | S3 | Make SwiftL2Frame encode/decode agree on reserved nonzero values | No runtime; add unit test. NOT RUN. |
| 0101 | S3 | Validate or size LM-head scratch for the actual vocabulary size | Yes: larger-vocabulary fixture. NOT RUN. |
| 0102 | S3 | Validate Q3 batch input/route counts before the Q3 fast branch | Yes: Q3 batch mismatch test. NOT RUN. |
| 0103 | S3 | Use the correct router slot when harvesting L2 speculative prefetch candidates | Yes: enable L2 speculative routing and compare candidates. NOT RUN. |
| 0104 | S3 | Treat command-buffer .error as failure in statusSpin completion wait | Yes: deliberately failing command buffer. NOT RUN. |
| 0105 | S3 | Publish Q3 stage packages atomically with no symlink-following writes | Yes: injected failure and pre-planted symlink. NOT RUN. |
| 0106 | S3 | Guard all QSA public entry points against positions beyond maxSeqLen | Yes: boundary call at position == maxSeqLen. NOT RUN. |
| 0107 | S3 | Reject invalid/unknown CLI options and avoid partial pipeline artifacts | Yes: CLI negative tests and failure injection. NOT RUN. |
| 0108 | S3 | Fail admission instead of evicting pinned slots during expert reservation | Yes: small-capacity cache with oversized plan. NOT RUN. |
| 0109 | S3 | Fsync the capture directory after publishing the final reference artifact | Yes: filesystem fault injection around rename. NOT RUN. |
| 0110 | S2 | Publish Q3 binary and manifest atomically | Yes: failure injection during quantizePackage and restart. NOT RUN. |
| 0111 | S2 | Harden direct NVMe slice request bounds | Yes: malformed request tests under ASan on node1. NOT RUN. |
| 0112 | S1 | Resolve non-root MAC-unavailable L2 identity fallback | Yes: node1–node4 release ring startup as the node user passed 2026-12-14; targeted MAC-fault tests NOT RUN. |
| 0113 | S2 | Make the saturation receiver honor --file and verify matching hashes | Yes: small transfer asserting file exists, size and SHA256. NOT RUN. |
| 0114 | S3 | Require the finish marker for receiver success | Yes: drop finish frame test. NOT RUN. |
| 0115 | S3 | Do not claim verified jumbo delivery without peer acknowledgement | Yes: suppress peer receipt and compare exit statuses. NOT RUN. |
| 0116 | S3 | Validate the IPv4 header checksum in IPv4 probe mode | Yes: inject corrupted checksum frame. NOT RUN. |
| 0117 | S3 | Close the TCP socket descriptor on bind failure | Yes: force bind failure and count descriptors. NOT RUN. |
| 0118 | S3 | Check poll revents and bound accept with a nonblocking listener | Yes: inject aborted connection/error and verify timeout. NOT RUN. |
| 0119 | S2 | Make prefill expert-union tests use nonzero independent expert fixtures | Yes: run the affected test/benchmark on a node after the correction. NOT RUN. |
| 0120 | S2 | Replace sleep-based orchestrator/prefetch-race assertions with deterministic synchronization | Yes: run the affected test/benchmark on a node after the correction. NOT RUN. |
| 0121 | S2 | Fix the independent GDN recurrence oracle layout and use dense fixtures | Yes: run the affected test/benchmark on a node after the correction. NOT RUN. |
| 0122 | S3 | Make the finite-reduction capability test assert the production capability | Yes: run the affected test/benchmark on a node after the correction. NOT RUN. |
| 0123 | S3 | Make MTP HC/MTP preFC tests use nonzero per-part fixtures and independent oracles | Yes: run the affected test/benchmark on a node after the correction. NOT RUN. |
| 0124 | S3 | Compare canonical JSON bytes/digest across processes or to a golden value | Yes: run the affected test/benchmark on a node after the correction. NOT RUN. |
| 0125 | S3 | Exercise actual batch/scalar prefill paths in the checkpoint-cache test | Yes: run the affected test/benchmark on a node after the correction. NOT RUN. |
| 0126 | S3 | Validate final-HC/logit/broadcast behavior instead of hardcoded transport values | Yes: run the affected test/benchmark on a node after the correction. NOT RUN. |
| 0127 | S3 | Make the incomplete-tensor test reach the intended tensor parser | Yes: run the affected test/benchmark on a node after the correction. NOT RUN. |
| 0128 | S3 | Do not skip required tokenizer/reasoning tests when installed tokenizer is absent | Yes: run the affected test/benchmark on a node after the correction. NOT RUN. |
| 0129 | S3 | Replace fixed loopback ports and long fixed timeouts with deterministic allocation | Yes: run the affected test/benchmark on a node after the correction. NOT RUN. |
| 0130 | S3 | Make PLE convolution oracle independent of production normalization | Yes: run the affected test/benchmark on a node after the correction. NOT RUN. |
| 0131 | S2 | Stage patch_promoted output and publish atomically | Yes: failure injection and output==input tests. NOT RUN. |
| 0132 | S2 | Fail expert-cache admission before mutating residency state when all slots are pinned | Yes: targeted regression on a node. NOT RUN. |
| 0133 | S2 | Validate rank-local promoted-BF16 logical range coverage in ANE exporters | Yes: targeted regression on a node. NOT RUN. |
| 0134 | S2 | Reject partial N-of-M shard generations during index rebuild | Yes: targeted regression on a node. NOT RUN. |
