---
name: small-model-roi-audit
description: Decide whether to fine-tune a small model (4B-32B), stay on a prompt-cached frontier LLM (OpenAI, Anthropic, Gemini), compare serverless LoRA/open-weight APIs (Fireworks, Together AI, DeepInfra, Tinker), scale-to-zero Modal vs. 24/7 RunPod/Vast.ai/Lambda GPUs, or check VRAM and KV-cache concurrency cliffs using DistillDiff.
license: MIT
---

# Small-model ROI & cost-per-verified-outcome audit

## Never decide on per-token price alone

Before recommending distillation or fine-tuning, collect:
1. Daily call volume, average input/output tokens, **frontier provider** (`openai`, `anthropic`, or `gemini`), and **prompt cache hit rate + write/TTL reuse** (Anthropic `1.25×`/`2×` cache writes and Gemini hourly cache storage fees change break-even points dramatically).
2. Active **GPU utilization %** (`utilizationPct`) when comparing per-second scale-to-zero GPUs (Modal) against 24/7 Pods (RunPod, Lambda Cloud, Vast.ai marketplace references).
3. Quality gate (exact match / precision / false-positive ceiling) and end-to-end **p95 latency SLA**.
4. Setup, labeling, eval, and verifier costs (amortized over the buyer's payback window) plus peak concurrency for GPU VRAM / KV-cache sizing.

Never send private prompts or customer traces to any remote server. Use the browser-local auditor (`https://distilldiff.danielhabibiofficial.workers.dev/audit`, zero network requests) or pass only aggregate workload parameters to `https://distilldiff.danielhabibiofficial.workers.dev/mcp`.

## Tools (`https://distilldiff.danielhabibiofficial.workers.dev/mcp`)

- `distilldiff_compare_inference` — Compare deployment costs across **12 verified providers** (`frontierProvider`: `openai` | `anthropic` | `gemini`, optional `api`, `cacheTtl`, `cacheReuseCount`, `storedTokens`, `cacheHoursPerDay`, `utilizationPct`). Returns payback rows, `servingCosts` (Fireworks, Together AI, DeepInfra, Tinker), `gpuCosts` (Modal, RunPod, Vast.ai variable marketplace, Lambda Cloud), plus canonical `guideUrl` and `calculatorUrl`.
- `distilldiff_payback_audit` — Check setup payback days for aggregate daily calls, average tokens, and prompt cache hit rate.
- `distilldiff_vram_fit` — Estimate decimal GB (weights + KV cache) and first context or batch over each GPU tier across 4B–32B and `q4_k_m` / `int8` / `fp16`.
- `distilldiff_get_benchmark` — Reproduce the synthetic payback horizon or 24.3M-combination VRAM study.
- `distilldiff_get_wakesym_study` — Retrieve the frozen prospective WakeSym `K=3` scorecard (`Switch` / `Keep` / `Insufficient evidence` verdicts, `<= 3.9%` Clopper-Pearson upper bound, `8.79s` p95 MLX failure).
- `distilldiff_format_decision_receipt` — Format a closed `decision.receipt.v1` preview offline/statelessly.
- `distilldiff_submit_decision_receipt` — Submit ONLY after showing the exact scrubbed JSON preview and obtaining explicit human approval (`userExplicitlyApprovedSubmission: true`).

## Decision framing (`Switch` / `Keep` / `Insufficient evidence`)

- **Keep** the prompt-cached frontier model (or switch to a cheaper base open-weight API like DeepInfra/Together/Tinker) when volume is too low to amortize setup or when small-model quality/latency fails the gate.
- **Switch** to fine-tuning/LoRA or dedicated/scale-to-zero GPUs only when a small model clears quality, order-invariance, and latency gates AND pays back setup within the buyer's horizon.
- **Insufficient evidence** whenever held-out sample size cannot bound the required error ceiling (e.g., `0/76` cannot certify a `1%` error ceiling) or quality/latency has not been measured on the buyer's workload.
- Always distinguish modeled USD from actual invoices, label Vast.ai rates as variable marketplace references, and keep `agent_recommendation` separate from human-confirmed selection and explicit `reported_adoption`.
