# SatyaLens — Requirements Specification

## 1. Problem Statement

India is ranked #1 globally for misinformation and disinformation risk (World Economic Forum Global Risks Report, 2024 & 2025). With 900M+ internet users across 121 languages and 19,500+ dialects, misinformation in India doesn't just spread — it **mutates across languages**, gaining intensity and distortion at every hop.

**Example of Cross-Lingual Mutation:**

- **English (Twitter):** "Government is considering a digital tax."
- **Hindi (WhatsApp, 3 hours later):** "सरकार डिजिटल टैक्स लागू कर रही है।" → "Government **is implementing** digital tax."
- **Telugu (Facebook, 6 hours later):** "డిజిటల్ పన్ను రేపటి నుంచి అమలు." → "Digital tax **effective from tomorrow.**"

Notice: "considering" → "implementing" → "effective from tomorrow." The factual core is the same, but urgency and certainty escalate through each linguistic mutation.

**Why Existing Solutions Fail:**

- Traditional fact-checkers treat each language version as an **independent claim**, missing the mutation chain entirely.
- Existing tools are **English-first** — a claim debunked in English thrives unchallenged in Hindi, Tamil, or Telugu.
- Classification-based approaches output "True/False" per claim. They cannot model **how** misinformation evolves, **where** it originated, or **which** linguistic mutation is the most dangerous.
- Manual fact-checking cannot scale to 121 languages. India's IFCN-certified fact-checkers cover fewer than 10 languages combined.

**What SatyaLens Does Differently:**

SatyaLens is a **cross-lingual narrative mutation intelligence engine**. Instead of classifying individual claims, it mathematically infers narrative evolution by combining multilingual semantic embeddings, entity anchor persistence, and temporal directionality — building a directed mutation graph that models how misinformation spreads and morphs across India's languages in real time.

When a claim in Tamil matches a mutation chain that traces back to a debunked English claim, SatyaLens inherits the verdict through the graph and alerts the user — without requiring a separate fact-check in Tamil.

---

## 2. User Stories

### 2.1 Consumer User (Telegram Bot)

| ID | User Story | Priority |
|----|-----------|----------|
| US-01 | As a WhatsApp/Telegram user, I want to forward a suspicious message to a bot so that I can check if it's misinformation. | P0 (Must Have) |
| US-02 | As a user, I want to receive a response in my own language (Hindi, English, or Tamil) so that I can understand the verdict without translation. | P0 (Must Have) |
| US-03 | As a user, I want to see a confidence score with the verdict so that I understand how certain the system is. | P0 (Must Have) |
| US-04 | As a user, I want to know if my claim is a mutated version of a known debunked claim so that I understand the origin of the misinformation. | P1 (Should Have) |
| US-05 | As a user, I want the verdict delivered within 15 seconds so that I can verify content before sharing it further. | P1 (Should Have) |

### 2.2 Analyst / Journalist (Web Dashboard)

| ID | User Story | Priority |
|----|-----------|----------|
| US-06 | As a journalist, I want to view a mutation graph showing how a claim evolved across languages so that I can trace misinformation origins for my reporting. | P0 (Must Have) |
| US-07 | As an analyst, I want to see trending misinformation claims ranked by mutation velocity so that I can prioritize which narratives to investigate. | P0 (Must Have) |
| US-08 | As a researcher, I want to search for a claim in any supported language and see all its cross-lingual mutations so that I can understand the full narrative spread. | P1 (Should Have) |
| US-09 | As an analyst, I want to see metadata for each claim node (language, timestamp, region, platform, confidence) so that I can analyze spread patterns. | P1 (Should Have) |

### 2.3 System / Admin

| ID | User Story | Priority |
|----|-----------|----------|
| US-10 | As a system admin, I want to pre-seed the database with known debunked claims from verified fact-checkers (Alt News, Boom Live, Vishvas News) so that the verdict inheritance system has a foundation to match against. | P0 (Must Have) |
| US-11 | As a system admin, I want to monitor pipeline latency and error rates so that I can ensure the system meets performance targets. | P2 (Nice to Have) |

---

## 3. Functional Requirements

### 3.1 Claim Ingestion

| ID | Requirement | Details |
|----|------------|---------|
| FR-01 | The system shall accept text claims via Telegram Bot webhook. | Telegram Bot API → API Gateway → Lambda |
| FR-02 | The system shall accept text claims via the web dashboard search interface. | React frontend → API Gateway → Lambda |
| FR-03 | The system shall support claims in English, Hindi, and Tamil. | Three scripts: Latin, Devanagari, Tamil |
| FR-04 | The system shall handle code-mixed text inputs (e.g., Hinglish). | Comprehend language detection + fallback to Bedrock for extraction |

### 3.2 AI Processing Pipeline

| ID | Requirement | Details |
|----|------------|---------|
| FR-05 | The system shall detect the language of each input claim. | Amazon Comprehend language detection |
| FR-06 | The system shall extract the core factual assertion from raw text using an LLM. | Amazon Bedrock (Claude) prompt-based extraction |
| FR-07 | The system shall extract named entities (People, Locations, Organizations, Currency, Government Schemes) from each claim. | Amazon Comprehend NER + Bedrock fallback for Hindi/Tamil |
| FR-08 | The system shall generate a language-agnostic semantic embedding (vector) for each extracted claim. | Amazon Bedrock Titan Multilingual Embeddings |
| FR-09 | The system shall perform vector similarity search against all previously stored claim embeddings. | Amazon OpenSearch Serverless (k-NN search) |
| FR-10 | The system shall classify similarity results into three categories: Duplicate (≥ 0.90), Mutation Candidate (0.80–0.90), or Novel Claim (< 0.80). | Lambda business logic |
| FR-11 | For mutation candidates, the system shall compute entity overlap percentage between the new claim and matched claims. | Lambda: Jaccard similarity of entity sets |
| FR-12 | For mutation candidates passing entity overlap (≥ 50%), the system shall verify temporal ordering (source claim timestamp < new claim timestamp). | Lambda: timestamp comparison |
| FR-13 | When all three conditions are met (similarity ≥ 0.80 AND entity overlap ≥ 50% AND valid temporal order), the system shall create a directed mutation edge in the graph database. | Amazon Neptune: CREATE edge via Gremlin |
| FR-14 | Every processed claim shall be stored as a node in the graph database with full metadata. | Neptune node with: claim_id, text, language, entities, timestamp, verdict, confidence |

### 3.3 Verdict Inheritance

| ID | Requirement | Details |
|----|------------|---------|
| FR-15 | The system shall maintain a pre-seeded database of 25–30 known debunked claims sourced from IFCN-certified Indian fact-checkers. | Manual curation from Alt News, Boom Live, Vishvas News, Factly |
| FR-16 | When a new claim is identified as a mutation of a previously debunked claim (via graph traversal), the system shall inherit the verdict from the original debunked claim. | Graph traversal: follow mutation edges back to root node, inherit verdict + source |
| FR-17 | The inherited verdict shall include: verdict label (True/False/Misleading/Unverified), confidence score, original source reference, and mutation chain summary. | Composite response object |
| FR-18 | For novel claims with no graph match, the system shall return "Unverified — No matching claims found in database" with a confidence score of 0. | Default fallback response |

### 3.4 Telegram Bot Interface

| ID | Requirement | Details |
|----|------------|---------|
| FR-19 | The bot shall accept plain text messages from users. | Telegram Bot API webhook |
| FR-20 | The bot shall respond with: verdict label, confidence percentage, original debunked claim (if mutation detected), fact-checker source, and mutation context. | Formatted Telegram message |
| FR-21 | The bot shall respond in the same language as the input claim. | Language detection from FR-05 drives response language |
| FR-22 | The bot shall provide a fallback message for unsupported languages. | "Currently supported: English, Hindi, Tamil. More languages coming soon." |

### 3.5 Web Dashboard

| ID | Requirement | Details |
|----|------------|---------|
| FR-23 | The dashboard shall display a directed mutation graph visualization for any selected claim. | React + D3.js force-directed graph, data from Neptune |
| FR-24 | Graph nodes shall display: claim snippet, language (color-coded), timestamp, and verdict status. | Visual encoding: color = language, size = virality |
| FR-25 | Graph edges shall display: similarity score and time delta. | Edge labels on hover |
| FR-26 | The dashboard shall display a feed of recently processed claims sorted by timestamp. | DynamoDB query, paginated |
| FR-27 | The dashboard shall allow searching for claims by keyword or by pasting a claim in any supported language. | OpenSearch text search + embedding-based semantic search |

---

## 4. Non-Functional Requirements

### 4.1 Performance

| ID | Requirement | Target |
|----|------------|--------|
| NFR-01 | Telegram bot end-to-end response time (text input to verdict) | ≤ 15 seconds (P95) |
| NFR-02 | Dashboard page load time | ≤ 3 seconds |
| NFR-03 | Vector similarity search latency (OpenSearch k-NN) | ≤ 2 seconds |
| NFR-04 | Graph query response (Neptune, 3-hop traversal) | ≤ 2 seconds |
| NFR-05 | Concurrent Telegram bot users supported | 50+ simultaneous |

### 4.2 Scalability

| ID | Requirement | Target |
|----|------------|--------|
| NFR-06 | Claim database capacity | 10,000+ claims (prototype); 10M+ (production) |
| NFR-07 | Serverless auto-scaling for traffic spikes | Lambda concurrency: 100+ |
| NFR-08 | Embedding index scalability | OpenSearch Serverless auto-scales with data volume |

### 4.3 Reliability

| ID | Requirement | Target |
|----|------------|--------|
| NFR-09 | System availability | 99% uptime during demo period |
| NFR-10 | Graceful degradation | If Neptune is unavailable, claims are stored in DynamoDB with graph processing deferred |
| NFR-11 | Error handling | All Lambda functions catch and log errors; bot returns user-friendly error messages |

### 4.4 Security & Privacy

| ID | Requirement | Target |
|----|------------|--------|
| NFR-12 | Data encryption at rest | S3 SSE-S3, DynamoDB default encryption, Neptune encryption enabled |
| NFR-13 | Data encryption in transit | TLS 1.2+ on all endpoints |
| NFR-14 | No PII storage | System stores claims and metadata only; no user identity, phone numbers, or Telegram user IDs are persisted |
| NFR-15 | API authentication | API Gateway API keys for external access; Cognito JWT for dashboard (stretch goal) |

### 4.5 Observability

| ID | Requirement | Target |
|----|------------|--------|
| NFR-16 | Logging | All Lambda functions log to CloudWatch with structured JSON |
| NFR-17 | Metrics | Track: claims processed/hour, average latency per pipeline stage, mutation detection rate |

---

## 5. AI-Specific Requirements

These requirements ensure the AI components are used **meaningfully** — not as wrappers — and that their behavior is transparent and controllable.

### 5.1 Claim Extraction (Amazon Bedrock — Claude)

| ID | Requirement | Details |
|----|------------|---------|
| AI-01 | The LLM shall extract the **core factual assertion** from raw text, stripping opinions, greetings, and forwarding artifacts (e.g., "Forwarded many times"). | Prompt engineering with few-shot examples per language |
| AI-02 | The extraction prompt shall be language-aware and produce consistent output format regardless of input language. | Output format: `{ "claim": "...", "language": "hi", "entities": [...] }` |
| AI-03 | If the input contains no verifiable factual claim (e.g., opinions, jokes, questions), the LLM shall return `"claim": null` and the pipeline shall terminate gracefully. | Prevents junk data from entering the graph |

### 5.2 Multilingual Embeddings (Amazon Bedrock — Titan Multilingual)

| ID | Requirement | Details |
|----|------------|---------|
| AI-04 | Embeddings must produce **high cosine similarity (≥ 0.80)** for semantically equivalent claims across English, Hindi, and Tamil. | Validated with test set of 20+ cross-lingual claim pairs |
| AI-05 | Embeddings must produce **low cosine similarity (< 0.60)** for claims about different topics in the same language. | Validated with negative test set to confirm discriminative power |
| AI-06 | The embedding model must handle code-mixed text (Hinglish, Tanglish) without preprocessing. | Test with real-world WhatsApp forward samples |

### 5.3 Entity Extraction (Amazon Comprehend + Bedrock Fallback)

| ID | Requirement | Details |
|----|------------|---------|
| AI-07 | Entity extraction shall achieve ≥ 70% recall for People, Locations, and Organizations in English. | Amazon Comprehend primary |
| AI-08 | For Hindi and Tamil, where Comprehend NER may underperform, the system shall use Amazon Bedrock (Claude) as a **fallback entity extractor** with a structured prompt. | Bedrock prompt: "Extract all named entities from this text. Return JSON with categories: PERSON, LOCATION, ORGANIZATION, CURRENCY, SCHEME." |
| AI-09 | Entity matching across languages shall be case-insensitive and handle transliteration variants (e.g., "Modi" = "मोदी" = "மோடி"). | Bedrock-based transliteration normalization: prompt the LLM to produce a canonical English form for each entity |

### 5.4 Confidence Scoring

| ID | Requirement | Details |
|----|------------|---------|
| AI-10 | The confidence score for a verdict shall be computed as a weighted formula combining three signals. | `confidence = (0.40 × semantic_similarity) + (0.35 × entity_overlap) + (0.25 × source_credibility)` |
| AI-11 | `semantic_similarity` = cosine similarity between the new claim and the matched claim (range: 0.0–1.0). | From OpenSearch k-NN result |
| AI-12 | `entity_overlap` = Jaccard similarity of entity sets between new claim and matched claim (range: 0.0–1.0). | `\|A ∩ B\| / \|A ∪ B\|` |
| AI-13 | `source_credibility` = credibility rating of the original fact-checker source that debunked the root claim. | IFCN-certified: 1.0, Government (PIB): 0.9, Mainstream media: 0.8 |
| AI-14 | Verdicts with confidence < 0.50 shall be labeled "Low Confidence" in the bot response to maintain user trust. | Transparency requirement |

### 5.5 Mutation Detection Thresholds

| ID | Requirement | Details |
|----|------------|---------|
| AI-15 | Duplicate threshold: cosine similarity ≥ 0.90. | Returns existing verdict directly; no new graph node created |
| AI-16 | Mutation threshold: cosine similarity 0.80–0.90 AND entity overlap ≥ 0.50 AND valid temporal ordering. | Creates directed mutation edge; inherits verdict from source |
| AI-17 | Novel claim threshold: cosine similarity < 0.80. | Returns "Unverified"; stored as isolated graph node for future matching |
| AI-18 | All thresholds shall be configurable via Lambda environment variables to allow tuning without redeployment. | `DUPLICATE_THRESHOLD`, `MUTATION_THRESHOLD`, `ENTITY_OVERLAP_THRESHOLD` |