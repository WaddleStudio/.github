# Waddle Studio 🐧

Small steps, steady shipping. An independent studio building data and AI software around everyday decisions in Taiwan.

API-first architecture · Explainable results · Specs before code

---

## Projects

### 🗺️ Taiwan Spatial Intelligence

Answers one question that navigation apps do not: **when a new rail line opens, how many minutes will my commute change?** It compares the same trip before and after an unopened line, using its own door-to-door commute engine for northern Taiwan.

**[Try the public demo](https://taiwan-metro-before-after.onrender.com/)** (recorded results, no login, in Chinese). The full app is in private testing and the source code is private.

**Rail opening impact**
- Before and after comparison between any two points, across nine what-if scenarios: the Wanda, Circular, Xizhi-Donghu, and Keelung lines, and the Sanying Line extension to Bade.
- Benefit maps showing which parts of Taipei, New Taipei, and Keelung would reach 24 work locations at least five minutes faster, and where transit would stop being slower than driving or riding a scooter.
- Benefit maps for Taoyuan and Yilan, covering the Sanying extension, the Taoyuan Green Line, and the high-speed rail extension.
- Corridor analysis that tests the nine scenarios against 10 busy morning commutes that need transfers or detours.
- A catalog of rail projects across Taiwan, partly complete, with official sources, target-date timelines, and delay flags.

**Commute engine**
- Three ways to plan: leave now, leave at a set time, or arrive by a set time. Arrive-by also checks whether you would still be on time after missing the first metro or finding no YouBike.
- Combines metro, light rail, airport metro, Taiwan Railway, city buses, intercity coaches, YouBike, and walking. Bus coverage is limited to routes with reliable travel times.
- Live inputs where available: bus arrivals, train delays, and YouBike stock, plus estimated odds of finding a bike or an empty dock on arrival at Taipei stations.
- Search by address, landmark, shop name, coordinates, map pin, or current location.

**Trip details**
- Suggested metro car for the nearest exit or transfer, and an experimental live view of how crowded each car is.
- Rain and weather at YouBike stations, and how much of a walk is sheltered.
- Fares, and a 30-day comparison of commuter passes against paying per trip.
- Trip recording that compares each predicted step with what actually happened.

**How results are checked**
- Every result is labeled as a timetable, live data, a past observation, a model estimate, or an assumption. When data is missing, the app says so and does not guess.
- Metro and bus searches are tested against separate, independent implementations.
- Assumptions for unopened lines are adjusted using a review of six lines that have already opened.

`Python` `FastAPI` `JavaScript` `OSRM` `OpenStreetMap` `Supabase`

**Status:** Active development. Before and after times are what-if estimates, not official forecasts.

### ⭐ [Review Trust Analyzer](https://github.com/WaddleStudio/review-trust-analyzer)

Scores the credibility of Google Maps reviews. Rules and multilingual text embeddings score each review, and a local LLM judges the borderline cases. Those cases go to a human labeling queue, which feeds a training pipeline for a machine learning scorer.

`Python` `FastAPI` `scikit-learn` `Sentence-Transformers` `Qwen3 via Ollama`

**Status:** Working prototype. The repo does not include the trained model the app loads, so a fresh setup scores without it. The published evaluation uses synthetic data.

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

Specs come before code. [fleet-command](https://github.com/WaddleStudio/fleet-command) holds many of them, along with architecture notes and ideas that have not been built yet.
