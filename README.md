# Sina Estavi

London-based founder and systems builder working on AI systems engineering, deterministic developer tooling, edge web architecture, and regulated-grade software infrastructure.

- **Official website & biography:** [sinaestavi.com](https://sinaestavi.com/)
- **AI systems lab & research:** [sinaestavi.com/lab/](https://sinaestavi.com/lab/)
- **Browser engineering instruments (zero-backend, MIT):** [sinaestavi.com/lab/tools/](https://sinaestavi.com/lab/tools/)
- **Systems audio & podcast:** [sinaestavi.com/podcast/](https://sinaestavi.com/podcast/) (EN) · [sinaestavi.com/fa/podcast/](https://sinaestavi.com/fa/podcast/) (FA)
- **London speaking & briefings:** [sinaestavi.com/speaking/](https://sinaestavi.com/speaking/)
- **Social & verified channels:** [X (EN) `@SinaEstavi`](https://x.com/SinaEstavi) · [X (FA) `@SinaEstaviFA`](https://x.com/SinaEstaviFA) · [YouTube (EN) `@SinaEstavi121`](https://www.youtube.com/@SinaEstavi121) · [YouTube (FA) `@SinaEstaviFa`](https://www.youtube.com/@SinaEstaviFa) · [LinkedIn](https://www.linkedin.com/in/sina-estavi-56642663)

---

## Open Source Studio

Independent, zero-telemetry, MIT-licensed developer tools and browser-native engineering instruments designed to run locally in seconds with no API keys, no runtime dependencies, and no mandatory sign-ups.

### Flagship MIT Developer Tools
- **[SinaEstavi/denytrace](https://github.com/SinaEstavi/denytrace)** (`TypeScript` · `Zero runtime deps` · `MIT` · `Stdio MCP`) — Static cross-harness AI coding-agent permission explainer, partial-order config-PR escalation gate (`--strict`), and defensive fragility auditor (`DT001`–`DT012`, SARIF 2.1.0, P0 secret redaction, caller-data-only stdio MCP; `45/45` tests).
- **[SinaEstavi/streamabi](https://github.com/SinaEstavi/streamabi)** (`TypeScript` · `Zero runtime deps` · `MIT`) — Offline WHATWG §9.2 SSE reference decoder, Anthropic/OpenAI/Gemini reasoning-signature & Turn-2 history verifier, and deterministic chunk-invariance fuzzer + counterexample shrinker (`76/76` tests).
- **[SinaEstavi/diffveil](https://github.com/SinaEstavi/diffveil)** (`TypeScript` · `Zero runtime deps` · `MIT` · `Stdio MCP`) — Offline evidence-aware pre-completion diff and silent-regression gate (`DV001`–`DV011`, `git`/`snapshot`/`patch`, Claude Code `Stop` hook, SARIF 2.1.0, hardened caller-data-only stdio MCP; `39/39` tests, `0/71` error-level FP on benign refactor corpus).
- **[SinaEstavi/egress-fetch](https://github.com/SinaEstavi/egress-fetch)** (`TypeScript` · `Zero runtime deps` · `MIT`) — SSRF-guarded, IP-pinning fetch-shaped HTTP/HTTPS client (`v0.1.1`) for Node.js (`>=22.13`) with strict `createSafeFetch` policy fences, 128-bit IANA IPv4/IPv6 + Azure classification, per-hop redirect & header hygiene, and 98-vector loopback selftest (`38/38` real TCP/TLS tests).
- **[SinaEstavi/domslim](https://github.com/SinaEstavi/domslim)** (`TypeScript` · `Zero runtime deps` · `MIT` · `Stdio MCP`) — Offline HTML-to-Agent reading and numbered interactive action-map extractor (`e1..eN`) with untrusted-content framing, Persian ZWNJ/emoji ZWJ preservation, hidden-input redaction, and hardened stdio MCP server (`31/31` tests).
- **[SinaEstavi/cloneveil](https://github.com/SinaEstavi/cloneveil)** (`TypeScript` · `Zero runtime deps` · `MIT`) — Offline pre-flight quarantine scanner for untrusted repositories before opening them with AI coding agents, plus an RTL/Persian/emoji-safe invisible-Unicode diff engine (`30` rules, `81/81` tests, `27/27` benign multilingual fixtures clean). Companion hub at [sinaestavi.com/lab/cloneveil/](https://sinaestavi.com/lab/cloneveil/) and browser tool at [sinaestavi.com/lab/tools/unicode-diff/](https://sinaestavi.com/lab/tools/unicode-diff/).
- **[SinaEstavi/kvbreak](https://github.com/SinaEstavi/kvbreak)** (`TypeScript` · `Zero runtime deps` · `MIT`) — Privacy-first offline prompt-cache breakpoint and observed-vs-estimated cost-leak linter for Anthropic, OpenAI, and Google Gemini (`17` rules, `66/66` tests, zero prompt echo by default). Companion hub at [sinaestavi.com/lab/kvbreak/](https://sinaestavi.com/lab/kvbreak/) and browser tool at [sinaestavi.com/lab/tools/cache-diff/](https://sinaestavi.com/lab/tools/cache-diff/).
- **[SinaEstavi/leakveil](https://github.com/SinaEstavi/leakveil)** (`TypeScript` · `Zero runtime deps` · `MIT`) — Offline `.env` read firewall, value-free key inspector (`leakveil keys` + `SKILL.md`), cross-harness guard hooks, and read-only forensic transcript secret auditor for Claude Code, Codex CLI, Gemini CLI, and Cursor. Companion hub at [sinaestavi.com/lab/leakveil/](https://sinaestavi.com/lab/leakveil/).
- **[SinaEstavi/mcp-replay-ci](https://github.com/SinaEstavi/mcp-replay-ci)** (`TypeScript` · `Zero runtime deps` · `MIT`) — Deterministic Model Context Protocol (`2025-11-25` + `--experimental-spec 2026-07-28`) Streamable-HTTP & `stdio` cassette recorder, pre-disk split-SSE secret redactor, and 6-fault transport chaos CI harness (`58/58` tests). Companion hub at [sinaestavi.com/lab/mcp-replay-ci/](https://sinaestavi.com/lab/mcp-replay-ci/).
- **[SinaEstavi/model-abi-diff](https://github.com/SinaEstavi/model-abi-diff)** (`TypeScript` · `Zero runtime deps` · `MIT`) — Offline static compatibility scanner with 64 dated provenance-backed heuristics diffing JSON Schemas, MCP tool manifests, and structured-output requests across OpenAI, Anthropic, and Google Gemini (`REJECT` / `SILENT_STRIP` / `UNKNOWN`, SARIF 2.1.0, DoS-hardened `62/62` tests). Companion hub at [sinaestavi.com/lab/model-abi-diff/](https://sinaestavi.com/lab/model-abi-diff/) and browser lab at [sinaestavi.com/lab/tools/schema-validator/](https://sinaestavi.com/lab/tools/schema-validator/).

### Interactive Zero-Backend Browser Instruments
Live at [sinaestavi.com/lab/tools/](https://sinaestavi.com/lab/tools/) — strict CSP (`connect-src 'none'` on private diff tools), zero telemetry, zero uploads:
- [Invisible Unicode Diff](https://sinaestavi.com/lab/tools/unicode-diff/) · [Prompt Cache Breakpoint Diff](https://sinaestavi.com/lab/tools/cache-diff/) · [Cross-Provider Schema Validator](https://sinaestavi.com/lab/tools/schema-validator/) · [Multilingual Token Economics](https://sinaestavi.com/lab/tools/token-cost/) · [Visual Scalar Autograd](https://sinaestavi.com/lab/tools/neural-autograd/) · [RFC-6962 Merkle Proof Verifier](https://sinaestavi.com/lab/tools/merkle-verifier/)

### Engineering Principles
- **Local-first and zero-telemetry:** Every CLI runs offline by default without hidden analytics, mandatory sign-up flows, or proxy lock-in.
- **Unconditional MIT licensing:** Clean source trees, zero proprietary binary blobs, and deterministic automated test suites on Node 22 and Node 24.
- **Reproducible verification:** Version-pinned protocol and schema heuristics backed by automated CI checks and transparent limitations.
