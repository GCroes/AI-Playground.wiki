# Modern AI Architecture for Enterprise: MCP → RAG → Hermes  
*A narrative evolution of ABS’s AI platform and its modern adaptation*

---

## Introduction

Enterprises are undergoing a profound shift: AI is no longer a “feature” but an **operational layer** that connects systems, accelerates decision‑making, and augments human expertise.

ABS is no exception. With a codebase exceeding 1.5 million lines and limited documentation, developers often spend significant time rediscovering system behavior, tracing flows, and reconstructing intent from code alone. This slows down stabilization efforts and delays the delivery of new features — features that are essential for onboarding new customers and maintaining competitive momentum.

To begin addressing this challenge, MCP is introduced as the first step toward grounded understanding. MCP provides a structured way to expose workspace‑level knowledge and internal tools, giving developers a more accessible entry point into the system’s complexity.

But as the platform and its needs evolved, it became clear that MCP alone was not enough. The enterprise required:

- A shared, authoritative knowledge base  
- Historical intelligence for troubleshooting  
- Consistent grounding across teams  
- Workflow orchestration rather than ad‑hoc processes  
- AI agents that reason, not just retrieve  

This document explains how that initial MCP foundation is being expanded into a modern, service‑oriented AI architecture designed to help us understand ABS more deeply, document it effectively, and make that knowledge accessible to all stakeholders:

- A thin, stable **MCP layer**  
- A shared, enterprise‑grade **RAG service**  
- A workflow‑orchestrated **Hermes troubleshooting agent**  

The goal is to provide a clear, accessible explanation for all stakeholders regardless of their technical depth, while also serving as a persuasive blueprint for the future of AI inside the enterprise.

---

## Why This Architecture Exists  
### The Evolution: From Tools to Intelligence

As an enterprise, and especially as a development organization, we face a fundamental challenge: fixing bugs takes significant time. Our codebase is large, and we lack a centralized knowledge base to provide context, architectural understanding, and flow visibility. As a result, developers must manually rediscover system behavior, trace logic across services, and reconstruct intent from code alone. This slows down stabilization efforts and delays the completion of new features, which are essential for onboarding new customers and maintaining competitive momentum.

MCP is being introduced as the first step toward addressing this gap.  
**It provides a structured way to expose grounded, workspace‑level knowledge to developers and begin building a foundation of shared understanding.**  
The team is still adopting it, but it marks the beginning of a shift: from relying on tribal knowledge to creating a more accessible, contextualized development environment.

However, MCP alone cannot address the full scope of the challenge. To truly understand ABS, document it effectively, and make that knowledge accessible across teams, we need more than local retrieval. We need:

- Shared, enterprise‑wide knowledge  
- Functional workflows for product owners  
- Consistent grounding across stakeholders  
- Historical intelligence for troubleshooting  
- AI agents that can orchestrate, not just retrieve  

This points toward a natural evolution, not something completed, but something we are actively designing toward:

**MCP → RAG → Hermes**

Each layer adds new capability: grounded access to tools, shared knowledge, historical intelligence, and workflow‑level reasoning. Together, they form the basis of a modern, service‑oriented AI architecture that helps us understand ABS more deeply and share that understanding across the enterprise.

---

# The Modern Architecture  
*A modular, service‑oriented AI platform designed for scale*

Below is the high‑level architecture that emerged from this evolution.


           ┌──────────────────────────────┐         ┌──────────────────────────────┐
           │   Product Owner UI / Portal  |         │      Developer / Portal      |
           └───────────────┬──────────────┘         └───────────────┬──────────────┘
                           |                                        | 
    ┌──────────────────────┴───────────────────┬────────────────────┘     
    |                                          |
    |                                          │
    |                                          ▼
    |                                ┌──────────────────┐
    |                                │   Hermes Agent   │
    |                                │ (AI Framework)   │
    |                                └─────────┬────────┘
    |                                          │
    |         ┌──────────────────────────────────────────┬──────────────────────┐
    |         │                                          |                      │
    ▼         ▼                                          ▼                      ▼
┌──────────────────┐  ┌──────────────────────┐  ┌──────────────────┐  ┌──────────────────────┐                    
│  KB RAG Service  │  │    Incident RAG      │  │      Jira        │  │   GitHub (CI/Tests)  │
│ (Hybrid Search)  │  │ (Cases/Fingerprints) │  └──────────────────┘  └──────────────────────┘
└──────────────────┘  └──────────────────────┘                              
       ▲                                 ▲                                      
       │                                 │                                       
       └───────────────┬─────────────────┘                          
                       │                                            
                       ▼                                                              
              ┌──────────────────┐                                         
              │    MCP Server    │                                         
              │  (Thin Adapter)  │                                         
              └─────────┬────────┘
                        ├────────────────────────────────┐
                        |                                |
                        ▼                                ▼
              ┌──────────────────────────┐   ┌──────────────────────────┐ 
              │   VS / VS Code (Dev UI)  │   │  Local Folder / Context  │
              └──────────────────────────┘   └──────────────────────────┘

┴
---

# Layer 1: The MCP Server  
### A thin, stable integration layer

The **Model Context Protocol (MCP)** is the bridge between developers and the enterprise AI ecosystem.  
But in this architecture, MCP is intentionally **thin**:

- No embeddings  
- No workflows  
- No business logic  
- No troubleshooting logic  
- No data processing  

Instead, MCP acts as a **clean adapter** that exposes tools to VS/VS Code and forwards requests to backend services.

### Why this matters  
A thin MCP ensures:

- Stability  
- Maintainability  
- Replaceability  
- Minimal cognitive load for developers  
- No duplication of logic across tools  

It becomes the “USB port” of the enterprise AI ecosystem.

---

# Layer 2: The RAG Service  
### The shared grounding layer for the entire enterprise

The **Retrieval-Augmented Generation (RAG) Service** is the backbone of the platform.  
It provides:

- Hybrid search (semantic + keyword)  
- Chunking and embeddings  
- Metadata filtering  
- Evidence pack generation  
- A consistent grounding layer for all personas  

### Why a separate RAG service?

Because grounding must be:

- **Centralized** (one source of truth)  
- **Reusable** (MCP, Hermes, UIs all use it)  
- **Replaceable** (swap vector DBs or models without touching MCP)  
- **Scalable** (independent compute and storage)  

This is the enterprise‑grade way to do RAG and provides the enterprise‑wide knowledge base. It provides system context, authoritative architectural grounding, and a single source of truth that empowers every stakeholder to make faster, more informed decisions.

### Why This Matters  
The KB RAG becomes the connective tissue of the enterprise. By centralizing knowledge into a single, searchable, and consistently structured service, it eliminates fragmentation and reduces the cognitive load on every team. Instead of hunting through documentation folders, outdated wikis, or tribal knowledge, stakeholders can rely on a unified source of truth that is always up to date and universally accessible.

This shared grounding layer accelerates onboarding, improves decision‑making, and ensures that AI agents, developers, and product owners all operate from the same factual foundation. It transforms scattered information into an operational asset — one that scales with the organization and strengthens every workflow built on top of it.

---

# Layer 3: The Incident RAG  
### A specialized index for troubleshooting intelligence

Troubleshooting requires a different kind of retrieval:

- Stack traces  
- Error payloads  
- Fingerprints  
- Prior incidents  
- Linked fixes  
- Build failures  

This data behaves differently from documentation or code, so it lives in its own **Incident RAG**.

Hermes uses this to find precedent cases and accelerate root‑cause analysis.

Developers can also query it directly through Hermes. This reduces repetitive issue‑resolution work by surfacing similar incidents, known fixes, and historical context that would otherwise need to be rediscovered manually.

### Why This Matters  
The Incident RAG transforms operational history into a strategic asset. By indexing fingerprints, stack traces, prior incidents, and linked fixes, it eliminates the repetitive, low‑value investigative work that slows developers down. Instead of rediscovering the same root causes or manually searching through logs, teams can instantly surface precedent cases and proven resolutions.

This accelerates troubleshooting, reduces mean‑time‑to‑resolution, and ensures that knowledge gained from past failures is never lost. It also creates a feedback loop: every resolved incident strengthens the system’s ability to diagnose the next one. As a result, developers spend less time firefighting and more time building, while the organization benefits from a continuously improving operational memory.

---

# Layer 4: The Hermes Agent  
### The workflow‑orchestrated troubleshooting brain

Hermes is the **AI troubleshooting agent** that connects everything:

- RAG  
- Incident RAG  
- GitHub  
- Jira  
- Developer fingerprints  
- Product owner workflows  

Hermes is orchestrated by **Microsoft’s AI Agent Framework**, meaning:

- No heavy programming  
- No custom orchestration logic  
- Hermes simply calls tools based on workflow results  
- The framework handles the sequencing and decision‑making  

### What Hermes does

1. Receives a fingerprint or failure  
2. Normalizes it  
3. Queries RAG + Incident RAG  
4. Finds similar incidents  
5. Retrieves linked fixes  
6. Suggests next steps  
7. Creates or updates Jira tickets  
8. Links GitHub failures  
9. Provides a structured summary to developers or product owners  

Hermes becomes the **central troubleshooting intelligence** of the enterprise.

### How Hermes Accesses Code  
Hermes relies on a dual‑source grounding model: **KB RAG for conceptual knowledge** and **MCP for full code access**. This separation is intentional and foundational to the architecture.

The KB RAG provides Hermes with:

- summaries of modules and functions  
- flow participation  
- dependencies  
- architectural context  
- historical troubleshooting knowledge  

However, Hermes does **not** retrieve raw code from the KB RAG.  
Instead, Hermes retrieves full function bodies, file contents, and line‑level context directly from **MCP**.

```mermaid
sequenceDiagram
    participant User as User
    participant Hermes as Hermes Agent
    participant RAG as KB RAG
    participant MCP as MCP
    participant Code as Code Access (MCP Tool)
    participant Model as LLM Model

    alt User interacts with Hermes UI
        User->>Hermes: User question

        %% Step 1: Always retrieve hybrid RAG evidence
        Hermes->>RAG: Query KB RAG (hybrid retrieval)
        RAG-->>Hermes: Evidence pack (semantic + keyword + metadata)

        %% Step 2: Hermes decides if code is needed
        Hermes->>Hermes: Evaluate evidence pack
        alt Code required
            Hermes->>MCP: Request code from Code Access
            MCP->>Code: Retrieve function body / file / AST
            Code-->>MCP: Raw code
            MCP-->>Hermes: Code content
        end

        %% Step 3: Final reasoning
        Hermes->>Model: Provide question + evidence + optional code
        Model-->>Hermes: Final reasoning output
        Hermes-->>User: Final answer

    else User interacts through VS Code (MCP)
        User->>MCP: Coding question

        MCP->>RAG: Query KB RAG (hybrid retrieval)
        RAG-->>MCP: Evidence pack

        MCP->>Code: Retrieve function body / file / AST
        Code-->>MCP: Raw code

        MCP-->>User: Evidence pack + Code
    end
```

### Why this separation exists  
- KB RAG is optimized for semantic retrieval and architectural understanding.  
- MCP is optimized for precise, deterministic access to the codebase.  
- Embedding raw code would degrade retrieval quality and pollute the knowledge index.  
- MCP can evolve into a server‑side service capable of reading large files and performing AST‑level analysis.

### How this works in practice  
When Hermes investigates an issue:

1. **KB RAG** provides the conceptual understanding:  
   - what the function does  
   - which flow it belongs to  
   - which services it interacts with  
   - known incidents or patterns  

2. **MCP** provides the implementation details:  
   - the full function body  
   - surrounding file context  
   - call graph information  
   - code search results  

Together, these two layers give Hermes the ability to reason about both **intent** and **implementation**, enabling deep troubleshooting and future automated remediation.

### Why This Matters  
Hermes elevates the entire platform from a collection of tools to an intelligent, coordinated system. By orchestrating workflows across MCP, KB RAG, Incident RAG, GitHub, and Jira, it removes the friction that typically slows down troubleshooting and decision‑making. Instead of relying on manual steps, tribal knowledge, or ad‑hoc processes, Hermes provides a consistent, repeatable, and scalable way to investigate issues and guide stakeholders.

It ensures that every action is grounded in enterprise knowledge, historical precedent, and real‑time context. This not only improves accuracy and reduces operational overhead, but also creates a unified experience across teams — enabling developers, product owners, and automated agents to collaborate through a shared, intelligent workflow layer.

---

## The Three‑Layer Grounding Model  
A modern enterprise AI system needs multiple layers of grounding, each serving a different purpose.  
In this architecture, the layers are cleanly separated and complementary:

### **MCP = “Local context + enterprise tools”**  
MCP provides real‑time access to the developer’s workspace and exposes enterprise tools through a thin, stable interface.  
It is ideal for:
- reading local FE/BE code  
- scanning documentation folders  
- accessing project structure  
- exposing internal utilities  
- providing developer‑specific context  

MCP is fast, personal, and workspace‑aware — something no centralized service can replicate.

### **RAG = “Shared enterprise knowledge”**  
The RAG service acts as the enterprise’s collective memory.  
It centralizes:
- architecture documentation  
- API references  
- design decisions  
- operational knowledge  
- historical troubleshooting data  

RAG ensures that all personas — developers, product owners, and agents — operate from the same source of truth.

### **Hermes = “Workflow intelligence”**  
Hermes is the orchestrated reasoning layer that turns information into action.  
It uses:
- RAG for grounding  
- Incident RAG for precedent search  
- MCP tools for workspace insights  
- GitHub and Jira for operational workflows  

Hermes is where troubleshooting, decision‑making, and automation converge.

Together, these three layers form a powerful and scalable enterprise AI stack:


---

# The Model Layer  
### Choosing the right model for the right job

The architecture is model‑agnostic.  
Different tasks may use different models:

- **Small models** for deterministic tool calling  
- **Medium models** for summarization and classification  
- **Large models** for reasoning and troubleshooting  
- **Specialized models** for embeddings  

This flexibility ensures:

- Cost efficiency  
- Performance  
- Accuracy  
- Future‑proofing  

The architecture does not lock the enterprise into any single model or vendor.

---

# The Integrated ABS Narrative  
### How ABS evolved into this architecture

Originally, ABS explored MCP as a way to expose internal tools to developers.  
But as the system grew, several needs emerged:

- Developers needed grounded search  
- Product owners needed functional workflows  
- Troubleshooting required historical intelligence  
- Build failures needed automated triage  
- Jira needed structured ticket creation  
- AI agents needed orchestration  

This led to the realization that:

> MCP should not be the brain — it should be the connector.

The intelligence belongs in **RAG** and **Hermes**, not in MCP.

This shift represents the **modern adaptation of AI within enterprises**:  
moving from tool exposure to **intelligent, orchestrated workflows**.

---

# Appendix: Elevator‑Pitch Summary  
### *The entire architecture in 10 sentences*

ABS has evolved into a modern, modular AI platform built for enterprise scale.  
MCP acts as a thin, stable adapter that exposes tools to developers without hosting logic.  
A centralized RAG service provides consistent grounding for all personas and systems.  
A separate Incident RAG powers similarity search for troubleshooting and historical intelligence.  
Hermes, orchestrated by Microsoft’s AI Agent Framework, becomes the enterprise troubleshooting brain.  
It connects to RAG, Incident RAG, GitHub, and Jira to automate investigation and ticketing.  
Developers can submit fingerprints and retrieve precedent cases directly through Hermes.  
Product owners use Hermes for functional workflows and incident summaries.  
The architecture is model‑agnostic, scalable, and future‑proof.  
This is the modern enterprise AI stack: **MCP → RAG → Hermes**, working together as one intelligent system.

---