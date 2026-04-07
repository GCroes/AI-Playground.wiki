### The Enterprise Knowledge Layer

The KB RAG is the first major service in the enterprise AI architecture. Its purpose is to create a **shared, enterprise‑grade knowledge layer** that helps developers, product owners, and AI agents understand ABS more deeply and consistently. It addresses a core challenge: knowledge about ABS is scattered, incomplete, and often locked in code or tribal memory. The KB RAG turns that knowledge into a structured, queryable capability.

---

# 1. Purpose of the KB RAG

The KB RAG exists to:

- **Centralize knowledge:** documentation and system understanding  
- **Reduce rediscovery:** avoid re‑learning the same flows and behaviors  
- **Provide consistent grounding:** for developers, POs, and AI agents  
- **Reduce reliance on tribal knowledge:** make ABS understandable from artifacts  
- **Act as source of truth:** for system behavior and architecture  

It is the **first real knowledge capability** the enterprise will have.

---

# 2. High‑level architecture

```mermaid
flowchart TD
    subgraph Sources[Knowledge Sources]
        Docs[Docs / Confluence]
        Arch[Architecture Notes]
        Flows[Functional Flows]
        SME[SME Explanations]
        MCPGen[MCP-Generated Summaries]
    end

    Sources --> Ingest[Ingestion Pipeline]

    Ingest --> Chunking[Chunking Layer<br/>• Flow-aware segmentation<br/>• Doc-aware chunking]

    Chunking --> EmbedIndex[Embedding + Indexing]

    EmbedIndex --> API[KB RAG API<br/>• /query • /ingest • /reindex]

    API --> DevPO[Developers / Product Owners / Stakeholders]
    API --> MCP[MCP Server]
    API --> Agents[AI Systems / Agents]
```

The KB RAG is intentionally simple, stable, and service‑oriented—a clean boundary between knowledge ingestion and knowledge retrieval.

---

# 3. KB RAG index architecture

The KB RAG Index Architecture describes how content flows from ingestion into the hybrid retrieval engine. It shows how documents are chunked, enriched with metadata, embedded, indexed, and ultimately made available for hybrid search.

This diagram is the “engine room” of KB RAG—it explains how the system is built internally and how each layer contributes to retrieval quality and performance.

## 3.1. KB RAG index architecture diagram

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

## 3.2. Description

### 3.2.1. Ingestion pipeline

The ingestion pipeline transforms raw documentation into structured, searchable knowledge.

- **Document loaders:**  
  Load Markdown, Confluence exports, architectural docs, and internal knowledge sources.

- **Chunking engine:**  
  Splits documents into semantically meaningful chunks (typically 300–800 tokens).

- **Metadata extraction:**  
  Generates structured metadata:
  - service  
  - domain  
  - flow  
  - component  
  - summary  
  - dependencies  

- **Embedding model:**  
  Converts each chunk into a dense vector representation using a **local embedding model**.

---

### 3.2.2. Index layer

KB RAG maintains three parallel index structures:

- **Semantic vector index:**  
  High‑recall semantic search using embeddings.

- **Keyword index (BM25):**  
  High‑precision lexical search for exact matches and terminology.

- **Metadata store:**  
  Fast filtering by service, domain, flow, and component.

These indexes are independent but synchronized during ingestion.

---

### 3.2.3. Hybrid retrieval engine

At query time, KB RAG performs:

- semantic search  
- keyword search  
- metadata filtering  
- score fusion (semantic + keyword)  

The hybrid engine merges results using weighted scoring to balance precision and recall.

---

### 3.2.4. Evidence pack builder

The final stage constructs a structured evidence pack containing:

- top results  
- metadata  
- chunk content  
- hybrid scores  
- applied filters  
- optional debug information  

This evidence pack is consumed by Hermes and other agents for reasoning and troubleshooting.

---

# 4. Ingestion pipeline

The ingestion pipeline transforms raw knowledge into structured, retrievable content.

## 4.1. Sources

- Confluence documentation  
- Architecture descriptions  
- Functional flow diagrams and narratives  
- SME‑provided explanations  
- MCP‑generated file summaries and metadata  

### SME knowledge (definition)

“SME knowledge” refers to **Subject Matter Expert–provided explanations, insights, and clarifications** that are not captured in formal documentation. This includes:

- tribal knowledge  
- architectural intent  
- undocumented decisions  
- clarifications about real‑world behavior  
- distilled Slack/Teams conversations  
- structured SME interviews  

This content is curated and transformed into structured documentation before ingestion.

---

## 4.2. Processing steps

- Normalize formatting  
- Extract hierarchy and structure  
- Identify flows, components, and domains  
- Chunk content into semantically meaningful units  
- Attach metadata (generated via MCP)  
- Generate embeddings locally  
- Index into SQL Server  

The pipeline can run manually, on schedule, or on change events.

---

# 5. Metadata generation via MCP

MCP analyzes the ABS codebase and produces structured metadata that enriches the knowledge index.

## 5.1. What MCP generates

- file path and module  
- component classification  
- high‑level summary  
- key functions and responsibilities  
- domain hints  
- flow participation  
- dependencies and relationships  

---

## 5.2. Code ingestion model

### 5.2.1. Why raw code is not ingested

Raw source code is **not** ingested, embedded, or indexed.  
Instead, KB RAG ingests **MCP‑generated metadata**.

This ensures:

- high‑quality semantic retrieval  
- secure handling of implementation details  
- a conceptual knowledge layer rather than a code search engine  

### 5.2.2. What is ingested

- file summaries  
- component classification  
- function signatures  
- call graphs  
- domain hints  
- flow participation  
- dependencies  

### 5.2.3. What is not ingested

- raw source code  
- function bodies  
- class implementations  
- line‑level logic  

### 5.2.4. Why this matters

This separation ensures:

- clean responsibilities  
- secure handling of code  
- scalable and maintainable indexing  
- alignment with Hermes (conceptual knowledge from KB RAG, code from MCP)

---

# 6. Metadata schema

| Field      | Purpose                          |
|-----------|-----------------------------------|
| `service` | ABS service or module             |
| `domain`  | Business domain                   |
| `flow`    | Functional flow name              |
| `component` | UI, backend, workflow, integration |
| `source`  | Confluence, SME, MCP summary      |
| `version` | Document version or timestamp     |
| `tags`    | Additional keywords               |

Metadata enables precise filtering and contextual retrieval.

---

# 7. Index strategy

The KB RAG maintains a single index:

### `kb_index`

Contains:

- documentation  
- flows  
- architecture descriptions  
- SME knowledge  
- MCP summaries  

### Search method

- hybrid retrieval (vector + keyword)  
- metadata filtering  
- optional reranking  

This ensures stable, predictable, high‑quality answers.

---

# 8. Retrieval patterns

All retrieval happens through the **KB RAG API**. The index is never accessed directly.

## 8.1. Developer queries (via MCP or web UI)

Developers access KB RAG through:

- the MCP server  
- a future web UI  
- direct API calls  

Example:  
> “Explain how the onboarding flow works.”

---

## 8.2. PO / stakeholder queries

Product owners and analysts use:

- a web interface  
- dashboards  
- direct API calls  

Example:  
> “What does the billing engine do?”

---

## 8.3. AI agent grounding (Hermes and others)

Hermes and other agents use KB RAG to:

- retrieve conceptual knowledge  
- understand flows and domains  
- avoid hallucinations  
- prepare evidence packs for reasoning  

---

## 8.4. Multi‑turn reasoning (future)

Hermes will orchestrate multi‑step retrieval workflows using:

- refinement queries  
- follow‑up questions  
- batch‑query endpoints  

---

## 8.5. Why KB RAG does not perform generation (G)

The KB RAG service intentionally performs only **Retrieval and Augmentation (RA)**. It does **not** perform the **Generation (G)** step. This separation keeps KB RAG deterministic, explainable, and model‑agnostic.

Generation is performed by the **consuming system**, not by KB RAG:

- **Hermes** uses the evidence pack to perform reasoning and generate answers  
- **MCP** may use a local model (e.g., in VS/VS Code) to generate explanations for developers  
- **A web UI or chatbot** may call a model to turn the evidence pack into conversational responses  
- **Other agents** can apply their own generation logic as needed  

This design keeps KB RAG focused on high‑quality retrieval while allowing each consumer to generate output in the format and style appropriate for its workflow.

---

# 9. API design (initial)

### `POST /query`

- **Input:** natural language question  
- **Output:** retrieved chunks + metadata + citations  

### `POST /ingest`

- **Input:** document or text  
- **Output:** ingestion status  

### `POST /reindex`

- **Input:** optional filters  
- **Output:** reindex status  

The API is intentionally minimal and stable.

---

# 10. Technology stack for KB RAG and Hermes

The stack is optimized for:

- .NET development  
- SQL Server as the primary data platform  
- local‑first embedding generation  
- future cloud migration (Azure or AWS)  
- scalable hybrid retrieval  

---

## 10.1. Databases & storage technologies

### SQL Server 2022 (Current Implementation)

KB RAG currently uses SQL Server 2022 as the primary storage engine for:

- chunk storage
- metadata storage
- embedding vectors (stored as VARBINARY)
- hybrid retrieval
- index versioning
- evidence pack generation

Because SQL Server 2022 does not include native VECTOR support, embeddings are stored using:

- custom vector tables
- cosine similarity implemented via external libraries or SQL CLR
- full‑text indexing for keyword/BM25‑style search

This provides full functionality today while keeping the architecture stable.

### Planned Upgrade Path: SQL Server 2025+

The architecture is designed to migrate seamlessly to SQL Server 2025+, which introduces:

- native VECTOR data type
- built‑in vector indexes
- optimized cosine similarity search
- tighter integration with Microsoft.Extensions.VectorData

No API or ingestion changes will be required, only the storage layer will evolve.

---

## 10.2. Embedding models (local‑first)

KB RAG uses **local embedding models** to avoid cloud dependencies.

### Recommended local models

| Model              | Strengths                    |
|--------------------|-----------------------------|
| BGE‑Small / BGE‑Base | High‑quality, CPU‑friendly |
| MiniLM‑L6‑v2       | Very fast, ideal for PoC/MVP |
| E5‑Small / E5‑Base | Strong semantic performance |
| Phi‑3 Embeddings (future) | On‑prem, private      |

### CPU vs GPU requirements

- All recommended models run efficiently on **CPU**  
- GPU is optional for high‑volume ingestion or larger models  
- Migration to SQL Server 2025+ does not require model changes

---

## 10.3. SQL Server–based RAG architecture diagram

```mermaid
flowchart LR
    subgraph Ingestion[Ingestion Pipeline]
        Loader[Document Loaders] --> Chunker[Chunking Engine]
        Chunker --> Metadata[Metadata Extraction]
        Metadata --> Embed[Local Embedding Model]
    end

    subgraph SQLServer[SQL Server 2025+]
        Embed --> VecTable[Vector Table - Embeddings]
        Metadata --> MetaTable[Metadata Table]
        Chunker --> ChunkTable[Chunk Table]
        VecTable --> VecIndex[Vector Index]
        MetaTable --> KeywordIndex[Keyword Index]
    end

    subgraph Retrieval[Hybrid Retrieval Engine]
        Query[Query Embedding (Local)] --> VecIndex
        Query --> KeywordIndex
        VecIndex --> Fusion[Score Fusion]
        KeywordIndex --> Fusion
        MetaTable --> Fusion
    end

    Fusion --> Evidence[Evidence Pack Builder]
    Evidence --> Hermes[Hermes Agent]
```

---

# 11. Role in the architecture

The KB RAG is the foundation of the enterprise AI architecture. It provides:

- the first shared knowledge capability  
- the grounding layer for all future AI agents  
- the basis for Hermes’ reasoning and troubleshooting  
- a scalable way to document ABS and make it accessible  

KB RAG provides **RA (Retrieval + Augmentation)**; Hermes and other agents perform **G (Generation)**. Hermes retrieves conceptual knowledge from KB RAG and code from MCP.

---

# 12. KB RAG error handling flow

(Existing error handling diagram and description remain valid and unchanged.)

---

# 13. Non‑goals

The KB RAG is **not**:

- a code search engine  
- a replacement for MCP  
- a document management system  
- a chat system  
- a real‑time incident analysis tool  
- a multi‑tenant knowledge platform  

---

# 14. Future enhancements

Potential future capabilities:

- rerankers  
- multi‑vector embeddings  
- domain‑specific embedding models  
- ingestion UI  
- multi‑tenant support  
- automated flow extraction  
- incident RAG integration  

---