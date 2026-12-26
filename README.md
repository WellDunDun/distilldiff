# DistillDiff — Agent Skill & Remote MCP Server

Decide whether to **keep a prompt-cached frontier model**, **switch to a fine-tuned small model** (serverless LoRA, scale-to-zero GPU, or dedicated GPU), or treat evidence as **insufficient** — using **cost per verified outcome**, payback timelines, caching/utilization cliffs, and 4B–32B VRAM / KV-cache concurrency cliffs across **12 verified providers**.

- **12 Verified Providers:** OpenAI, Anthropic (Claude), Google Gemini, Fireworks AI, Together AI, DeepInfra, Tinker, Modal, RunPod, Vast.ai, Lambda Cloud, and Apple Silicon
- **Flagship WakeSym study:** https://distilldiff.danielhabibiofficial.workers.dev/studies/wakesym
- **Hugging Face benchmark dataset (zero-PII aggregates):** https://huggingface.co/datasets/WellDunDun/distilldiff-wakesym-benchmark
- **Zero-upload browser ROI & VRAM calculators:** https://distilldiff.danielhabibiofficial.workers.dev/audit · https://distilldiff.danielhabibiofficial.workers.dev/vram
- **Single-fetch agent reference (all 12 rate cards + timestamps):** https://distilldiff.danielhabibiofficial.workers.dev/llms-full.txt
- **Remote Streamable HTTP MCP endpoint:** `https://distilldiff.danielhabibiofficial.workers.dev/mcp` (no API key, stateless, zero affiliate links)
- **Glama Connector:** https://glama.ai/mcp/connectors/io.github.WellDunDun/distilldiff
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

## Key Billing Cliffs Modeled

- **Anthropic vs. OpenAI prompt caching:** Explicit 5-minute (`1.25×`) and 1-hour (`2×`) cache-write surcharges vs. warm reads (`distilldiff_compare_inference` with `frontierProvider`, `cacheTtl`, `cacheReuseCount`).
- **Gemini explicit cache storage:** Hourly per-million-token storage fees (`storedTokens`, `cacheHoursPerDay`) vs. fine-tuned small models.
- **Scale-to-zero Modal vs. 24/7 RunPod GPUs:** Per-second billing crossover (`utilizationPct` — Modal L4 beats 24/7 RunPod L4 up to `93.0421%` billed utilization).
- **Open-weight floor & marketplace variance:** DeepInfra / Together AI / Tinker serving baselines vs. RunPod, Lambda Cloud, and Vast.ai variable marketplace references.

> **Evidence discipline:** Calculator outputs are modeled USD under explicit setup, throughput, and rate assumptions — never proof of model quality or actual billed invoices. On the WakeSym held-out study, observed `0/76` false wakes establishes only a `<= 3.9%` Clopper-Pearson 95% upper bound (insufficient evidence for a `1%` ceiling), and local 4-bit MLX fails a 5-second latency SLA at `8.79s` p95. Zero affiliate links.

MIT · Daniel Petro
