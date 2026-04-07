# Hybrid search, evidence packs, and ranking

Below is a **top‑down retrieval design** in one Markdown block, ready to paste into your doc (as the “Retrieval Pipeline” detailed section after Ingestion and before API).

---

# From query to evidence pack

```mermaid
flowchart LR
    User[User Query] --> MCP[MCP Layer]

    MCP -->|KB RAG Tool| RAG[KB RAG Service]
    MCP -->|Code Access Tool| CODE[Code Access via MCP]

    RAG -->|Metadata, Summaries, Flows| MCP
    CODE -->|Function Body, File Content, AST| MCP

    MCP --> User
```

The retrieval pipeline turns a user query (from MCP, Hermes, or a UI) into a **ranked evidence pack** of relevant chunks with rich metadata. It uses hybrid search (keyword + semantic), metadata filtering, reranking, and aggregation.

This document describes only the Retrieval and Augmentation (RA) portion of KB RAG. Generation (G) is intentionally delegated to consuming systems such as Hermes, MCP, or UI layers, ensuring that KB RAG remains deterministic, explainable, and model‑agnostic.

---

# 1. End‑to‑end retrieval overview

The retrieval pipeline transforms a user query (from MCP, Hermes, or a UI) into a ranked evidence pack using hybrid search across semantic vectors, keyword indexes, and metadata filters.

KB RAG currently uses SQL Server 2022 as the storage engine for both the vector index and keyword index. Because SQL Server 2022 does not include native VECTOR support, embeddings are stored using:

- custom vector tables (e.g., VARBINARY(MAX))
- cosine similarity implemented via external libraries or SQL CLR
- SQL Server full‑text indexing for keyword/BM25‑style search

The retrieval design is fully forward‑compatible with SQL Server 2025+, which will introduce:

- native VECTOR data type
- built‑in vector indexes
- optimized similarity search

No retrieval logic will need to change when upgrading, only the underlying storage implementation.

## 1.1 Retrieval activity diagram

```mermaid
flowchart TD
    A[Start Query] --> B[Receive /query Request]
    B --> C[Parse Query & Filters]
    C --> D[Keyword Retrieval]
    C --> E[Semantic Retrieval]
    D --> F[Keyword Candidates]
    E --> G[Semantic Candidates]
    F --> H[Merge Candidates]
    G --> H
    H --> I[Apply Metadata Filters]
    I --> J[Rerank - Hybrid Scoring]
    J --> K[Aggregate & Deduplicate]
    K --> L[Build Evidence Pack]
    L --> M[Return Response]
```

MCP appears in the retrieval flow because it acts as a client of KB RAG for developer queries, but it does not perform any retrieval logic itself; all hybrid search and ranking occur inside KB RAG.

## 1.2 Retrieval sequence diagram

```mermaid
sequenceDiagram
    participant Client as Client (MCP/Hermes/UI)
    participant KBRAG as KB RAG Service
    participant KWIdx as Keyword Index
    participant VecIdx as Vector Index

    Client->>KBRAG: POST /query {query, filters, top_k}
    KBRAG->>KBRAG: Parse query & filters
    KBRAG->>KWIdx: keywordSearch(query, filters)
    KWIdx-->>KBRAG: keywordResults[]
    KBRAG->>KBRAG: embed(query)
    KBRAG->>VecIdx: vectorSearch(embedding, filters)
    VecIdx-->>KBRAG: semanticResults[]
    KBRAG->>KBRAG: merge & rerank candidates
    KBRAG->>KBRAG: aggregate chunks into evidence pack
    KBRAG-->>Client: evidencePack
```

---

# 2. Query parsing & normalization

The retrieval pipeline starts by normalizing the incoming request.

## 2.1 Inputs

- `query: string`  
- `filters: object (optional)`  
- `top_k: number (optional)`  
- `include_raw: boolean (optional)`  

## 2.2 Activity diagram

```mermaid
flowchart TD
    A[Receive /query Request] --> B[Validate Payload]
    B --> C[Normalize Query Text]
    C --> D[Normalize Filters]
    D --> E[Set Default top_k if Missing]
    E --> F[Build RetrievalContext]
    F --> G[Proceed to Keyword & Semantic Retrieval]
```

## 2.3 Retrieval context structure

```json
{
  "query": "Explain the onboarding flow.",
  "filters": {
    "service": "onboarding-service",
    "domain": "onboarding"
  },
  "top_k": 20,
  "include_raw": true
}
```

---

# 3. Keyword retrieval

Keyword retrieval is optimized for:

- exact matches  
- identifiers (service names, flow names, function names)  
- acronyms  
- domain‑specific terms  

## 3.1 Keyword retrieval activity diagram

```mermaid
flowchart TD
    A[Start Keyword Retrieval] --> B[Tokenize Query]
    B --> C[Build Keyword Search Request]
    C --> D[Call Keyword Index]
    D --> E[Receive Keyword Results]
    E --> F[Attach Keyword Scores]
    F --> G[Return Keyword Candidates]
```

## 3.2 Keyword retrieval sequence diagram

```mermaid
sequenceDiagram
    participant KBRAG as KB RAG Service
    participant KWIdx as Keyword Index

    KBRAG->>KWIdx: keywordSearch(query, filters, limit)
    KWIdx-->>KBRAG: keywordResults[]
```

## 3.3 Keyword result structure

```json
{
  "chunk_id": "chunk-123",
  "score": 0.78,
  "metadata": {
    "service": "onboarding-service",
    "domain": "onboarding",
    "flow": "customer_onboarding_v1"
  }
}
```

---

# 4. Semantic retrieval

Semantic retrieval finds conceptually related chunks using embeddings.

## 4.1 Semantic retrieval activity diagram

```mermaid
flowchart TD
    A[Start Semantic Retrieval] --> B[Embed Query]
    B --> C[Build Vector Search Request]
    C --> D[Call Vector Index]
    D --> E[Receive Semantic Results]
    E --> F[Attach Semantic Scores]
    F --> G[Return Semantic Candidates]
```

## 4.2 Semantic retrieval sequence diagram

```mermaid
sequenceDiagram
    participant KBRAG as KB RAG Service
    participant Embed as Embedding Service
    participant VecIdx as Vector Index

    KBRAG->>Embed: embed(query)
    Embed-->>KBRAG: queryVector
    KBRAG->>VecIdx: vectorSearch(queryVector, filters, limit)
    VecIdx-->>KBRAG: semanticResults[]
```

## 4.3 Semantic result structure

```json
{
  "chunk_id": "chunk-456",
  "score": 0.91,
  "metadata": {
    "service": "onboarding-service",
    "domain": "onboarding",
    "flow": "customer_onboarding_v1"
  }
}
```

---

# 5. Merging, filtering, and reranking

Keyword and semantic candidates are merged into a single ranked list.

## 5.1 Merge & filter activity diagram

```mermaid
flowchart TD
    A[Start Merge] --> B[Combine Keyword & Semantic Results]
    B --> C[Group by chunk_id]
    C --> D[Merge Scores per Chunk]
    D --> E[Apply Metadata Filters]
    E --> F[Compute Combined Score]
    F --> G[Sort by Combined Score]
    G --> H[Trim to top_k]
    H --> I[Return Ranked Candidates]
```

## 5.2 Merge & rerank sequence diagram

```mermaid
sequenceDiagram
    participant KBRAG as KB RAG Service

    KBRAG->>KBRAG: merge(keywordResults, semanticResults)
    KBRAG->>KBRAG: applyFilters(filters)
    KBRAG->>KBRAG: computeCombinedScores()
    KBRAG->>KBRAG: sortAndTrim(top_k)
```

## 5.3 Score merging logic

For each `chunk_id`, we may have:

- a keyword score (or none)  
- a semantic score (or none)  

Example combined score:

```text
combined_score = w_sem * semantic_score
               + w_kw  * keyword_score
               + w_meta * metadata_boost
```

Where:

- `w_sem`, `w_kw`, `w_meta` are tunable weights  
- `metadata_boost` can favor:
  - matching `service`  
  - matching `domain`  
  - matching `flow`  
  - recency (via `version`)

### 5.4 Merged candidate structure

```json
{
  "chunk_id": "chunk-123",
  "scores": {
    "semantic": 0.91,
    "keyword": 0.78,
    "combined": 0.89
  },
  "metadata": {
    "service": "onboarding-service",
    "domain": "onboarding",
    "flow": "customer_onboarding_v1",
    "source": "docs"
  }
}
```

---

# 6. Aggregation & evidence pack construction

The final step is to turn ranked chunks into a coherent **evidence pack**.

## 6.1 Aggregation activity diagram

```mermaid
flowchart TD
    A[Start Aggregation] --> B[Fetch Chunk Content]
    B --> C[Group by Document or Flow]
    C --> D[Deduplicate Overlapping Chunks]
    D --> E[Merge Adjacent Chunks if Needed]
    E --> F[Build Evidence Items]
    F --> G[Assemble Evidence Pack]
    G --> H[Return Response]
```

## 6.2 Aggregation sequence diagram

```mermaid
sequenceDiagram
    participant KBRAG as KB RAG Service
    participant Store as Chunk Store

    KBRAG->>Store: getChunks(chunk_ids)
    Store-->>KBRAG: chunks[]
    KBRAG->>KBRAG: group, deduplicate, merge
    KBRAG-->>Client: evidencePack
```

## 6.3 Chunk retrieval

The KB RAG retrieves:

- `content` (raw text)  
- `metadata`  

from its internal chunk store (often co‑located with the vector index or a separate store).

## 6.4 Evidence pack format

```json
{
  "query": "Explain how the onboarding flow works.",
  "chunks": [
    {
      "id": "chunk-123",
      "content": "The onboarding flow begins when a new customer is created in ABS...",
      "metadata": {
        "service": "onboarding-service",
        "domain": "onboarding",
        "feature": "customer-onboarding",
        "component": "workflow",
        "flow": "customer_onboarding_v1",
        "source": "Confluence",
        "version": "2025-03-20T10:15:00Z",
        "tags": ["onboarding", "workflow", "customer"]
      },
      "score": {
        "semantic": 0.92,
        "keyword": 0.75,
        "combined": 0.89
      }
    }
  ],
  "retrieval_stats": {
    "semantic_hits": 15,
    "keyword_hits": 8,
    "filters_applied": ["domain:onboarding"],
    "latency_ms": 120
  }
}
```
The evidence pack is the final output of the retrieval pipeline; any natural‑language generation or reasoning based on this evidence is performed by the consuming system (e.g., Hermes or UI layers).

## 6.5 Deduplication & merging rules

- **Deduplicate** chunks with identical `content` and `metadata`.  
- **Merge** adjacent chunks from the same document when:
  - they are contiguous in the original document  
  - they belong to the same section or flow  
  - merging improves readability for Hermes or humans  

---

# 7. Error handling & timeouts

## 7.1 Partial failures

If one retrieval path fails:

- Keyword index fails → continue with semantic only  
- Vector index fails → continue with keyword only  

The response includes a `warnings` field:

```json
{
  "warnings": [
    "semantic_search_unavailable"
  ]
}
```

## 7.2 Timeouts

- Each external call (keyword index, vector index, embedding) has a timeout.  
- If a timeout occurs, the system:
  - logs the event  
  - degrades gracefully  
  - returns best‑effort results  

---

# 8. Summary

The retrieval pipeline:

- normalizes the query  
- runs keyword and semantic retrieval in parallel  
- merges and reranks candidates using metadata  
- aggregates chunks into a coherent evidence pack  
- returns a structured response suitable for Hermes, MCP, and UIs  

It is **hybrid, metadata‑aware, and deterministic**, designed to be stable enough for enterprise troubleshooting and future Hermes workflows.
```
---