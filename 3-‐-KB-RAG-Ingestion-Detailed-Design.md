### From raw content to a metadata‑rich knowledge index

This document describes the **ingestion pipeline** of the KB RAG in detail, using a **top‑down design**:

- First: end‑to‑end **activity** and **sequence** diagrams  
- Then: zoom into each sub‑process with its own diagrams and algorithms  

MCP uses a **ContentSource abstraction**, so ingestion is agnostic to where content resides (local folder, Git checkout, remote storage, etc.).

This document covers only the ingestion side of KB RAG, which is responsible for Retrieval and Augmentation (RA). Generation (G) is intentionally handled by consuming systems such as Hermes, MCP, or UI layers, not by the ingestion pipeline.
---

## 1. End‑to‑end ingestion overview

### 1.1 Ingestion activity diagram

```mermaid
flowchart TD
    A[Start Ingestion] --> B[Discover Content via ContentSource]
    B --> C{New or Changed?}
    C -->|No| Z[Skip File]
    C -->|Yes| D[Normalize & Parse]
    D --> E[Build Internal Document Model]
    E --> F[Chunking]
    F --> G[Metadata Enrichment]
    G --> H[Generate Embeddings]
    H --> I[Write to Vector Index]
    I --> J[Write to Keyword Index]
    J --> K[Update Ingestion State]
    K --> L[End Ingestion]
```

---

### 1.2 Ingestion sequence diagram

```mermaid
sequenceDiagram
    participant CS as ContentSource
    participant MCP as MCP
    participant KBRAG as KB RAG Ingestion API
    participant VecIdx as Vector Index
    participant KWIdx as Keyword Index
    participant State as Ingestion State Store

    MCP->>CS: listFiles(rootPath)
    CS-->>MCP: FileInfo[]
    loop For each file
        MCP->>CS: readFile(path)
        CS-->>MCP: fileContent
        MCP->>State: getLastHash(path)
        State-->>MCP: lastHash or null
        MCP->>MCP: computeHash(fileContent)
        alt New or changed
            MCP->>MCP: normalize & parse
            MCP->>MCP: build document model & chunks
            MCP->>KBRAG: POST /ingest {documents/chunks}
            KBRAG->>VecIdx: store vectors + metadata
            KBRAG->>KWIdx: update keyword index
            KBRAG->>State: update hash + timestamp
            KBRAG-->>MCP: ingestion status
        else Unchanged
            MCP-->>MCP: skip file
        end
    end
```

---

## 2. Content discovery

Discovery determines **which files need ingestion or update**.

### 2.1 ContentSource abstraction

MCP never reads “local files” directly. It uses a **ContentSource** interface:

```text
interface ContentSource {
    listFiles(rootPath): FileInfo[]
    readFile(path): string
    getMetadata(path): FileMetadata
}
```

- `FileInfo`:
  - `path: string`
  - `size: number`
  - `lastModified: timestamp`
- `FileMetadata` (optional):
  - `logicalPath`
  - `repo`
  - `branch`
  - `commitId`
  - etc.

Implementations can be:

- Local folder  
- Git checkout  
- Remote storage  
- GitHub API (future)

---

### 2.2 Discovery activity diagram

```mermaid
flowchart TD
    A[Start Discovery] --> B[Call ContentSource - listFiles]
    B --> C[Iterate Files]
    C --> D[readFile]
    D --> E[computeHash]
    E --> F[getLastHash from State]
    F --> G{Hash changed?}
    G -->|No| H[Mark as Unchanged]
    G -->|Yes| I[Mark as To Ingest]
    I --> J[Add to Ingestion Queue]
    H --> K{More Files?}
    J --> K
    K -->|Yes| C
    K -->|No| L[End Discovery]
```

---

### 2.3 Discovery sequence diagram

```mermaid
sequenceDiagram
    participant CS as ContentSource
    participant MCP as MCP
    participant State as Ingestion State Store

    MCP->>CS: listFiles(rootPath)
    CS-->>MCP: FileInfo[]
    loop For each file
        MCP->>CS: readFile(path)
        CS-->>MCP: content
        MCP->>MCP: computeHash(content)
        MCP->>State: getLastHash(path)
        State-->>MCP: lastHash or null
        alt New or changed
            MCP-->>MCP: add to ingestion queue
        else Unchanged
            MCP-->>MCP: skip
        end
    end
```

---

### 2.4 Discovery algorithm

**Inputs:**

- `rootPath`
- `ContentSource`
- `IngestionStateStore`

**Outputs:**

- `ingestionQueue: List<DiscoveredFile>`

**Pseudo‑logic:**

```text
ingestionQueue = []

files = ContentSource.listFiles(rootPath)

for file in files:
    content = ContentSource.readFile(file.path)
    hash = computeHash(content)
    last = StateStore.getLastHash(file.path)

    if last is null or last.hash != hash:
        ingestionQueue.append({
            path: file.path,
            content: content,
            hash: hash
        })

return ingestionQueue
```

---

## 3. Normalize & parse

This stage converts raw content into a **structured internal document model**.

We distinguish:

- **Documentation files** (Markdown, text, exports)  
- **MCP JSON payloads** (code metadata)

---

### 3.1 Normalize & parse activity diagram

```mermaid
flowchart TD
    A[Start Normalize & Parse] --> B{File Type?}
    B --> C[Documentation]
    B --> D[MCP JSON]
    C --> E[Normalize Doc Text]
    E --> F[Extract Headings & Sections]
    F --> G[Build Document Model]
    D --> H[Validate JSON Schema]
    H --> I[Map JSON to Document Model]
    G --> J[Output Document Model]
    I --> J
    J --> K[End Normalize & Parse]
```

---

### 3.2 Normalize & parse sequence diagram

```mermaid
sequenceDiagram
    participant MCP as MCP
    participant Parser as Normalizer/Parser

    MCP->>Parser: normalizeAndParse(file)
    alt Documentation
        Parser->>Parser: strip/convert formatting
        Parser->>Parser: extract headings & sections
        Parser-->>MCP: DocumentModel
    else MCP JSON
        Parser->>Parser: validate JSON schema
        Parser->>Parser: map fields to DocumentModel
        Parser-->>MCP: DocumentModel
    end
```

---

### 3.3 Documentation normalization

**Steps:**

1. Detect format (Markdown, HTML export, plain text).
2. Convert to normalized Markdown‑like text:
   - strip HTML tags if needed  
   - map `<h1>`…`<h6>` to `#`…`######`
3. Normalize:
   - line endings  
   - bullet styles  
   - code fences
4. Extract:
   - `title` (first `#` or filename)  
   - heading hierarchy  
   - sections (content under each heading)
5. Build `DocumentModel`:

```json
{
  "id": "doc-abs-architecture",
  "path": "/docs/architecture/abs.md",
  "title": "ABS Architecture Overview",
  "sections": [
    {
      "heading": "1. Introduction",
      "level": 1,
      "content": "ABS is ...",
      "subsections": []
    }
  ],
  "metadata": {
    "source": "docs"
  }
}
```

---

### 3.4 MCP JSON normalization

**Input example:**

```json
{
  "file_path": "services/onboarding/handler.py",
  "summary": "Handles customer onboarding workflow...",
  "component": "backend",
  "domain": "onboarding",
  "flows": ["customer_onboarding_v1"],
  "dependencies": ["customer-service", "billing-service"]
}
```

**Steps:**

1. Validate required fields (`file_path`, `summary`).
2. Map to `DocumentModel`:

```json
{
  "id": "mcp-services/onboarding/handler.py",
  "path": "services/onboarding/handler.py",
  "title": "Onboarding Handler (code)",
  "sections": [
    {
      "heading": "Summary",
      "level": 1,
      "content": "Handles customer onboarding workflow...",
      "subsections": []
    }
  ],
  "metadata": {
    "component": "backend",
    "domain": "onboarding",
    "flows": ["customer_onboarding_v1"],
    "dependencies": ["customer-service", "billing-service"],
    "source": "mcp"
  }
}
```

---

## 4. Chunking & metadata enrichment

Chunking turns `DocumentModel` into **retrieval units**; metadata enrichment attaches rich context.

---

### 4.1 Chunking activity diagram

```mermaid
flowchart TD
    A[Start Chunking] --> B[Iterate Document Sections]
    B --> C[Start New Chunk]
    C --> D[Append Paragraphs]
    D --> E{Exceeds Token Limit?}
    E -->|No| D
    E -->|Yes| F[Finalize Chunk]
    F --> G[Start Next Chunk]
    G --> H{More Sections?}
    H -->|Yes| B
    H -->|No| I[All Chunks Ready]
    I --> J[Metadata Enrichment]
    J --> K[End Chunking]
```

---

### 4.2 Chunking sequence diagram

```mermaid
sequenceDiagram
    participant MCP as MCP
    participant Chunker as Chunking Engine

    MCP->>Chunker: chunk(DocumentModel)
    Chunker->>Chunker: iterate sections
    Chunker->>Chunker: build chunks within token limits
    Chunker-->>MCP: Chunk[]
```

---

### 4.3 Chunking rules

- Target size: **300–500 tokens**.
- Do **not** split:
  - headings from their content  
  - a single ordered list of steps  
  - code blocks
- Prefer:
  - grouping related paragraphs  
  - keeping a flow description in as few chunks as possible.

**Chunk structure:**

```json
{
  "chunk_id": "doc-abs-architecture#1",
  "doc_id": "doc-abs-architecture",
  "content": "Section text...",
  "metadata": {
    "title": "ABS Architecture Overview",
    "path": "/docs/architecture/abs.md",
    "source": "docs"
  }
}
```

---

### 4.4 Metadata enrichment activity diagram

```mermaid
flowchart TD
    A[Start Metadata Enrichment] --> B[Infer From Path]
    B --> C[Infer From Headings]
    C --> D[Merge MCP Metadata]
    D --> E[Apply Folder/Domain Rules]
    E --> F[Finalize Chunk Metadata]
    F --> G[End Metadata Enrichment]
```

---

### 4.5 Metadata enrichment sequence diagram

```mermaid
sequenceDiagram
    participant MCP as MCP
    participant Enricher as Metadata Enricher

    MCP->>Enricher: enrichMetadata(Chunk[])
    Enricher->>Enricher: infer service/domain from path
    Enricher->>Enricher: infer flow from headings
    Enricher->>Enricher: merge MCP metadata
    Enricher-->>MCP: Chunk[] with metadata
```

---

### 4.6 Metadata enrichment logic

For each chunk:

1. From `path`:
   - `/services/onboarding/` → `service: onboarding-service`, `domain: onboarding`
2. From headings:
   - “Onboarding Flow” → `flow: customer_onboarding_v1`
3. From `DocumentModel.metadata` (MCP):
   - `component`, `domain`, `flows`, `dependencies`
4. From folder rules:
   - `/docs/billing/` → `domain: billing`

Resulting metadata example:

```json
{
  "service": "onboarding-service",
  "domain": "onboarding",
  "flow": "customer_onboarding_v1",
  "component": "backend",
  "source": "mcp",
  "version": "2025-03-20T10:15:00Z"
}
```

---

## 5. Embedding & indexing

This stage turns chunks into vectors and writes them to the indexes. KB RAG currently uses SQL Server 2022 as the storage engine for both vector and keyword indexes. Because SQL Server 2022 does not include native VECTOR support, embeddings are stored using:

- custom vector tables (e.g., VARBINARY(MAX))
- cosine similarity implemented via external libraries or SQL CLR
- SQL Server full‑text indexing for keyword/BM25‑style search

The ingestion design is forward‑compatible with SQL Server 2025+, which will introduce:

- native VECTOR data type
- built‑in vector indexes
- optimized similarity search

No ingestion logic will need to change when upgrading — only the storage layer.

---

### 5.1 Embedding activity diagram

```mermaid
flowchart TD
    A[Start Embedding] --> B[Iterate Chunks]
    B --> C[Build Embedding Input String]
    C --> D[Call Embedding Model]
    D --> E[Receive Vector]
    E --> F[Attach Vector to Chunk]
    F --> G{More Chunks?}
    G -->|Yes| B
    G -->|No| H[End Embedding]
```

In addition to driving ingestion, MCP also acts as the primary metadata provider for code‑derived content. During ingestion, MCP enriches document models with structured metadata such as component classification, flow participation, and dependencies, ensuring that the KB RAG index remains aligned with the actual ABS codebase.

---

### 5.2 Embedding sequence diagram

```mermaid
sequenceDiagram
    participant MCP as MCP
    participant Embed as Embedding Service

    MCP->>Embed: embed(text)
    Embed-->>MCP: vector[]
```

---

### 5.3 Embedding input

For each chunk:

```text
"{title}\n\n{content}\n\n[service={service}, domain={domain}, flow={flow}]"
```

The embedding model returns a vector (e.g. 768‑dimensional).

---

### 5.4 Indexing activity diagram

```mermaid
flowchart TD
    A[Start Indexing] --> B[Write to Vector Index]
    B --> C[Write to Keyword Index]
    C --> D[Update Ingestion State]
    D --> E[End Indexing]
```

---

### 5.5 Indexing sequence diagram

```mermaid
sequenceDiagram
    participant KBRAG as KB RAG Ingestion API
    participant VecIdx as Vector Index
    participant KWIdx as Keyword Index
    participant State as Ingestion State Store

    KBRAG->>VecIdx: upsert(chunk_id, vector, metadata)
    VecIdx-->>KBRAG: ack
    KBRAG->>KWIdx: indexText(chunk_id, content, metadata)
    KWIdx-->>KBRAG: ack
    KBRAG->>State: update(path, hash, timestamp)
    State-->>KBRAG: ack
```

---

### 5.6 Stored records

**Vector index record:**

```json
{
  "id": "chunk-123",
  "vector": [0.012, -0.034, ...],
  "metadata": {
    "service": "onboarding-service",
    "domain": "onboarding",
    "flow": "customer_onboarding_v1",
    "source": "docs",
    "version": "2025-03-20T10:15:00Z"
  }
}
```

**Keyword index record:**

- `chunk_id`
- `content` (tokenized)
- selected metadata fields

**Ingestion state record:**

```json
{
  "path": "/docs/architecture/abs.md",
  "last_hash": "abc123",
  "last_ingested_at": "2025-03-20T10:15:00Z"
}
```

---

## 6. Summary

This ingestion design:

- uses a **ContentSource abstraction** so MCP is location‑agnostic  
- defines **clear stages**: discovery, normalize/parse, chunking, metadata enrichment, embedding, indexing  
- provides **activity and sequence diagrams** for each stage  
- specifies **data structures and algorithms** that are implementation‑ready  

This ingestion pipeline produces the metadata‑rich chunks that power the Retrieval and Augmentation (RA) layer of KB RAG; downstream systems such as Hermes perform the Generation (G) step.

---