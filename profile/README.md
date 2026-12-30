# Waddle Studio 🐧

Small steps, steady shipping. An independent studio building data and AI software around everyday decisions in Taiwan.

API-first architecture · Explainable results · Specs before code

---

## Projects

### ⭐ [Review Trust Analyzer](https://github.com/WaddleStudio/review-trust-analyzer)

Scores the credibility of Google Maps reviews. Rules and a machine learning model score each review, and a local LLM judges the borderline cases. Those cases then go to a human labeling queue.

`Python` `FastAPI` `scikit-learn` `Sentence-Transformers` `Qwen3 via Ollama`

**Status:** Working prototype. Evaluation so far uses synthetic data.

### 🔗 [Knoty](https://github.com/WaddleStudio/knoty)

A relationship graph for university students, with an interactive force-directed view and path search across connections.

`TypeScript` `Next.js` `D3.js` `Supabase`

**Status:** Technical validation. The AI features are designed but not built yet.

### 🏠 [Rent Radar](https://github.com/WaddleStudio/rent-radar)

A personal tool that checks 591 for new rental listings, filters them by price, size, and metro distance, and sends matches to LINE and Discord.

`Python` `Supabase` `Playwright` `LINE Messaging API`

---

## Portfolio: CardSense

A deterministic credit card recommendation platform for Taiwan. It collects promotions from five banks, normalizes them into a shared schema, and ranks cards with explainable, traceable results. There is no LLM in the request path.

Development stopped in September 2026, and its promotion data is no longer updated. The code stays public as an engineering reference, and the [archive decision](https://github.com/WaddleStudio/cardsense-api/blob/master/ARCHIVED.md) explains what was built and why it stopped.

| Repo | Role | Stack |
|------|------|-------|
| [cardsense-api](https://github.com/WaddleStudio/cardsense-api) | Recommendation engine and REST API | Java 21, Spring Boot |
| [cardsense-extractor](https://github.com/WaddleStudio/cardsense-extractor) | Bank promotion extraction and normalization | Python, Pydantic, Playwright |
| [cardsense-contracts](https://github.com/WaddleStudio/cardsense-contracts) | Shared schemas and taxonomy | JSON Schema |
| [cardsense-web](https://github.com/WaddleStudio/cardsense-web) | Calculator and card catalog | React 19, TypeScript, Vite |

---

## How we work

Project specs and architecture notes live in [fleet-command](https://github.com/WaddleStudio/fleet-command), including ideas that have not been built yet.
