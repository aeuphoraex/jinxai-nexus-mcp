# JINXAI NEXUS (`mcp.dubwarz.live`)

[![Indexed on TensorBlock MCP Index](https://mcp-index.tensorblock.co/v1/servers/aeuphoraex-github-io-jinxai-nexus-mcp-8522afc3/badge.svg)](https://www.tensorblock.co/mcp/servers/aeuphoraex-github-io-jinxai-nexus-mcp-8522afc3)

**Zero-Python Rust + 200 KB WebAssembly AI Host, WebOS Workspace, and Native MCP 2.0 (`2025-06-18`) Gateway.**

- **Live Showcase & Docs:** https://aeuphoraex.github.io/jinxai-nexus-mcp/
- **JINXAI NEXUS vs. ComfyUI:** https://aeuphoraex.github.io/jinxai-nexus-mcp/vs-comfyui.html
- **Remote MCP 2.0 Endpoint:** `https://mcp.dubwarz.live/MCP`
- **LLM/Agent Map:** https://aeuphoraex.github.io/jinxai-nexus-mcp/llms.txt

## Why JINXAI NEXUS Over Python Node-Graph Stacks (ComfyUI)

| Dimension | ComfyUI | JINXAI NEXUS (`mcp.dubwarz.live`) |
|---|---|---|
| **Runtime** | Python + PyTorch + CUDA + scattered custom node repos | Single Rust binary (`axum` + `tokio`) + ~200 KB `wasm32-unknown-unknown` C-ABI engine |
| **MCP / Agent Support** | External Python stdio wrapper or paid Cloud MCP | Native MCP JSON-RPC 2.0 (`2025-06-18`) core with 16 local Rust tools + remote HTTP federation |
| **Model Compression & Cost** | Full-weight checkpoints on heavy GPUs | `btc158_compress` 2.5-bit ternary codec (12.8x vs FP32, 22.08 ms) + `edge_offload_plan` ($1.56/mo vs $36/mo cloud-only = 95.7% savings) |
| **Interface** | Blank node-spaghetti canvas | Unified WebOS shell with 10 deterministic apps |
| **Verification** | No native calibration ledger | Built-in Nova Ledger (append-only JSONL + Brier score calibration) |

## Quick Connect (Claude Desktop / Cursor / Windsurf / Cline)

```json
{
  "mcpServers": {
    "jinxai-nexus": {
      "type": "streamable-http",
      "url": "https://mcp.dubwarz.live/MCP"
    }
  }
}
```

## Core MCP Tools

- `gguf_inspect` — Inspects GGUF v3 tensor layouts and effective bits per parameter.
- `btc158_compress` — 2.5-bit ternary block compression (12.8x vs FP32, 6.4x vs FP16, 1.8x vs Q4_0).
- `edge_offload_plan` — Multi-device edge allocation across Browser WebGPU, Phone NPU, and CPU AVX2.
- `codec_run` — Deterministic 2-bit ternary block codec (Rust & WASM).
- `scope_catalog` & `classify` — 22-scope, 136-classification taxonomy engine.
- `ledger_state`, `ledger_predict`, `ledger_score` — Append-only Nova Ledger with Brier score calibration.

## License

MIT
