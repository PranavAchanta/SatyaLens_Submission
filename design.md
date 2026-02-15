# SatyaLens — Design Specification

## 1. High-Level Architecture

SatyaLens is a serverless, event-driven system deployed entirely on AWS. It consists of three layers: an **Ingestion Layer** (Telegram bot + web dashboard), a **Processing Layer** (7-stage AI pipeline orchestrated by Lambda), and a **Storage & Intelligence Layer** (Neptune graph, OpenSearch vectors, DynamoDB metadata).

```
┌──────────────────────────────────────────────────────────────────────┐
│                        INGESTION LAYER                               │
│                                                                      │
│   ┌─────────────┐         ┌──────────────────────┐                   │
│   │ Telegram Bot │         │  React Dashboard     │                   │
│   │ (User sends  │         │  (Analyst searches   │                   │
│   │  claim text) │         │   or browses claims) │                   │
│   └──────┬──────┘         └──────────┬───────────┘                   │
│          │                           │                               │
│          ▼                           ▼                               │
│   ┌─────────────────────────────────────────┐                        │
│   │         Amazon API Gateway              │                        │
│   │    (REST API — routes to Lambda)        │                        │
│   └──────────────────┬──────────────────────┘                        │
└──────────────────────┼───────────────────────────────────────────────┘
                       │
                       ▼
┌──────────────────────────────────────────────────────────────────────┐
│                      PROCESSING LAYER                                │
│                                                                      │
│   ┌──────────────────────────────────────────────────────────┐       │
│   │              AWS Lambda — Pipeline Orchestrator           │       │
│   │                                                          │       │
│   │  Stage 1: Language Detection (Amazon Comprehend)         │       │
│   │      │                                                   │       │
│   │  Stage 2: Claim Extraction (Amazon Bedrock — Claude)     │       │
│   │      │                                                   │       │
│   │  Stage 3: Entity Extraction (Comprehend + Bedrock)       │       │
│   │      │                                                   │       │
│   │  Stage 4: Embedding Generation (Bedrock Titan)           │       │
│   │      │                                                   │       │
│   │  Stage 5: Vector Similarity Search (OpenSearch k-NN)     │       │
│   │      │                                                   │       │
│   │  Stage 6: Mutation Logic (Entity + Temporal Checks)      │       │
│   │      │                                                   │       │
│   │  Stage 7: Verdict Inheritance + Graph Update             │       │
│   │                                                          │       │
│   └──────────────────────────────────────────────────────────┘       │
└──────────────────────────────────────────────────────────────────────┘
                       │
                       ▼
┌──────────────────────────────────────────────────────────────────────┐
│                 STORAGE & INTELLIGENCE LAYER                         │
│                                                                      │
│   ┌──────────────┐  ┌────────────────────┐  ┌───────────────────┐   │
│   │ Amazon        │  │ Amazon OpenSearch   │  │ Amazon DynamoDB   │   │
│   │ Neptune       │  │ Serverless         │  │                   │   │
│   │ (Graph DB)    │  │ (Vector Index)     │  │ (Claim Metadata   │   │
│   │               │  │                    │  │  + Seed Data)     │   │
│   │ Nodes: Claims │  │ k-NN index of      │  │                   │   │
│   │ Edges: Muts.  │  │ claim embeddings   │  │ Fast lookups,     │   │
│   │               │  │                    │  │ dashboard feeds   │   │
│   └──────────────┘  └────────────────────┘  └───────────────────┘   │
│                                                                      │
│   ┌──────────────────────┐                                           │
│   │ AWS Amplify           │                                           │
│   │ (Hosts React          │                                           │
│   │  Dashboard Frontend)  │                                           │
│   └──────────────────────┘                                           │
└──────────────────────────────────────────────────────────────────────┘
```

---

## 2. Data Flow Diagrams

### 2.1 Primary Flow: Claim Verification (Telegram Bot)

```
User sends text message to Telegram bot
    │
    ▼
Telegram Bot API sends webhook POST to API Gateway
    │
    ▼
API Gateway routes to Lambda Orchestrator
    │
    ├──► Stage 1: Amazon Comprehend — detect language
    │    Output: { language: "hi", confidence: 0.97 }
    │
    ├──► Stage 2: Amazon Bedrock (Claude) — extract claim
    │    Input: raw text + detected language
    │    Output: { claim: "डिजिटल टैक्स लागू हो रहा है", entities: ["डिजिटल टैक्स", "सरकार"], language: "hi" }
    │    If claim is null → return "No verifiable claim found" to user → END
    │
    ├──► Stage 3: Entity Extraction
    │    Primary: Amazon Comprehend NER (English)
    │    Fallback: Amazon Bedrock structured prompt (Hindi, Tamil)
    │    Output: { people: [], locations: [], organizations: ["सरकार"], schemes: ["डिजिटल टैक्स"] }
    │    Additionally: Bedrock normalizes entities to canonical English form
    │    e.g., "सरकार" → "Government", "டிஜிட்டல் வரி" → "Digital Tax"
    │
    ├──► Stage 4: Amazon Bedrock Titan Multilingual Embeddings
    │    Input: extracted claim text
    │    Output: 1024-dimensional float vector
    │
    ├──► Stage 5: Amazon OpenSearch Serverless — k-NN vector search
    │    Input: claim embedding vector, k=5
    │    Output: top-5 nearest neighbors with cosine similarity scores
    │    │
    │    ├── IF max similarity ≥ 0.90 → DUPLICATE
    │    │   Return existing verdict from DynamoDB → respond to user → END
    │    │
    │    ├── IF max similarity 0.80–0.90 → MUTATION CANDIDATE
    │    │   Continue to Stage 6
    │    │
    │    └── IF max similarity < 0.80 → NOVEL CLAIM
    │        Store as isolated node → return "Unverified" → END
    │
    ├──► Stage 6: Mutation Validation (Lambda business logic)
    │    Input: new claim entities + matched claim entities + timestamps
    │    │
    │    ├── Compute entity overlap: Jaccard(entities_new, entities_matched)
    │    │   IF overlap < 0.50 → reject as mutation → treat as novel → END
    │    │
    │    └── Verify temporal ordering: matched_claim.timestamp < new_claim.timestamp
    │        IF false → reject as mutation → treat as novel → END
    │
    ├──► Stage 7: Graph Update + Verdict Inheritance
    │    │
    │    ├── Create new node in Neptune for this claim
    │    ├── Create directed edge: matched_claim → new_claim
    │    │   Edge metadata: { similarity: 0.86, entity_overlap: 0.67, time_delta_hours: 4.2 }
    │    │
    │    ├── Graph traversal: follow edges backward to find root claim
    │    │   IF root claim has verdict (from seed database) → inherit verdict
    │    │   Compute confidence score:
    │    │   confidence = (0.40 × similarity) + (0.35 × entity_overlap) + (0.25 × source_credibility)
    │    │
    │    └── Store full claim metadata in DynamoDB
    │
    ▼
Lambda returns response to API Gateway
    │
    ▼
API Gateway sends response via Telegram Bot API to user
    │
    ▼
User receives:
    ┌─────────────────────────────────────────────────┐
    │ 🔍 SatyaLens Verification Result                │
    │                                                 │
    │ Verdict: ❌ FALSE                                │
    │ Confidence: 84%                                 │
    │                                                 │
    │ This claim appears to be a Hindi mutation of    │
    │ an English claim debunked by Alt News on        │
    │ 2026-01-15.                                     │
    │                                                 │
    │ Original claim: "Government is implementing     │
    │ a digital tax" — rated FALSE.                   │
    │                                                 │
    │ Source: altnews.in/digital-tax-debunk            │
    │ Mutation chain: English → Hindi (your message)  │
    └─────────────────────────────────────────────────┘
```

### 2.2 Secondary Flow: Dashboard Mutation Graph View

```
Analyst opens web dashboard (React on Amplify)
    │
    ▼
Dashboard loads trending claims feed
    │
    ├── API Gateway → Lambda → DynamoDB query
    │   (sorted by timestamp DESC, paginated)
    │
    ▼
Analyst clicks on a claim to view Mutation Map
    │
    ├── API Gateway → Lambda → Neptune Gremlin query
    │   Query: g.V(claim_id).repeat(both('MUTATED_TO')).until(loops().is(3)).path()
    │   Returns: all nodes and edges within 3 hops
    │
    ▼
Frontend renders D3.js force-directed graph
    │
    ├── Nodes: colored by language (English=blue, Hindi=orange, Tamil=green)
    ├── Node labels: claim snippet + timestamp
    ├── Edges: directed arrows showing mutation direction
    ├── Edge labels (on hover): similarity score, time delta
    └── Root node (original debunked claim) highlighted with verdict badge
```

### 2.3 Data Seeding Flow (Admin — One-Time Setup)

```
Admin runs seed script (Python CLI or Lambda)
    │
    ├── Reads curated JSON file of 25–30 debunked claims
    │   Each entry: { claim_text, language, entities, verdict, source_url, source_name, debunk_date }
    │
    ├── For each claim:
    │   ├── Generate embedding via Bedrock Titan
    │   ├── Index embedding in OpenSearch
    │   ├── Create node in Neptune (with verdict pre-populated)
    │   └── Store metadata in DynamoDB
    │
    └── Seed data covers common misinformation categories:
        - Health (miracle cures, vaccine myths)
        - Government schemes (false eligibility, fake deadlines)
        - Financial (fake RBI circulars, digital tax rumors)
        - Political (fabricated quotes, deepfake claims)
        - Disaster/crisis (fake casualty numbers, false alerts)
```

---

## 3. Component Details

### 3.1 Telegram Bot Service

**Technology:** Python (python-telegram-bot library) running as Lambda function behind API Gateway webhook.

**Responsibilities:**
- Receive incoming messages via Telegram webhook
- Forward claim text to the pipeline orchestrator Lambda
- Format and return verdict response to user in their detected language
- Handle error states gracefully (timeout, unsupported language, no claim detected)

**Message Format (Response to User):**

For mutation match with inherited verdict:
```
🔍 SatyaLens Verification Result

Verdict: ❌ FALSE
Confidence: 84%

This claim appears to be a [language] mutation of a claim debunked by [source_name] on [date].

Original: "[original_claim_text]"
Source: [source_url]
Mutation chain: [language_A] → [language_B] → [language_C (yours)]
```

For novel claim (no match):
```
🔍 SatyaLens Verification Result

Status: ⚠️ UNVERIFIED
No matching claims found in our database.

This claim has been logged and will be monitored for future mutations.
```

### 3.2 Pipeline Orchestrator (Lambda)

**Technology:** Python 3.12, AWS Lambda (up to 512MB RAM, 60s timeout)

**Responsibilities:**
- Receive claim text + source metadata from API Gateway
- Execute the 7-stage pipeline sequentially
- Handle conditional branching (duplicate → shortcut, novel → early exit)
- Return structured result to caller (bot or dashboard)

**Execution Logic (Pseudocode):**
```python
def handler(event, context):
    raw_text = event['body']['text']
    source = event['body']['source']  # "telegram" or "dashboard"
    
    # Stage 1: Language Detection
    language = comprehend.detect_language(raw_text)
    
    # Stage 2: Claim Extraction
    extraction = bedrock.invoke_claude(
        prompt=CLAIM_EXTRACTION_PROMPT.format(text=raw_text, lang=language)
    )
    if extraction.claim is None:
        return { "verdict": "NO_CLAIM", "message": "No verifiable claim found." }
    
    # Stage 3: Entity Extraction
    if language == "en":
        entities = comprehend.detect_entities(extraction.claim)
    else:
        entities = bedrock.invoke_claude(
            prompt=ENTITY_EXTRACTION_PROMPT.format(text=extraction.claim, lang=language)
        )
    canonical_entities = bedrock.invoke_claude(
        prompt=TRANSLITERATION_PROMPT.format(entities=entities)
    )
    
    # Stage 4: Embedding Generation
    embedding = bedrock.invoke_titan_embedding(extraction.claim)
    
    # Stage 5: Vector Similarity Search
    matches = opensearch.knn_search(vector=embedding, k=5)
    best_match = matches[0] if matches else None
    
    # Stage 6: Classification + Mutation Logic
    if best_match and best_match.similarity >= DUPLICATE_THRESHOLD:
        # Duplicate — return existing verdict
        existing = dynamodb.get_claim(best_match.claim_id)
        return format_verdict(existing, match_type="duplicate")
    
    elif best_match and best_match.similarity >= MUTATION_THRESHOLD:
        # Mutation candidate — validate
        entity_overlap = jaccard(canonical_entities, best_match.canonical_entities)
        temporal_valid = best_match.timestamp < datetime.utcnow()
        
        if entity_overlap >= ENTITY_OVERLAP_THRESHOLD and temporal_valid:
            # Confirmed mutation
            # Stage 7: Graph Update + Verdict Inheritance
            new_node = neptune.create_node(claim_data)
            neptune.create_edge(
                from_id=best_match.claim_id,
                to_id=new_node.claim_id,
                similarity=best_match.similarity,
                entity_overlap=entity_overlap
            )
            root_claim = neptune.traverse_to_root(best_match.claim_id)
            
            if root_claim.verdict:
                confidence = compute_confidence(
                    similarity=best_match.similarity,
                    entity_overlap=entity_overlap,
                    source_credibility=root_claim.source_credibility
                )
                inherited_verdict = {
                    "verdict": root_claim.verdict,
                    "confidence": confidence,
                    "original_claim": root_claim.claim_text,
                    "source": root_claim.source_url,
                    "mutation_chain": build_chain(new_node.claim_id)
                }
                dynamodb.store_claim(new_node, verdict=inherited_verdict)
                return format_verdict(inherited_verdict, match_type="mutation")
    
    # Novel claim — no match
    new_node = neptune.create_node(claim_data)
    opensearch.index_embedding(new_node.claim_id, embedding)
    dynamodb.store_claim(new_node, verdict=None)
    return { "verdict": "UNVERIFIED", "confidence": 0, "message": "No matching claims found." }
```

### 3.3 React Web Dashboard

**Technology:** React 18, TypeScript, Tailwind CSS, D3.js (graph visualization), Recharts (analytics charts). Hosted on AWS Amplify.

**Pages:**

**Page 1 — Claim Feed (Home)**
- Paginated list of recently processed claims
- Each card shows: claim snippet, language badge, verdict badge, confidence score, timestamp
- Click a card to navigate to the mutation graph view
- Search bar: paste a claim in any language to run it through the pipeline

**Page 2 — Mutation Graph Viewer**
- Full-screen D3.js force-directed graph
- Nodes represent individual claims, colored by language:
  - English: Blue (#3B82F6)
  - Hindi: Orange (#F59E0B)
  - Tamil: Green (#10B981)
- Node size proportional to number of outgoing mutation edges
- Directed edges (arrows) show mutation direction
- Root node (original debunked claim) has a highlighted border and verdict badge
- Hover on node: full claim text, timestamp, language, confidence
- Hover on edge: similarity score, entity overlap percentage, time delta
- Sidebar: mutation chain summary in text form (language path, time elapsed)

**Page 3 — Analytics Overview (Stretch Goal)**
- Total claims processed (counter)
- Claims by language (pie chart)
- Mutations detected over time (line chart)
- Average confidence score distribution (histogram)

### 3.4 Generative AI Pipeline — Detailed Specification

This section explicitly details how generative AI is used **meaningfully** at each stage, satisfying the hackathon's "meaningful use of AI" criterion.

**Stage 2 — Claim Extraction (Amazon Bedrock, Claude Sonnet 4.5):**

This is not keyword extraction. The LLM performs **semantic understanding** to identify the core factual assertion buried inside noisy, informal text. Real WhatsApp forwards contain greetings, opinions, forwarding chains ("Forwarded many times"), emojis, and mixed-language content. The LLM must parse through this noise and extract a clean, verifiable claim.

Example prompt:
```
You are a claim extraction engine for Indian misinformation detection.

Given the following text message forwarded on WhatsApp, extract the CORE FACTUAL CLAIM being made.
- Strip all opinions, greetings, emojis, and forwarding artifacts.
- If there is no verifiable factual claim (e.g., it's just an opinion or question), return null.
- Return the claim in the ORIGINAL LANGUAGE of the text.

Text: "🚨🚨 URGENT!! My uncle in the government told me that from next month all UPI transactions above ₹500 will be taxed 2%. Please share with everyone!! Forward to all groups 🙏"

Output format (JSON only):
{
  "claim": "UPI transactions above ₹500 will be taxed 2% from next month",
  "language": "en",
  "has_factual_assertion": true
}
```

**Why this is non-trivial AI usage:** The LLM performs pragmatic reasoning — distinguishing "my uncle told me" (attribution, not part of the claim) from "UPI transactions will be taxed" (the actual assertion). It handles hedging ("considering" vs "implementing"), removes social media artifacts, and standardizes the output format across three languages. This is not achievable with regex or keyword extraction.

**Stage 3 — Entity Extraction with Cross-Lingual Normalization (Comprehend + Bedrock):**

For Hindi and Tamil, Amazon Comprehend's NER has lower recall. The system uses a **Bedrock fallback** that is itself a generative AI task — the LLM must understand Hindi/Tamil grammar to identify entities, AND must transliterate them to canonical English forms for cross-lingual matching.

Example prompt (Hindi entity extraction + normalization):
```
Extract all named entities from this Hindi text and normalize each to its canonical English form.

Text: "प्रधानमंत्री मोदी ने हैदराबाद में नई योजना की घोषणा की"

Output (JSON only):
{
  "entities": [
    { "text": "प्रधानमंत्री मोदी", "type": "PERSON", "canonical": "Prime Minister Modi" },
    { "text": "हैदराबाद", "type": "LOCATION", "canonical": "Hyderabad" },
    { "text": "नई योजना", "type": "SCHEME", "canonical": "New Scheme" }
  ]
}
```

**Why this is non-trivial:** Cross-lingual entity normalization is an active research problem. The LLM must understand that "மோடி" (Tamil), "मोदी" (Hindi), and "Modi" (English) are the same entity, and produce a canonical form that enables Jaccard matching across languages. This is critical for the entity overlap signal in mutation detection.

**Stage 4 — Multilingual Embedding (Amazon Bedrock, Titan Multilingual Embeddings v2):**

The embedding model converts claim text into a 1024-dimensional vector in a language-agnostic semantic space. This is the foundation of cross-lingual matching — two claims with the same meaning in different languages should produce vectors with high cosine similarity.

Model: `amazon.titan-embed-text-v2:0`
Input: extracted claim text (any language)
Output: 1024-dimensional float32 vector

**Why this is non-trivial:** The model must map claims across three different scripts (Latin, Devanagari, Tamil) into a shared semantic space. This is not simple translation — it captures meaning, not words. "Government is implementing digital tax" and "सरकार डिजिटल टैक्स लागू कर रही है" must produce nearly identical vectors despite sharing zero vocabulary.

---

## 4. Database Schemas

### 4.1 DynamoDB — Claims Table

**Table Name:** `satyalens-claims`
**Partition Key:** `claim_id` (String, UUID v4)

```json
{
  "claim_id": "550e8400-e29b-41d4-a716-446655440000",
  "raw_text": "Original forwarded message text as received",
  "extracted_claim": "Core factual assertion extracted by LLM",
  "language": "hi",
  "script": "Devanagari",
  "is_code_mixed": false,
  "source": "telegram",
  "entities": {
    "raw": ["सरकार", "डिजिटल टैक्स"],
    "canonical": ["Government", "Digital Tax"]
  },
  "embedding_id": "opensearch-vector-id-reference",
  "verdict": "FALSE",
  "confidence": 0.84,
  "confidence_breakdown": {
    "semantic_similarity": 0.86,
    "entity_overlap": 0.67,
    "source_credibility": 1.0
  },
  "mutation_parent_id": "parent-claim-uuid-or-null",
  "mutation_root_id": "root-debunked-claim-uuid-or-null",
  "root_source": {
    "name": "Alt News",
    "url": "https://altnews.in/digital-tax-debunk",
    "debunk_date": "2026-01-15"
  },
  "is_seed": false,
  "created_at": "2026-02-10T14:30:05Z"
}
```

**Global Secondary Indexes (GSIs):**
- **GSI-1:** `language-timestamp-index` — Partition: `language`, Sort: `created_at` (for language-filtered feeds)
- **GSI-2:** `verdict-timestamp-index` — Partition: `verdict`, Sort: `created_at` (for verdict-filtered queries)

### 4.2 DynamoDB — Seed Claims Table

**Table Name:** `satyalens-seed-claims`
**Partition Key:** `seed_id` (String)

```json
{
  "seed_id": "seed-health-001",
  "claim_text": "Drinking warm lemon water cures diabetes",
  "language": "en",
  "entities": {
    "raw": ["lemon water", "diabetes"],
    "canonical": ["Lemon Water", "Diabetes"]
  },
  "verdict": "FALSE",
  "source_name": "Alt News",
  "source_url": "https://altnews.in/lemon-water-diabetes-debunk",
  "source_credibility": 1.0,
  "debunk_date": "2025-11-20",
  "category": "health",
  "translations": {
    "hi": "गर्म नींबू पानी से मधुमेह ठीक होता है",
    "ta": "எலுமிச்சை தண்ணீர் நீரிழிவை குணப்படுத்தும்"
  }
}
```

### 4.3 Amazon Neptune — Graph Schema (Property Graph via Gremlin)

**Vertex (Claim Node):**
```
label: "Claim"
properties:
  - claim_id: String (matches DynamoDB claim_id)
  - extracted_claim: String
  - language: String ("en", "hi", "ta")
  - canonical_entities: String (JSON array of canonical entity names)
  - timestamp: DateTime
  - verdict: String ("TRUE", "FALSE", "MISLEADING", "UNVERIFIED", null)
  - confidence: Float
  - is_seed: Boolean
  - source_name: String (for seed claims)
```

**Edge (Mutation Relationship):**
```
label: "MUTATED_TO"
direction: source_claim → target_claim (temporal direction)
properties:
  - semantic_similarity: Float (0.80–0.90)
  - entity_overlap: Float (0.50–1.00)
  - time_delta_hours: Float
  - detected_at: DateTime
```

**Key Gremlin Queries:**

Get mutation chain for a claim (up to 3 hops):
```groovy
g.V().has('claim_id', TARGET_ID)
  .repeat(both('MUTATED_TO'))
  .until(loops().is(3))
  .path()
  .by(valueMap())
```

Traverse to root claim (for verdict inheritance):
```groovy
g.V().has('claim_id', TARGET_ID)
  .repeat(in('MUTATED_TO'))
  .until(or(
    has('is_seed', true),
    has('verdict', neq(null)),
    not(inE('MUTATED_TO'))
  ))
  .path()
  .by(valueMap())
```

Get all claims connected to a seed claim (for dashboard visualization):
```groovy
g.V().has('seed_id', SEED_ID)
  .repeat(out('MUTATED_TO'))
  .until(loops().is(5))
  .emit()
  .path()
  .by(valueMap())
```

### 4.4 Amazon OpenSearch Serverless — Vector Index

**Collection Name:** `satyalens-embeddings`
**Index Name:** `claim-vectors`

```json
{
  "settings": {
    "index": {
      "knn": true
    }
  },
  "mappings": {
    "properties": {
      "claim_id": { "type": "keyword" },
      "claim_embedding": {
        "type": "knn_vector",
        "dimension": 1024,
        "method": {
          "name": "hnsw",
          "space_type": "cosinesimil",
          "engine": "nmslib",
          "parameters": {
            "ef_construction": 256,
            "m": 48
          }
        }
      },
      "language": { "type": "keyword" },
      "canonical_entities": { "type": "keyword" },
      "timestamp": { "type": "date" }
    }
  }
}
```

**k-NN Search Query:**
```json
{
  "size": 5,
  "query": {
    "knn": {
      "claim_embedding": {
        "vector": [0.12, -0.34, ...],
        "k": 5
      }
    }
  }
}
```

---

## 5. AWS Service Map (Complete)

| Service | Component | Purpose | Why This Service |
|---------|-----------|---------|------------------|
| **API Gateway** | REST API | Routes bot webhook + dashboard API calls to Lambda | Serverless, scales automatically, native Lambda integration |
| **Lambda** | Pipeline Orchestrator | Executes 7-stage pipeline; handles all business logic | Serverless, pay-per-invocation, 15-min max timeout sufficient |
| **Amazon Comprehend** | Stage 1 + Stage 3 | Language detection + English NER | Native AWS, no model deployment needed, real-time API |
| **Amazon Bedrock (Claude)** | Stage 2 + Stage 3 | Claim extraction + Hindi/Tamil entity extraction + transliteration | Best multilingual reasoning for Indian languages; structured output |
| **Amazon Bedrock (Titan Embeddings)** | Stage 4 | Generate multilingual semantic vectors | AWS-native embedding model with strong multilingual performance |
| **Amazon OpenSearch Serverless** | Stage 5 | k-NN vector similarity search across all stored claim embeddings | Serverless vector search, HNSW algorithm, scales automatically |
| **Amazon Neptune** | Stage 6–7 | Directed mutation graph storage and traversal | Purpose-built graph database; Gremlin queries for path traversal |
| **Amazon DynamoDB** | Metadata Storage | Claim metadata, verdicts, seed data, fast lookups | Single-digit ms latency, serverless, GSIs for flexible queries |
| **Amazon S3** | Seed Data Storage | Stores curated seed claim JSON files for initial database population | Durable storage, Lambda can read directly |
| **AWS Amplify** | Dashboard Hosting | Hosts React frontend with CI/CD from GitHub | Managed hosting with automatic builds from repo |
| **Amazon CloudWatch** | Monitoring | Logs, metrics, and alarms for all Lambda functions | Native AWS observability, zero setup |
| **Amazon Cognito** | Auth (Stretch) | Dashboard user authentication | Managed auth with JWT tokens; free tier sufficient |

---

## 6. API Design

### 6.1 Bot Webhook Endpoint

```
POST /api/v1/webhook/telegram
```

Request: Telegram Update object (forwarded by Telegram Bot API)
Processing: Asynchronous — Lambda processes claim and sends response back via Telegram Bot API `sendMessage`
Response to API Gateway: `200 OK` (immediate acknowledgment)

### 6.2 Dashboard API Endpoints

```
GET /api/v1/claims
```
Query params: `language` (optional), `verdict` (optional), `limit` (default 20), `next_token` (pagination)
Returns: Paginated list of claim summaries

```
GET /api/v1/claims/{claim_id}
```
Returns: Full claim object with verdict, confidence breakdown, and mutation context

```
GET /api/v1/claims/{claim_id}/graph
```
Returns: Neptune subgraph as JSON — nodes array + edges array for D3.js rendering

```
POST /api/v1/claims/verify
```
Body: `{ "text": "claim text in any language" }`
Returns: Full pipeline result (same as bot flow, but returned as JSON instead of Telegram message)

```
GET /api/v1/stats
```
Returns: Aggregated statistics for analytics dashboard (total claims, by language, by verdict, mutations detected)

---

## 7. Deployment & Infrastructure

**Infrastructure as Code:** AWS SAM (Serverless Application Model) template defining all Lambda functions, API Gateway, DynamoDB tables, and IAM roles.

**CI/CD:**
- GitHub repository → AWS Amplify for frontend auto-deploy on push
- SAM CLI (`sam build && sam deploy`) for backend deployment

**Environment Configuration:**
```yaml
# Lambda Environment Variables
DUPLICATE_THRESHOLD: "0.90"
MUTATION_THRESHOLD: "0.80"
ENTITY_OVERLAP_THRESHOLD: "0.50"
NEPTUNE_ENDPOINT: "wss://satyalens-neptune.cluster-xxx.region.neptune.amazonaws.com:8182/gremlin"
OPENSEARCH_ENDPOINT: "https://xxx.region.aoss.amazonaws.com"
DYNAMODB_CLAIMS_TABLE: "satyalens-claims"
DYNAMODB_SEED_TABLE: "satyalens-seed-claims"
BEDROCK_CLAUDE_MODEL: "anthropic.claude-3-5-sonnet-20241022-v2:0"
BEDROCK_TITAN_EMBED_MODEL: "amazon.titan-embed-text-v2:0"
TELEGRAM_BOT_TOKEN: "(from Secrets Manager)"
```

---

## 8. Prototype Scope Boundary

### In Scope (MVP):
- Complete 7-stage pipeline for text claims
- English, Hindi, Tamil language support (3 scripts)
- Telegram bot with verdict response
- Verdict inheritance from pre-seeded debunked claims (25–30 seed claims)
- Web dashboard with claim feed and mutation graph visualization
- Confidence scoring with transparent formula
- Neptune graph with directed mutation edges
- OpenSearch vector similarity search

### Explicitly Out of Scope (Post-Hackathon Roadmap):
- Image analysis / perceptual hashing
- Full RAG pipeline with live evidence retrieval
- WhatsApp Business API integration
- 22-language support
- Alert system for analysts
- Advanced analytics and reporting
- User authentication (Cognito) for dashboard
- API rate limiting and external API product
- Mobile application