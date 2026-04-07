The KB RAG API provides a stable, service‑to‑service interface for hybrid retrieval across semantic vectors, keyword indexes, and metadata filters. It is consumed by MCP, Hermes Agent, and internal services that require structured knowledge retrieval.

The API is designed to be deterministic, low‑latency, and safe for enterprise environments. It exposes a small, stable surface area while allowing future expansion (e.g., rerankers, multi‑vector indexes, domain‑specific embeddings).

---

# 1. Overview

The KB RAG API enables clients to:

- Perform hybrid retrieval (semantic + keyword)
- Apply metadata filters (service, domain, flow, component)
- Retrieve chunk content, metadata, and scores
- Receive a structured evidence pack suitable for LLM reasoning
- Execute batch queries for multi‑hop reasoning (optional)

Consumers include:

- **Hermes Agent** (primary consumer)
- **MCP** (for VS Code integration)
- **Internal services** (future)

The API is **not** exposed externally and requires internal service authentication.

This API design covers only the Retrieval and Augmentation (RA) capabilities of KB RAG. Generation (G) is intentionally delegated to consuming systems such as Hermes, MCP, or UI layers, ensuring that KB RAG remains deterministic, explainable, and model‑agnostic.

---

# 2. API Architecture Diagram

This diagram shows the full request/response flow from client → KB RAG → index → response. KB RAG currently uses SQL Server 2022 as the storage engine for both the semantic vector index and keyword index. Because SQL Server 2022 does not include native VECTOR support, embeddings are stored using custom vector tables (e.g., VARBINARY(MAX)) and cosine similarity is implemented via external libraries or SQL CLR. Keyword search uses SQL Server full‑text indexing.

The API design is fully forward‑compatible with SQL Server 2025+, which will introduce:

- native VECTOR data type
- built‑in vector indexes
- optimized similarity search

No API changes will be required when upgrading — only the underlying storage implementation will evolve.

```mermaid
flowchart LR
    Client[Client &#40Agents or MCP&#41] --> API[KB RAG API]

    API --> Hybrid[Hybrid Retrieval Engine]
    Hybrid --> Semantic[Semantic Vector Index]
    Hybrid --> Keyword[Keyword Index \n&#40Full‑Text Search&#41]
    Hybrid --> Metadata[Metadata Filters]

    Semantic --> Hybrid
    Keyword --> Hybrid
    Metadata --> Hybrid

    Hybrid --> Evidence[Evidence Pack Builder]
    Evidence --> API
    API --> Client
```
MCP appears as a client of the KB RAG API because it forwards developer queries from VS Code, but it does not perform retrieval logic itself. All hybrid search, ranking, and evidence pack construction occur inside KB RAG

**Key points:**

- Clients call the KB RAG API directly (Hermes) or via MCP (VS Code).
- Hybrid retrieval merges semantic + keyword + metadata filtering.
- The Evidence Pack Builder produces the structured output Hermes consumes.

In the current implementation, both the semantic vector index and keyword index are backed by SQL Server 2025+, using its VECTOR data type and full‑text/BM25‑style indexing. These correspond to the index structures described in the main KB RAG Architecture document.

---

# 3. Authentication & Authorization

KB RAG uses **internal service‑to‑service authentication**:

- No user tokens  
- No OAuth flows  
- No external exposure  

Clients authenticate using:

- Managed identity (preferred)
- Internal service certificates (fallback)

Authorization is coarse‑grained:  
**If a service can call KB RAG, it can access all indexes.**

---

# 4. Endpoints

### **POST /v1/query**
Primary hybrid retrieval endpoint.

### **POST /v1/batch-query**
Optional. Executes multiple queries in a single request.

### **GET /v1/health**
Health and readiness probe.

### **GET /v1/version**
Returns API version, index version, and embedding model version.

---

# 5. Request Schema

### **POST /v1/query**

```json
{
  "query": "How does the onboarding flow start?",
  "top_k": 8,
  "filters": {
    "service": "IdentityService",
    "domain": "Onboarding",
    "flow": "StartOnboarding",
    "component": "Controller"
  },
  "include": [
    "metadata",
    "chunks",
    "scores"
  ],
  "debug": false
}
```

### **Field Definitions**

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `query` | string | yes | Natural language query |
| `top_k` | int | no (default 8) | Number of results to return |
| `filters` | object | no | Metadata filters |
| `filters.service` | string | no | Service name |
| `filters.domain` | string | no | Domain name |
| `filters.flow` | string | no | Flow name |
| `filters.component` | string | no | Component name |
| `include` | array | no | Controls which fields are returned |
| `debug` | boolean | no | Returns raw scores, tokenized query, etc. |

---

# 6. Response Schema

### **POST /v1/query Response**

```json
{
  "query": "How does the onboarding flow start?",
  "results": [
    {
      "chunk_id": "identity_00123",
      "content": "The onboarding flow begins when...",
      "metadata": {
        "service": "IdentityService",
        "domain": "Onboarding",
        "flow": "StartOnboarding",
        "component": "Controller",
        "summary": "Entry point for onboarding flow"
      },
      "score": 0.87,
      "source": "semantic"
    }
  ],
  "debug": {
    "semantic_scores": [...],
    "keyword_scores": [...],
    "hybrid_weights": {
      "semantic": 0.7,
      "keyword": 0.3
    }
  }
}
```

---

# 7. Evidence Pack Format

Hermes Agent consumes an **evidence pack**, which is a structured representation of the retrieval results.

### Evidence Pack Schema Diagram

```mermaid
flowchart TD
    EP[Evidence Pack] --> Q[query]
    EP --> TR[top_results&#91&#93]
    EP --> CS[context_summary]
    EP --> FA[filters_applied]

    TR --> ChunkID[chunk_id]
    TR --> Content[content]
    TR --> Meta[metadata]
    TR --> Score[score]

    Meta --> Service[service]
    Meta --> Domain[domain]
    Meta --> Flow[flow]
    Meta --> Component[component]
    Meta --> Summary[summary]
```

### Evidence Pack Example

```json
{
  "query": "How does the onboarding flow start?",
  "top_results": [
    {
      "content": "...",
      "metadata": {
        "service": "IdentityService",
        "domain": "Onboarding",
        "flow": "StartOnboarding",
        "component": "Controller"
      },
      "score": 0.87
    }
  ],
  "context_summary": "The onboarding flow begins when...",
  "filters_applied": {
    "service": "IdentityService"
  }
}
```

Hermes Agent uses this pack to:

- Determine the domain and flow  
- Decide whether code retrieval is needed  
- Provide structured context to the LLM  

The evidence pack is the final output of the KB RAG retrieval pipeline. Any natural‑language generation, reasoning, or summarization based on this evidence is performed by the consuming system (e.g., Hermes, MCP, or UI layers), not by KB RAG.

---

# 8. Error Model

### **400 — Invalid Request**
- Missing query  
- Invalid filter structure  
- Unsupported include fields  

### **422 — Invalid Filters**
- Unknown service/domain/flow  
- Filter combination not allowed  

### **500 — Retrieval Failure**
- Index unavailable  
- Embedding model failure  
- Internal exception  

### **503 — Index Not Ready**
- Index rebuilding  
- Embedding model loading  

---

# 9. Versioning

KB RAG uses **URL‑based versioning**:

- `/v1/query` — current stable version  
- `/v2/query` — future enhancements (e.g., reranker, multi‑vector, domain‑specific embeddings)

Versioning applies to:

- API contract  
- Index schema  
- Embedding model version  

The `/v1/version` endpoint exposes:

```json
{
  "api_version": "1.0.0",
  "index_version": "2025.03.15",
  "embedding_model": "text-embedding-3-large"
}
```

---

# 10. Request Examples

### **Simple Query**

```json
{
  "query": "What does the IdentityService do?"
}
```

### **Filtered Query**

```json
{
  "query": "How does authentication work?",
  "filters": {
    "service": "IdentityService"
  }
}
```

### **Debug Mode**

```json
{
  "query": "Start onboarding",
  "debug": true
}
```

---

# 11. Summary

The KB RAG API provides:

- A stable hybrid retrieval interface  
- Metadata‑aware filtering  
- Structured evidence packs for Hermes  
- Deterministic behavior for MCP  
- Clear versioning and error handling  

This API is the backbone of knowledge retrieval across the entire troubleshooting and reasoning ecosystem.

---
