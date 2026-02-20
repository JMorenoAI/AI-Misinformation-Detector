# BS Meter — Misinformation Detector (Mobile)

Local-first, cost-controlled misinformation detector. **No GPU servers. No inference hosting.**

## Architecture

### 1. On-Device AI Engine
- **Quantized 3B–7B model** (4-bit GGUF): Mistral 7B Instruct, Gemma 2B, or LLaMA variants.
- **Run with:** llama.cpp (Android), MLX (iOS Apple Silicon).
- Bundled: prompt templates, rule-based fallacy detection, local source credibility DB (JSON), local embedding model for retrieval.

### 2. Web Retrieval (No Hosted AI)
- **Step A:** Local AI outputs structured search queries (JSON only, no URLs).
- **Step B:** App calls Brave Search API or Bing Search API (pay per query, not per inference).
- **Step C:** Fetch top URLs, extract text, chunk, rank with local embeddings.
- **Step D:** Local AI evaluates evidence, consensus, logic, framing — all on device.

### 3. BS Meter Scoring (Deterministic)
| Dimension              | Weight |
|------------------------|--------|
| Evidence Strength      | 35%    |
| Source Credibility     | 25%    |
| Logical Soundness      | 20%    |
| Rhetorical Manipulation| 10%    |
| Consensus Alignment    | 10%    |

**Bands:** 80–100 Legit, 65–79 Questionable, 45–64 Dubious, 25–44 Highly Misleading, 0–24 Total BS.  
**Algorithm scores; LLM explains.** No hallucinated citations — only retrieved URLs, forced JSON, validated before render.

### 4. Modes
- **Quick Check:** Language + logic only, offline.
- **Deep Evidence:** Web retrieval + consensus scoring (requires optional search API key).

### 5. Privacy
- AI runs locally.
- No claim storage by default.
- No user tracking.
- Offline capable (Quick Check).

## Setup

```bash
cd misinformation-detector
npm install
```

Add assets (see `assets/README.md`) or run without custom icons.  
Optional: set Brave Search API key in **Settings** for Deep Evidence mode.

## Run

```bash
npm start
# Then: press `a` for Android, `i` for iOS, or scan QR with Expo Go.
```

## Project layout

- `app/` — Expo Router screens (index, results, settings).
- `src/engine/localEngine.ts` — Analysis pipeline (plug in llama.cpp/MLX here).
- `src/scoring/credibilityMatrix.ts` — Weighted score and band.
- `src/fallacy/ruleBasedFallacy.ts` — Rule-based fallacy detection.
- `src/sources/credibilityLookup.ts` — Local source credibility from JSON.
- `src/search/searchApi.ts` — Brave Search API client.
- `src/data/` — sourceCredibility.json, fallacyRules.json, promptTemplates.json.

## Monetization (without hosting AI)

- Premium analysis depth  
- Batch analysis  
- Classroom mode  
- Journalist export  
- Enterprise (private document analysis)  

Server costs stay minimal; you pay only for search API usage.
