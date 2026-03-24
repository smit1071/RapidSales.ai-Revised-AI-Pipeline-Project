# Revised AI Pipeline Architecture | RapidSales.ai

To address high operational costs (38% of revenue), high latency (4.2s), and a lack of observability, this project transitions from a "one-model-fits-all" approach to a **tiered, asynchronous architecture**.

## 1. Model Selection & Channel Strategy

| Channel | Current Model | Proposed Model | Justification |
| :--- | :--- | :--- | :--- |
| **Day 1: WhatsApp** | GPT-4o | **GPT-4o-mini** | Personalizing short text doesn't require high reasoning. Mini offers near-parity at a fraction of the cost. |
| **Day 2: Email** | GPT-4o | **GPT-4o-mini / Claude 3 Haiku** | Emails require better structure than texts but fall within "small" model capabilities. |
| **Day 3: AI Voice** | GPT-4o | **GPT-4o (Standard)** | Voice requires the lowest latency and highest coherence. Using Prompt Caching to reduce costs/latency. |

---

## 2. Architectural Decisions

###  Async vs. Sync Processing
* **WhatsApp/Email:** Processed **Asynchronously**. Uses a message broker (Redis/RabbitMQ). Failed generations trigger a retry with exponential backoff.
* **Voice Script:** **Semi-Synchronous**. Scripts are pre-generated the evening of Day 2 (after an email fail) so they are ready for the Day 3 call instantly.

###  Caching Strategy
Implementation of a multi-layer cache to reduce redundant LLM calls:
* **L1 (Exact Match):** Caches identical lead/product combinations.
* **L2 (Semantic/Template):** Caches scripts based on `industry` + `product_category`.

###  Fallback Handling
* If GPT-4o-mini fails, the system falls back to a hardcoded, high-performing template for that specific industry. 
* **Rule:** Never let an LLM failure stop outreach; a generic "good" message is better than no message.

---

## 3. Cost & Latency Estimation
**Estimated Cost Reduction: ~75-85% of total LLM spend.**

* **Volume Optimization:** Moving to GPT-4o-mini represents a **97% cost reduction** per token for 90% of outreach volume.
* **Cache Efficiency:** L2 caching for similar "Industry + Product" combinations reduces unique LLM calls by **40-60%**.

---

## 4. Observability & Health Dashboard
We use **OpenTelemetry** for tracing and **Prometheus/Grafana** for real-time metrics.

### Critical Alert Conditions:
* **Critical:** LLM Error rate > 5% over a 5-minute window.
* **Warning:** Average Voice Script latency > 3 seconds.
* **Warning:** Cache hit rate drops below 20%.

### Key Performance Indicators (KPIs):
1. **Success Rate per Channel:** % messages sent vs. failed.
2. **P95 Latency:** Goal is < 2s for script generation.
3. **Token Burn Rate:** Real-time USD spend vs. daily budget.
4. **Queue Depth:** Number of leads waiting in the async pipeline.