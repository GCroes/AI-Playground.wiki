# KB RAG — Architecture & Design  
### The Enterprise Knowledge Layer

The KB RAG is the first major service in the AI architecture. Its purpose is to create a **shared, enterprise‑grade knowledge layer** that helps developers, product owners, and AI agents understand ABS more deeply and consistently. It addresses a core challenge: knowledge about ABS is scattered, incomplete, and often locked in code or tribal memory. The KB RAG turns that knowledge into a structured, queryable capability.

---

## 1. Purpose of the KB RAG

The KB RAG exists to:

- centralize documentation and system knowledge  
- reduce rediscovery work across a large, complex codebase  
- provide consistent grounding for developers, POs, and AI agents  
- make ABS understandable without relying on tribal knowledge  
- serve as the authoritative source of truth for system behavior  

It is the **first real knowledge capability** the enterprise will have.

---

## 2. High‑Level Architecture



      ┌──────────────────────────────┐
      │      Knowledge Sources        │
      │  - Docs / Confluence          │
      │  - Architecture notes         │
      │  - Functional flows           │
      │  - SME explanations           │
      │  - MCP-generated summaries    │
      └──────────────┬───────────────┘
                     │
            Ingestion Pipeline
                     │
      ┌──────────────▼──────────────┐
      │        Chunking Layer        │
      │  - Flow-aware segmentation   │
      │  - Doc-aware chunking        │
      └──────────────┬──────────────┘
                     │
            Embedding + Indexing
                     │
      ┌──────────────▼──────────────┐
      │          KB RAG API          │
      │  - /query                    │
      │  - /ingest                   │
      │  - /reindex                  │
      └──────────────┬──────────────┘
                     │
                 Hermes (future)
                     │
      ┌──────────────▼──────────────┐
      │   Developers / PO / AI       │
      └──────────────────────────────┘


The KB RAG is intentionally simple, stable, and service‑oriented — a clean boundary between knowledge ingestion and knowledge retrieval.

---

## 3. KB RAG Index Architecture

The KB RAG Index Architecture describes how content flows from ingestion into the hybrid retrieval engine. It shows how documents are chunked, enriched with metadata, embedded, indexed, and ultimately made available for hybrid search.

This diagram is the “engine room” of KB RAG — it explains how the system is built internally and how each layer contributes to retrieval quality and performance.

---

### 3.1. **KB RAG Index Architecture Diagram**

```mermaid
flowchart LR
    subgraph Ingestion[Ingestion Pipeline]
        Loader[Document Loaders] --> Chunker[Chunking Engine]
        Chunker --> MetadataGen[Metadata Extraction]
        MetadataGen --> Embeddings[Embedding Model]
    end

    subgraph Indexes[Index Layer]
        Embeddings --> VecIndex[Semantic Vector Index]
        MetadataGen --> KeywordIndex[Keyword Index - BM25]
        MetadataGen --> MetaStore[Metadata Store]
    end

    subgraph Retrieval[Hybrid Retrieval Engine]
        VecIndex --> Hybrid[Hybrid Scoring & Fusion]
        KeywordIndex --> Hybrid
        MetaStore --> Hybrid
    end

    Hybrid --> EvidencePack[Evidence Pack Builder]
```

---

### 3.2. **Description**

#### 3.2.1. **Ingestion Pipeline**
The ingestion pipeline transforms raw documentation into structured, searchable knowledge.

- **Document Loaders**  
  Load Markdown, Confluence exports, architectural docs, and internal knowledge sources.

- **Chunking Engine**  
  Splits documents into semantically meaningful chunks (typically 300–800 tokens).

- **Metadata Extraction**  
  Generates structured metadata:
  - service  
  - domain  
  - flow  
  - component  
  - summary  
  - dependencies  

- **Embedding Model**  
  Converts each chunk into a dense vector representation.

---

#### 3.2.2. **Index Layer**
KB RAG maintains three parallel index structures:

- **Semantic Vector Index**  
  High‑recall semantic search using embeddings.

- **Keyword Index (BM25)**  
  High‑precision lexical search for exact matches and terminology.

- **Metadata Store**  
  Fast filtering by service, domain, flow, and component.

These indexes are independent but synchronized during ingestion.

---

#### 3.2.3. **Hybrid Retrieval Engine**
At query time, KB RAG performs:

- semantic search  
- keyword search  
- metadata filtering  
- score fusion (semantic + keyword)  

The hybrid engine merges results using weighted scoring to balance precision and recall.

---

#### 3.2.4. **Evidence Pack Builder**
The final stage constructs a structured evidence pack containing:

- top results  
- metadata  
- chunk content  
- hybrid scores  
- applied filters  
- optional debug information  

This evidence pack is consumed by Hermes Agent for reasoning and troubleshooting.

---

## 4. Ingestion Pipeline

The ingestion pipeline transforms raw knowledge into structured, retrievable content.

### 4.1. **Sources**
- Confluence documentation  
- Architecture descriptions  
- Functional flow diagrams and narratives  
- SME‑provided explanations  
- MCP‑generated file summaries and metadata  

### 4.2. **Processing Steps**
- Normalize formatting  
- Extract hierarchy and structure  
- Identify flows, components, and domains  
- Chunk content into semantically meaningful units  
- Attach metadata (generated via MCP)  
- Embed and index  

The pipeline can run manually, on schedule, or on change events in the future.

---

## 5. Metadata Generation via MCP

MCP plays a critical role in the KB RAG design. Since MCP has direct access to the ABS codebase and internal tools, it can analyze each file and produce structured metadata that enriches the knowledge index.

### 5.1. **What MCP Generates**
- file path and module  
- component classification (UI, backend, workflow, integration)  
- high‑level summary of the file  
- key functions, classes, and responsibilities  
- domain hints (billing, onboarding, etc.)  
- flow participation (if identifiable)  
- dependencies and relationships  

This metadata is passed into the KB RAG ingestion pipeline, ensuring that the knowledge index remains accurate, contextual, and aligned with the actual system.

### 5.2. Code Ingestion Model  

#### 5.2.1. Why raw code is not ingested into the KB RAG

A critical design decision in the KB RAG architecture is that **raw source code is not ingested, embedded, or indexed**. Instead, the KB RAG ingests **MCP‑generated metadata** derived from the codebase.

This approach ensures that the KB RAG remains a clean, conceptual knowledge layer rather than a code search engine. Embedding raw code would introduce noise, degrade retrieval quality, and expose implementation details that do not belong in a shared enterprise knowledge index.

#### 5.2.2. What is ingested  
Only **structured metadata extracted by MCP**, including:

- file summaries  
- component classification  
- function signatures  
- call graphs (when available)  
- domain hints  
- flow participation  
- dependencies  

This metadata provides the architectural and functional context needed for understanding ABS without embedding the code itself.

#### 5.2.3. What is not ingested  
The KB RAG does **not** ingest:

- raw source code  
- function bodies  
- class implementations  
- line‑level logic  

These remain accessible through MCP, not through the KB RAG.

#### 5.2.4. Why this matters  
This separation ensures:

- high‑quality semantic retrieval  
- consistent grounding for all personas  
- secure handling of implementation details  
- a scalable and maintainable knowledge index  

It also aligns with the future architecture: **Hermes retrieves conceptual knowledge from KB RAG and full code from MCP**, keeping responsibilities clean and well‑defined.

---

## 6. Metadata Schema

The KB RAG uses a metadata‑rich indexing strategy. Initial schema:

| Field | Purpose |
|-------|---------|
| `service` | ABS service or module |
| `domain` | Business domain (billing, onboarding, etc.) |
| `feature` | Feature or capability |
| `component` | UI, backend, workflow, integration |
| `flow` | Functional flow name |
| `source` | Confluence, SME, MCP summary |
| `version` | Document version or timestamp |
| `tags` | Additional keywords |

Metadata enables precise filtering, contextual retrieval, and future Hermes workflows.

---

## 7. Index Strategy

The KB RAG maintains a single index:

### **`kb_index`**
Contains:

- documentation  
- flows  
- architecture descriptions  
- SME knowledge  
- MCP summaries  

### **Search Method**
- hybrid retrieval (vector + keyword)  
- metadata filtering  
- reranking for relevance  

This ensures stable, predictable, high‑quality answers.

---

## 8. Retrieval Patterns

The KB RAG supports multiple retrieval modes:

### **Developer queries (via MCP)**
> “Explain how the onboarding flow works.”

### **PO / stakeholder queries**
> “What does the billing engine do?”

### **AI agent grounding**
Hermes will use KB RAG to avoid hallucinations and maintain consistency.

### **Multi‑turn reasoning (future)**
Hermes will orchestrate multi‑step retrieval workflows.

---

## 9. API Design (Initial)

### **`POST /query`**
- input: natural language question  
- output: retrieved chunks + metadata + citations  

### **`POST /ingest`**
- input: document or text  
- output: ingestion status  

### **`POST /reindex`**
- input: optional filters  
- output: reindex status  

The API is intentionally minimal and stable.

---

Absolutely, Gerald — here is the **full Technology Stack section**, including the **SQL Server–based RAG architecture diagram** you asked for. I’ve written it so it fits seamlessly into your KB RAG Architecture document, with the same tone, structure, and clarity we’ve been building throughout.

This section gives you:

- A complete technology stack overview  
- Clear recommendations for databases, vector stores, embedding models, and LLMs  
- A diagram showing how SQL Server fits into the RAG pipeline  
- A narrative that aligns with your .NET‑first enterprise environment  

Let’s drop it in.

---

## 10. Technology Stack for KB RAG and Hermes

This section defines the recommended databases, vector stores, embedding models, and LLM models used across KB RAG and Hermes. The goal is to ensure consistency, performance, and future‑proofing across the entire reasoning and retrieval ecosystem.

The stack is optimized for:

- **.NET development**  
- **SQL Server as the primary data platform**  
- **Enterprise security and compliance**  
- **Hermes augmentation and reasoning**  
- **Scalable hybrid retrieval**  

---

### 10.1. Databases & Storage Technologies

Your system already uses **SQL Server** for transactional workloads. With SQL Server 2025+, you now gain **native vector search**, which makes it a first‑class option for enterprise RAG.

#### 10.1.1. **1.1 SQL Server 2025+ (Primary Vector Store)**  
SQL Server now supports:

- `VECTOR` data type  
- Vector indexes  
- Cosine similarity search  
- JSON metadata storage  
- Integration with Microsoft.Extensions.VectorData  
- High‑performance hybrid search (semantic + keyword)  

This allows KB RAG to run entirely inside your existing infrastructure, with no new operational burden.

#### 10.1.2. **Use SQL Server for:**

- Chunk storage  
- Metadata storage  
- Embeddings storage  
- Hybrid retrieval  
- Index versioning  
- Evidence pack generation  

#### 10.1.3. **Why SQL Server is ideal for your architecture**

- You already operate it at scale  
- It integrates natively with .NET  
- It avoids introducing new vector DB infrastructure  
- It supports enterprise security and compliance  
- It aligns with Microsoft’s RAG‑first roadmap  

---

### 10.2. Vector Database Alternatives (Optional)

If you ever need **distributed**, **GPU‑accelerated**, or **cloud‑native** vector search, these are the recommended alternatives:

| Vector DB | Strengths | Notes |
|-----------|-----------|-------|
| **Azure AI Search** | Hybrid search, semantic ranking, filters | Best cloud‑native option |
| **Qdrant** | Fast, open‑source, Rust‑based | Excellent .NET support |
| **Milvus** | Massive scale, distributed | Overkill for most enterprise RAG |
| **Pinecone** | Managed, high‑performance | External dependency; less ideal for internal systems |

For now, **SQL Server is more than sufficient** for your scale and architecture.

---

### 10.3. Embedding Models (Chunks + Queries)

KB RAG requires **two embedding operations**:

- Chunk embeddings (during ingestion)  
- Query embeddings (during retrieval)  

Both must use the **same embedding model** to ensure vector space compatibility.

### 10.3.1. **Recommended Embedding Models**

| Model | Strengths | Notes |
|-------|-----------|-------|
| **text-embedding-3-large** | Highest accuracy | Best for enterprise RAG |
| **text-embedding-3-small** | Fast, cost‑efficient | Good for large ingestion volumes |
| **Phi‑3 Embeddings** (future) | On‑prem, private | Ideal for internal compliance |

These models integrate cleanly with:

- Microsoft.Extensions.AI  
- Microsoft.Extensions.VectorData  
- SQL Server vector indexing  

---

### 10.4. LLM Models for Hermes (Reasoning & Augmentation)

Hermes requires a **reasoning‑optimized model**, not an embedding model.

### ### **Recommended LLMs**

| Model | Strengths | Notes |
|-------|-----------|-------|
| **GPT‑4.1** | Best reasoning, best tool use | Ideal for Hermes Agent |
| **GPT‑4.1‑mini** | Fast, cheap | Great for high‑volume queries |
| **Phi‑3‑medium** (future) | On‑prem, private | For internal deployments |
| **GPT‑4.1‑Turbo** | Balanced | Good for production workloads |

Hermes uses the LLM for:

- tool‑planning  
- reasoning  
- summarization  
- troubleshooting  
- code explanation  
- incident analysis  

Retrieval is handled by KB RAG + MCP, not the LLM.

---

### 10.5. SQL Server–Based RAG Architecture Diagram

This diagram shows how SQL Server fits into the KB RAG ingestion and retrieval pipeline.

```mermaid
flowchart LR
    subgraph Ingestion[Ingestion Pipeline]
        Loader[Document Loaders] --> Chunker[Chunking Engine]
        Chunker --> Metadata[Metadata Extraction]
        Metadata --> Embed[Embedding Model]
    end

    subgraph SQLServer[SQL Server 2025+]
        Embed --> VecTable[Vector Table - Embeddings]
        Metadata --> MetaTable[Metadata Table]
        Chunker --> ChunkTable[Chunk Table]
        VecTable --> VecIndex[Vector Index]
        MetaTable --> KeywordIndex[Keyword Index]
    end

    subgraph Retrieval[Hybrid Retrieval Engine]
        Query[Query Embedding] --> VecIndex
        Query --> KeywordIndex
        VecIndex --> Fusion[Score Fusion]
        KeywordIndex --> Fusion
        MetaTable --> Fusion
    end

    Fusion --> Evidence[Evidence Pack Builder]
    Evidence --> Hermes[Hermes Agent]
```

---

### 10.6. Summary of Stack

### **Databases**
- SQL Server 2025+ (primary vector + metadata store)

### **Vector Search**
- SQL Server vector indexing  
- Optional: Azure AI Search or Qdrant (future scale)

### **Embedding Models**
- text‑embedding‑3‑large (recommended)  
- text‑embedding‑3‑small (fast alternative)

### **LLM Models for Hermes**
- GPT‑4.1 (primary reasoning model)  
- GPT‑4.1‑mini (fallback)  
- Phi‑3 (future private deployment)


---

## 11. Role in the Architecture

The KB RAG is the foundation of the enterprise AI architecture. It provides:

- the first shared knowledge capability  
- the grounding layer for all future AI agents  
- the basis for Hermes’ reasoning and troubleshooting  
- a scalable way to document ABS and make it accessible  

Incident RAG will be introduced later through Hermes, but the KB RAG is the backbone of understanding.

## 12. KB RAG Error Handling Flow

The KB RAG Error Handling Flow defines how the system behaves under failure conditions. It ensures predictable, safe, and transparent behavior for clients such as Hermes Agent and MCP.

This section describes how KB RAG validates requests, handles partial failures, applies fallbacks, and returns consistent error codes.

---

### 12.1. **KB RAG Error Handling Flow Diagram**

```mermaid
flowchart TD
    Client[Client Request] --> Validate[Validate Request]

    Validate -->|Invalid Query| Err400[400 Bad Request]
    Validate -->|Invalid Filters| Err422[422 Invalid Filters]
    Validate --> Proceed[Proceed to Retrieval]

    Proceed --> SemanticSearch[Semantic Search]
    Proceed --> KeywordSearch[Keyword Search]
    Proceed --> MetaFilter[Apply Metadata Filters]

    SemanticSearch -->|Failure| SemanticFallback[Fallback: Keyword Only]
    KeywordSearch -->|Failure| KeywordFallback[Fallback: Semantic Only]

    SemanticFallback --> Merge
    KeywordFallback --> Merge

    SemanticSearch --> Merge[Merge & Score Fusion]
    KeywordSearch --> Merge
    MetaFilter --> Merge

    Merge -->|No Results| Empty[Return Empty Result Set]
    Merge -->|Success| Evidence[Build Evidence Pack]

    Evidence --> ClientResponse[Return Response]

    SemanticSearch -->|Index Down| Err503[503 Index Not Ready]
    KeywordSearch -->|Index Down| Err503
    Merge -->|Internal Error| Err500[500 Internal Error]
```

---

### 12.2. **Description**

#### 12.2.1. **Request Validation**
KB RAG validates:

- query presence  
- filter structure  
- include fields  
- data types  

Failures return:

- **400 Bad Request** (malformed input)  
- **422 Invalid Filters** (unknown service/domain/flow/component)

---

#### 12.2.2. **Retrieval Execution**
KB RAG attempts:

- semantic search  
- keyword search  
- metadata filtering  

These operations run independently.

---

#### 12.2.3. **Partial Failure Handling**
If one retrieval path fails:

- **Semantic index failure → fallback to keyword‑only**  
- **Keyword index failure → fallback to semantic‑only**

This ensures the system remains usable even under partial degradation.

---

#### 12.2.4. **Full Failure Handling**
If both indexes fail or the system is unavailable:

- **503 Index Not Ready**  
  - index rebuilding  
  - embedding model loading  
  - vector store unavailable  

- **500 Internal Error**  
  - unexpected exceptions  
  - scoring failures  
  - corrupted metadata  

---

#### 12.2.5. **Merge & Score Fusion**
If retrieval succeeds:

- semantic and keyword results are merged  
- metadata filters are applied  
- hybrid scoring is computed  

If no results remain after filtering:

- an **empty result set** is returned (not an error)

---

#### 12.2.6. *Evidence Pack Construction**
If retrieval succeeds, KB RAG builds the evidence pack:

- top results  
- metadata  
- scores  
- applied filters  
- optional debug info  

This is returned to the client.