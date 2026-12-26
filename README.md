# DistillDiff — Agent Skill & Remote MCP Server

Decide whether to **keep a prompt-cached frontier model**, **switch to a fine-tuned small model** (serverless LoRA or dedicated GPU), or treat evidence as **insufficient** — using **cost per verified outcome**, payback timelines, and 4B–32B VRAM / KV-cache concurrency cliffs.

- **Flagship WakeSym study:** https://distilldiff.danielhabibiofficial.workers.dev/studies/wakesym
- **Hugging Face benchmark dataset (zero-PII aggregates):** https://huggingface.co/datasets/WellDunDun/distilldiff-wakesym-benchmark
- **Zero-upload browser ROI & VRAM calculators:** https://distilldiff.danielhabibiofficial.workers.dev/audit · https://distilldiff.danielhabibiofficial.workers.dev/vram
- **Single-fetch agent reference:** https://distilldiff.danielhabibiofficial.workers.dev/llms-full.txt
- **Remote Streamable HTTP MCP endpoint:** `https://distilldiff.danielhabibiofficial.workers.dev/mcp` (no API key, stateless, zero affiliate links)
- **Install the Agent Skill:** `npx skills add WellDunDun/distilldiff`

## Connect Remote MCP

**Claude Code**
```sh
claude mcp add --transport http distilldiff https://distilldiff.danielhabibiofficial.workers.dev/mcp
```

**Cursor / Streamable HTTP JSON**
```json
{
  "mcpServers": {
    "distilldiff": {
      "url": "https://distilldiff.danielhabibiofficial.workers.dev/mcp"
    }
  }
}
```

> **Evidence discipline:** Calculator outputs are modeled USD under explicit setup, throughput, and rate assumptions — never proof of model quality or actual billed invoices. On the WakeSym held-out study, observed `0/76` false wakes establishes only a `<= 3.9%` Clopper-Pearson 95% upper bound (insufficient evidence for a `1%` ceiling), and local 4-bit MLX fails a 5-second latency SLA at `8.79s` p95. Zero affiliate links.

MIT · Daniel Petro
