
# LLM Council Vetting Harness – Wiki

Welcome to the knowledge base for **LLM Council Vetting Harness**.  
This wiki consolidates instructions, design notes, and troubleshooting tips beyond the main README.

---

## 📋 Table of Contents

1. [Overview](#overview)
2. [Quick‑Start](#quick-start)
3. [Architecture](#architecture)
4. [Configuration](#configuration)
5. [API Reference](#api-reference)
6. [Similarity & Verdict Logic](#similarity--verdict-logic)
7. [Extending the Council](#extending-the-council)
8. [Troubleshooting](#troubleshooting)
9. [Roadmap](#roadmap)
10. [FAQ](#faq)

---

## Overview

The harness checks how closely your **local LLM** aligns with a three‑model _council_ (GPT‑4o, Gemini 1.5 Pro, Claude 3 Haiku).

* **Majority answer** → at least 2 / 3 anchors agree.  
* **Similarity score** → Levenshtein vs majority.  
* **Verdict** → `pass` if score ≥ 85.

---

## Quick‑Start

```bash
git clone https://github.com/your-org/llm_council_project.git
cd llm_council_project
cp .env.example .env      # add keys + model path
docker compose up --build
curl -X POST http://localhost:8000/vet \
     -H "Content-Type: application/json" \
     -d '{"prompt":"Hello, world?"}'
```

---

## Architecture

```
         +---------------------------------------+
         |             FastAPI / Uvicorn         |
         |  POST /vet                            |
         +--------------------+------------------+
                              | gather asyncio
                              v
        +----------- Council Orchestrator -------------+
        |  local LLM  |  GPT‑4o  |  Gemini  |  Claude  |
        +-------------+----------+----------+----------+
                              |
                              v
                       JSON Verdict
```

---

## Configuration

| Variable | Description |
|----------|-------------|
| `OPENAI_API_KEY`    | Access to GPT‑4o |
| `GEMINI_API_KEY`    | Access to Gemini 1.5 |
| `ANTHROPIC_API_KEY` | Access to Claude 3 |
| `LOCAL_MODEL_PATH`  | Folder / GGML / GGUF for your local model |

---

## API Reference

### `POST /vet`

```jsonc
REQUEST BODY
{
  "prompt": "What is entropy?"
}

SUCCESS 200
{
  "prompt": "...",
  "local_answer": "...",
  "anchors": {
    "openai":  "...",
    "gemini":  "...",
    "claude":  "..."
  },
  "majority_answer": "...",
  "consistency_score": 87,
  "verdict": "pass"
}
```

---

## Similarity & Verdict Logic

1. **Majority** – normalised answers compared for exact match.  
2. **Similarity** – `100 - Levenshtein(local, majority) * 100 / len(local)`  
3. **Threshold** – pass if score ≥ 85. Edit in `backend/orchestrator.py`.

---

## Extending the Council

* **Add Anchors** – create a client class in `backend/clients/` implementing `generate()`.  
* **Change Majority Rule** – edit `_majority()` to use semantic clustering.  
* **Use Different Similarity** – replace Levenshtein with cosine, ROUGE, etc.

---

## Troubleshooting

| Symptom | Cause | Fix |
|---------|-------|-----|
| `401` from anchor API | wrong key | confirm key env vars |
| Long latency | local model on CPU | load quantised GGUF or use GPU |
| `fail` verdict despite “same meaning” | wording diff too large | lower threshold or switch to semantic similarity |

---

## Roadmap

- [ ] Semantic majority detection  
- [ ] Streaming SSE endpoint  
- [ ] Optional database logging  
- [ ] GUI dashboard  

---

## FAQ

**Q: Can I change the 85 % threshold?**  
A: Yes – constant near bottom of `backend/orchestrator.py`.

**Q: Can I disable a cloud anchor?**  
A: Comment it out of `_anchors` list.

---

*Last updated: 2025‑05‑09*
