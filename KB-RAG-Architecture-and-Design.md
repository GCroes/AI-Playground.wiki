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

## 3. Ingestion Pipeline

The ingestion pipeline transforms raw knowledge into structured, retrievable content.

### **Sources**
- Confluence documentation  
- Architecture descriptions  
- Functional flow diagrams and narratives  
- SME‑provided explanations  
- MCP‑generated file summaries and metadata  

### **Processing Steps**
- Normalize formatting  
- Extract hierarchy and structure  
- Identify flows, components, and domains  
- Chunk content into semantically meaningful units  
- Attach metadata (generated via MCP)  
- Embed and index  

The pipeline can run manually, on schedule, or on change events in the future.

---

## 4. Metadata Generation via MCP

MCP plays a critical role in the KB RAG design. Since MCP has direct access to the ABS codebase and internal tools, it can analyze each file and produce structured metadata that enriches the knowledge index.

### **What MCP Generates**
- file path and module  
- component classification (UI, backend, workflow, integration)  
- high‑level summary of the file  
- key functions, classes, and responsibilities  
- domain hints (billing, onboarding, etc.)  
- flow participation (if identifiable)  
- dependencies and relationships  

This metadata is passed into the KB RAG ingestion pipeline, ensuring that the knowledge index remains accurate, contextual, and aligned with the actual system.

---

## 5. Metadata Schema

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

## 6. Index Strategy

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

## 7. Retrieval Patterns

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

## 8. API Design (Initial)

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

## 9. Role in the Architecture

The KB RAG is the foundation of the enterprise AI architecture. It provides:

- the first shared knowledge capability  
- the grounding layer for all future AI agents  
- the basis for Hermes’ reasoning and troubleshooting  
- a scalable way to document ABS and make it accessible  

Incident RAG will be introduced later through Hermes, but the KB RAG is the backbone of understanding.