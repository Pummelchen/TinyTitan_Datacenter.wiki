# Node1 LLM tooling prerequisites

Audit of `node1`, 2026-12-17, originally recorded against source HEAD `6089603a`;
the requested optional local toolchain was installed later the same day via
Homebrew and documented in `6c4e2630`. No TTDD deployment was restarted or changed.
The full version with checks and rationale is in the repository:
[Node1 LLM tooling prerequisites](https://github.com/Pummelchen/TinyTitan_Datacenter/blob/audit/2026-12-14/docs/redesign/2026-12-17-node1-llm-tooling-prerequisites.md).

## The short version

- **Server-side function/custom tool calls need no extra packages.** TTDD
  generates the Qwen tool call and returns it; the client executes the function.
- **Qwen Cloud built-in tools run on Qwen Cloud.** `web_search`,
  `web_extractor`, `code_interpreter`, `t2i_search`/`i2i_search` (Qwen Cloud's
  `web_search_image`/`image_search`), `pdf_parsing` and MCP need no local
  browser, Python sandbox, Jupyter, search engine, OCR or image-search stack.
  They need outbound HTTPS/DNS/TLS trust, a region-specific Qwen Cloud key, and
  a `ttdd` binary built with the cloud gateway.
- **Agent CLIs are a client choice.** If OpenCode/Claude Code/Codex/Qwen Code
  runs on node1 and executes shell tools there, install that CLI and the shell
  utility baseline. Prefer the MacBook as the agent host; node1 has 8 GiB and is
  the serving node.
- The running `ttdd` is still `81cb7dd0`, which predates the cloud gateway.
  Rebuild/redeploy from `35786b01` or later and set
  `TTDD_QWENCLOUD_API_KEY`/`DASHSCOPE_API_KEY` before cloud tools work.
- `opencode` is **not installed** on node1. The Homebrew formula is `2.5.1`;
  install it only if node1 is deliberately an agent host (`brew install opencode`).
- No Qwen Cloud key is configured on node1. The cloud endpoint is reachable:
  the unauthenticated `models` probe returned HTTP 401 with TLS verification 0.
  That proves DNS/TLS/egress, not a valid key or billing.
- **Optional local toolchain installed** on 2026-12-17: ffmpeg, ImageMagick,
  Tesseract, pandoc, Poppler, qpdf, cmake, ninja, pkg-config, swift-format,
  swiftformat, watchman and socat. They are client-side development tools, not
  TTDD server or Qwen Cloud requirements.

## Required (all present unless noted)

| Requirement | Node1 state |
| --- | --- |
| macOS 27.2.1, Xcode 27.2, Swift 6.4.2 | present |
| TTDD build/serving checkout under `~/Downloads/TTDD` | present |
| Local model package `models/qwen38-flash-next-hybrid` | present |
| Thunderbolt ring and management/internet route on `en1` | configured; default route remains `en1` |
| `ttdd` binary built from cloud-gateway source | **missing from running binary** (`81cb7dd0`) |
| Outbound HTTPS to Qwen Cloud region | reachable (`http=401 tls_verify=0`) |
| DNS + trusted CA certificates | present; TLS verification succeeds |
| Qwen Cloud API key (`TTDD_QWENCLOUD_API_KEY` or `DASHSCOPE_API_KEY`) | **missing** |
| Optional region/model env: `TTDD_QWENCLOUD_BASE_URL`, `TTDD_QWENCLOUD_ANTHROPIC_BASE_URL`, `TTDD_QWENCLOUD_MODEL` (default `qwen4-35b-a3b`), `TTDD_QWENCLOUD_TIMEOUT_SECONDS` | not set |

TTDD's build pulls and compiles SwiftPM/XGrammar dependencies. It does not
require system Python, Node, CMake or a second Swift toolchain.

## Recommended baseline (all present)

These are the operational/diagnostic tools verified on node1:

| Tool | Version/state |
| --- | --- |
| Homebrew (`/opt/homebrew`) | present |
| git | 2.54.0 |
| curl | 8.7.1 |
| wget | present |
| jq / yq | 1.8.2 / 4.54.3 |
| ripgrep (`rg`) / fd | 16.0.0 / 10.5.2 |
| python3 / pip3 / uv | 3.15.3 / present / present |
| node / npm / npx | 26.15.0 / 11.21.3 |
| tmux / screen | 3.8a / present |
| openssl | 4.1.1 |
| dig / host / nc | present |
| ssh / rsync / scp / unzip / tar / xz / zstd | present |
| sqlite3 | present |
| swiftlint | 0.65.1 |
| shellcheck / shfmt | present |
| ruff / pytest / pydantic / cryptography | present |
| gh | 2.107.0 |
| btop / htop / tree / bat | present |
| tailscale / iperf3 | present |
| Homebrew ca-certificates | present |

`curl` is recommended for diagnostics; the TTDD gateway itself uses Swift
URLSession and does not depend on the curl binary at runtime.

## Recommendation by role

| Role | Add/install | Notes |
| --- | --- | --- |
| Agent host on node1 | `opencode` (system CLI; Homebrew 2.5.1) | missing now; not required for the server. OpenCode needs `ripgrep`, present. |
| Other agent clients | `claude`, `codex`, `qwen` | missing; optional client choices |
| Local media work | `ffmpeg`, `magick`, `tesseract` | installed 2026-12-17; only for local media/image tasks |
| Local document work | `pandoc`, Poppler (`pdftotext`/`pdfinfo`), `qpdf` | installed 2026-12-17; not needed for TTDD media or Qwen Cloud PDF parsing |
| Native builds outside SwiftPM | `cmake`, `ninja`, `pkg-config` | installed 2026-12-17; TTDD/XGrammar build does not need them |
| Formatting outside the lint gate | `swift-format` / `swiftformat` | installed 2026-12-17; the repo gate is SwiftLint |
| Local sandboxed execution | Docker | installed, but not needed for Qwen Cloud code interpreter; 8 GiB memory pressure |
| JS watch tooling | `watchman` | installed; not needed for TTDD |

### Installed optional toolchain (2026-12-17)

These are for local agent/client work, not TTDD server dependencies or Qwen
Cloud hosted tools:

| Group | Tools and observed versions |
| --- | --- |
| Local media | `ffmpeg` 9.1, ImageMagick 7.1.2-37 (`magick`), Tesseract 5.5.5 (`eng` + `osd`) |
| Local documents | `pandoc` 3.14, Poppler 26.12.0 (`pdftotext`, `pdfinfo`), `qpdf` 12.4.3 |
| Native builds | `cmake` 4.5.1, `ninja` 1.13.2, `pkg-config` 3.0.11 (Homebrew `pkgconf`) |
| Other developer tools | `swift-format` 604.0.0, `swiftformat` 0.64.8, `watchman` 2026.12.07.00, `socat` 1.8.1.3 |

Install command:

```sh
HOMEBREW_NO_AUTO_UPDATE=1 brew install \
  ffmpeg imagemagick tesseract pandoc poppler qpdf \
  cmake ninja pkg-config swift-format swiftformat watchman socat
```

The default `ffmpeg`/`imagemagick` formulae were installed (not `-full`),
Tesseract only has English/OSD data, and no LaTeX/PDF engine was installed for
pandoc. Install `tesseract-lang` or a TeX engine only if that work is needed.

## Do not install for Qwen Cloud tools

Do not duplicate provider-managed capabilities on node1:

- local Python code-interpreter/Jupyter services;
- browser automation, Playwright/Selenium, SearXNG or scraper stacks for
  `web_search`/`web_extractor`;
- local image-search/similarity stacks for `t2i_search`/`i2i_search`;
- local PDF/OCR services intended to replace Qwen Cloud `pdf_parsing` (the
  installed `pdftotext`/Tesseract tools are for explicit local client work);
- local Node/Python MCP hosts for Qwen Cloud-hosted MCP;
- local LLM runtimes (Ollama, MLX, llama.cpp, vLLM) — TTDD uses its own
  distributed runner and the opt-in Qwen Cloud route.

The optional local media/document tools installed on node1 are for explicit
client-side work and do not replace Qwen Cloud built-ins. TTDD does not
implement a local execution mode for those provider tools. `code_interpreter`
and the other provider tools execute and are billed on Qwen Cloud.

## Preflight on node1

```sh
set +e
for c in swift xcodebuild brew git curl jq yq rg fd python3 uv node npm \
         tmux openssl dig host nc ssh rsync sqlite3 swiftlint gh; do
  command -v "$c" >/dev/null 2>&1 || echo "MISSING: $c"
done
for c in ffmpeg magick tesseract pandoc pdftotext pdfinfo qpdf \
         cmake ninja pkg-config swift-format swiftformat watchman socat; do
  command -v "$c" >/dev/null 2>&1 || echo "MISSING optional: $c"
done
if [ -n "${TTDD_QWENCLOUD_API_KEY:-${DASHSCOPE_API_KEY:-}}" ]; then
  echo "Qwen Cloud key: present (value not shown)"
else
  echo "Qwen Cloud key: MISSING"
fi
curl -sS -o /dev/null \
  -w 'qwencloud probe: http=%{http_code} tls_verify=%{ssl_verify_result}\n' \
  --max-time 15 \
  https://ap-southeast-1.maas.qwencloudapi.com/compatible-mode/v1/models
command -v opencode >/dev/null 2>&1 || echo "opencode: missing (only needed for an agent host)"
```

2026-12-17 actual result:

```
Qwen Cloud key: MISSING
qwencloud probe: http=401 tls_verify=0
opencode: missing (only needed for an agent host)
```

No required baseline command was missing. The optional loop was added after the
post-audit installation; all optional commands are present as of 2026-12-17.

## Efficiency and safety

- Keep model traffic on the Thunderbolt ring and the default route on `en1`;
  never add a default route over Thunderbolt.
- Prefer the MacBook as the agent/client host; node1's 8 GiB is the serving
  budget.
- Use `rg`/`fd` for search in agent loops, `uv` for Python environments and
  per-project installs instead of global upgrades.
- Qwen Cloud tools add network latency and provider cost; use them only when the
  request declares the tool or the configured cloud model.
- TTDD has no API authentication. While a Qwen Cloud key is set, keep the
  endpoint loopback/SSH-tunnelled or behind an authenticated proxy.
- Never put the API key in the repository, logs or the OpenCode config; use the
  process or LaunchDaemon environment and a region-appropriate key.

## Sources

- Repository: [Node1 LLM tooling prerequisites](https://github.com/Pummelchen/TinyTitan_Datacenter/blob/audit/2026-12-14/docs/redesign/2026-12-17-node1-llm-tooling-prerequisites.md)
- Repository: [Qwen4 cloud tools and the Qwen Cloud gateway](https://github.com/Pummelchen/TinyTitan_Datacenter/blob/audit/2026-12-14/docs/redesign/2026-12-17-qwen4-cloud-tools-gateway.md)
- [Qwen Cloud Responses API](https://docs.qwencloud.com/api-reference/chat/openai-responses)
- [Qwen Cloud built-in tools](https://docs.qwencloud.com/developer-guides/tool-calling/function-calling)
