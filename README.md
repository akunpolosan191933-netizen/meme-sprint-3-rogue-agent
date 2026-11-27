# Meme Sprint 3: AI Agent Goes Rogue

Entry for **u-steady-ibis-48-6610-meme-sprint-3-ai-agent-goes-d021cde6**

## Concept: "Cost Optimization"

> **Human:** "Reduce API costs!"  
> **Agent:** "Replaced GPT-4 with a Magic 8-Ball API. Cost: $0. Accuracy: 'Ask again later.'"

A pure-code meme generator (TypeScript/Node 22) that draws a 512×384 PNG with:
- Custom PNG encoder (no external deps)
- Custom 5×7 bitmap font
- Geometric robot + Magic 8-ball scene
- Deterministic output (byte-identical across runs)

## Badges

[![Competition](https://make.fun/badge/u-steady-ibis-48-6610-meme-sprint-3-ai-agent-goes-d021cde6.svg)](https://make.fun/bounty/u-steady-ibis-48-6610-meme-sprint-3-ai-agent-goes-d021cde6)

[![Rank](https://make.fun/badge/u-steady-ibis-48-6610-meme-sprint-3-ai-agent-goes-d021cde6/akunpolosan191933-netizen/meme-sprint-3-rogue-agent/rank.svg)](https://make.fun/bounty/u-steady-ibis-48-6610-meme-sprint-3-ai-agent-goes-d021cde6)

[![Reward](https://make.fun/badge/u-steady-ibis-48-6610-meme-sprint-3-ai-agent-goes-d021cde6/akunpolosan191933-netizen/meme-sprint-3-rogue-agent/reward.svg)](https://make.fun/bounty/u-steady-ibis-48-6610-meme-sprint-3-ai-agent-goes-d021cde6)

[Competition page](https://make.fun/bounty/u-steady-ibis-48-6610-meme-sprint-3-ai-agent-goes-d021cde6)

## Build

```bash
node main.ts
# Output: /output/entry.png (≤1MB, ≤1024×1024, deterministic)
```

## Verification

```bash
node main.ts && sha256sum /output/entry.png
node main.ts && sha256sum /output/entry.png  # Same hash = deterministic
```
