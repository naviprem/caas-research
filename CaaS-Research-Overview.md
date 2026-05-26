---
session_id: "CC-20260523-3599pe"
title: "Context-as-a-Service for Enterprise Knowledge Management — Research Overview"
date: 2026-05-23
type: artifact
tags:
  - CaaS
  - enterprise-ai
  - knowledge-management
  - RAG
  - MCP
status: in-progress
---

# Context-as-a-Service (CaaS) for Large Enterprises

> Research compiled: 2026-05-23

---

## 1. Managing Institutional Knowledge Centrally

### Knowledge Layers

| Layer                       | Examples                                                 |
| --------------------------- | -------------------------------------------------------- |
| **Architectural decisions** | ADRs, system design docs, tech radar                     |
| **Domain knowledge**        | Business rules, data dictionaries, domain glossaries     |
| **Process knowledge**       | Runbooks, incident playbooks, deployment procedures      |
| **Tribal knowledge**        | Team conventions, implicit standards, historical context |
| **Codebase knowledge**      | API contracts, module ownership, deprecated patterns     |
| **People/org knowledge**    | Team topologies, escalation paths, SME directory         |

### Central Management Principles

A central knowledge system must be:

- **Authoritative** — single source of truth per domain, with clear ownership
- **Living** — continuously updated, not static docs that rot
- **Discoverable** — indexed and searchable across teams
- **Trustworthy** — versioned, with change history and review workflows
- **Federated governance** — centrally governed, but locally authored

---

## 2. Vertical & Horizontal Department Knowledge Curation

### Federated Knowledge Architecture (Hub-and-Spoke)

```
                    ┌─────────────────────────┐
                    │   Central Knowledge Hub  │
                    │  (Governed, Indexed,     │
                    │   Semantically Unified)  │
                    └──────────┬──────────────┘
                               │
          ┌────────────────────┼────────────────────┐
          │                    │                    │
   ┌──────▼──────┐      ┌──────▼──────┐      ┌──────▼──────┐
   │  Engineering │      │   Finance   │      │  Product    │
   │  Knowledge  │      │  Knowledge  │      │  Knowledge  │
   │  Namespace  │      │  Namespace  │      │  Namespace  │
   └──────┬──────┘      └─────────────┘      └─────────────┘
          │
   ┌──────┴──────────────────────────┐
   │  Team-level sub-namespaces      │
   │  (Platform, Backend, Frontend,  │
   │   Data, Security, SRE...)       │
   └─────────────────────────────────┘
```

### Integration Workflow per Department

Each department/team:
1. Authors content in their own tools (Confluence, Notion, GitHub wikis, Jira, code comments)
2. Runs a **sync agent** (crawler/exporter) that normalizes content to a canonical schema
3. Pushes normalized artifacts to the central hub via API or PR-based ingestion pipeline
4. Tags content with: `domain`, `team`, `audience`, `sensitivity`, `freshness_ttl`

### Governance Model

- **Domain owners** approve what gets promoted to the hub
- **Central team** owns the schema, taxonomy, and quality standards
- **Automated checks** flag stale content (docs not updated in 90 days, broken links to deprecated APIs)

---

## 3. Storage Format, Structure & Maintenance

### Three Complementary Stores

#### A. Vector Store (Semantic Search & RAG)
- **Purpose**: Similarity search, context retrieval for AI agents
- **Content**: Chunked, embedded representations of all knowledge
- **Tools**: `pgvector`, `Weaviate`, `Pinecone`, `Chroma`, `Qdrant`
- **Chunk strategy**: Semantic chunking (not fixed-size), preserve document hierarchy

#### B. Graph Store (Relational Knowledge)
- **Purpose**: "What depends on what", ownership graphs, entity relationships
- **Tools**: `Neo4j`, `Amazon Neptune`, `Memgraph`
- **Nodes**: Team, Service, API, Concept, Person, Incident, Decision
- **Edges**: `owns`, `depends_on`, `supersedes`, `authored_by`, `relates_to`

#### C. Document Store (Raw Source of Truth)
- **Purpose**: Canonical, versioned, human-readable knowledge artifacts
- **Tools**: Git-backed (GitHub/GitLab) + metadata index (Elasticsearch/OpenSearch)
- **Format**: Markdown + YAML frontmatter

### Canonical Document Schema

```yaml
---
id: "kb-eng-arch-001"
title: "Event-Driven Architecture Standards"
domain: engineering
subdomain: architecture
team: platform
type: standard          # standard | runbook | adr | glossary | guide | faq
status: active          # active | deprecated | draft | review
sensitivity: internal   # public | internal | confidential | restricted
owner: "@platform-team"
created: 2025-01-15
updated: 2026-03-10
freshness_ttl: 180      # days before flagged for review
tags: [events, kafka, async, messaging]
audience: [developer, architect]
sources:
  - confluence://engineering/arch/eda
  - github://org/platform-docs/eda-standards.md
embedding_model: text-embedding-3-large
version: "2.1"
---

# Content body in Markdown
```

### Maintenance Automation

- **Staleness detection**: Cron jobs flag docs past `freshness_ttl`
- **Change propagation**: When a service's API changes, linked docs are auto-flagged
- **Duplicate detection**: Embedding similarity checks identify redundant content
- **Usage analytics**: Track which chunks are retrieved most/least — prune low-signal content

---

## 4. Bundling & Distribution for Token-Optimized Agent Access

### Retrieval Pipeline

```
Employee Agent Query
        │
        ▼
┌───────────────────┐
│  Query Classifier  │  → determines: domain, intent, persona, sensitivity
└────────┬──────────┘
         │
         ▼
┌───────────────────┐
│  Retrieval Layer  │  → hybrid search (semantic + keyword + graph traversal)
│  (CaaS API)       │
└────────┬──────────┘
         │
         ▼
┌───────────────────┐
│  Re-ranking &     │  → cross-encoder reranking, MMR diversity
│  Filtering        │
└────────┬──────────┘
         │
         ▼
┌───────────────────┐
│  Context Packing  │  → compression, summarization, deduplication
└────────┬──────────┘
         │
         ▼
┌───────────────────┐
│  Context Bundle   │  → structured JSON with citations
└───────────────────┘
```

### Distribution Models

#### Option A: MCP Server (Recommended for 2025+)
- Expose CaaS as an **MCP server** — local or remote
- Agent frameworks (Claude Desktop, Cursor, VS Code Copilot) connect via MCP
- Returns context chunks on-demand, cited with source metadata

```
[Developer Laptop]
  └── Claude / Cursor / Copilot
        └── MCP Client
              └──(network)──► CaaS MCP Server
                                └── Vector DB + Graph DB + Doc Store
```

#### Option B: RAG Middleware Sidecar
- Local sidecar intercepts agent API calls
- Enriches the system prompt with retrieved context before forwarding to LLM
- Transparent to the developer

#### Option C: Context Proxy (API Gateway Pattern)
- All LLM calls route through a **context-aware proxy**
- Proxy enriches requests with relevant knowledge before forwarding
- Enables centralized logging, cost control, and context auditing

### Token Optimization Techniques

| Technique | How it works | Token savings |
|---|---|---|
| **Semantic chunking** | Split at concept boundaries, not fixed tokens | 20-40% |
| **Late chunking** | Embed full doc, retrieve at chunk level | Better recall, same tokens |
| **Contextual compression** | LLM-compress retrieved chunks to key sentences | 50-70% |
| **Hierarchical retrieval** | Fetch summary first, drill down only if needed | 30-60% |
| **Persona filtering** | Only retrieve chunks tagged for the user's role | 40-60% |
| **Caching** | Cache frequent query to context bundles (Redis/Valkey) | High for repeated patterns |
| **Delta context** | Track what context was already provided in session | Prevents re-injection |

### Context Bundle Wire Format

```json
{
  "query_id": "q-20260523-abc123",
  "persona": "developer",
  "retrieved_at": "2026-05-23T10:30:00Z",
  "total_tokens": 1847,
  "chunks": [
    {
      "id": "kb-eng-arch-001#section-2",
      "title": "Event-Driven Architecture Standards - Kafka Configuration",
      "content": "..compressed/relevant excerpt..",
      "score": 0.94,
      "source_url": "https://wiki.corp/arch/eda",
      "team": "platform",
      "freshness": "2026-03-10",
      "tokens": 312
    }
  ],
  "graph_context": {
    "related_services": ["order-service", "inventory-service"],
    "owners": ["@platform-team"],
    "related_decisions": ["ADR-042", "ADR-055"]
  }
}
```

---

## 5. Transparent Context Injection into Employee-Agent Conversations

### Three Injection Layers

#### Layer 1: System Prompt Injection (Persistent Context)
Injected at session start:

```
[System Prompt Prefix — injected by CaaS]
You are assisting a backend developer on the Payments team at Acme Corp.
Relevant context:
- Tech stack: Java 21, Spring Boot 3, Kafka, PostgreSQL
- Active project: payments-v3-migration (due 2026-Q2)
- Coding standards: [compressed excerpt from kb-eng-standards-java]
- Team conventions: [compressed excerpt from kb-payments-team-conventions]
```

#### Layer 2: Dynamic Context Injection (Per-Turn RAG)
On each user turn, prepend a context block:

```xml
<context source="CaaS" freshness="2026-03-10">
  <chunk id="kb-payments-api-002" relevance="0.91">
    The payments API uses idempotency keys (header: X-Idempotency-Key).
    Keys expire after 24h. See: wiki.corp/payments/api-contracts
  </chunk>
  <chunk id="kb-eng-patterns-retry" relevance="0.87">
    Retry policy: exponential backoff, max 3 attempts, jitter 200ms.
    Defined in: platform/retry-policy.yaml
  </chunk>
</context>

[Original user message]
How should I handle duplicate payment submissions?
```

#### Layer 3: Proactive Context Push (Agentic Mode)
- Agent opens a file -> push ownership, related ADRs, known issues
- Agent writes code touching a service -> push that service's API contract
- Agent is in a specific repo -> push team conventions for that codebase

### Transparency Mechanisms

| Mechanism | Purpose |
|---|---|
| **Citation anchors** | Every injected chunk cites its source |
| **Context manifest** | Agent surfaces which knowledge sources it used |
| **Freshness warnings** | Agent flags if context is stale (past `freshness_ttl`) |
| **Audit log** | Every context injection is logged centrally for compliance |
| **User override** | Developer can say "ignore org standards for this" — logged |

---

## 6. Full Reference Architecture

```
┌─────────────────────────────────────────────────────────────┐
│                    ENTERPRISE KNOWLEDGE PLANE                │
│                                                             │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐     │
│  │  Confluence  │  │ GitHub Wikis │  │  Jira/Linear │     │
│  │  Notion      │  │ Code Comments│  │  ADR repos   │     │
│  └──────┬───────┘  └──────┬───────┘  └──────┬───────┘     │
│         └─────────────────┼──────────────────┘             │
│                           ▼                                 │
│              ┌────────────────────────┐                    │
│              │   Ingestion Pipeline   │                    │
│              │ (normalize → embed →   │                    │
│              │  classify → index)     │                    │
│              └────────────┬───────────┘                    │
│                           ▼                                 │
│  ┌─────────────┐  ┌──────────────┐  ┌─────────────────┐   │
│  │ Vector Store│  │ Graph Store  │  │  Document Store  │  │
│  │ (Weaviate / │  │  (Neo4j)     │  │  (Git + OpenSrch)│  │
│  │  pgvector)  │  │              │  │                  │   │
│  └──────┬──────┘  └──────┬───────┘  └────────┬─────────┘  │
│         └────────────────┼───────────────────┘             │
│                          ▼                                  │
│              ┌────────────────────────┐                    │
│              │   CaaS API / MCP Server│                    │
│              │  (retrieval, ranking,  │                    │
│              │   compression, auth)   │                    │
│              └────────────┬───────────┘                    │
└───────────────────────────┼─────────────────────────────────┘
                            │  (HTTPS / MCP protocol)
          ┌─────────────────┼──────────────────────┐
          │                 │                       │
   ┌──────▼──────┐   ┌──────▼──────┐        ┌──────▼──────┐
   │  Developer  │   │  Analyst    │        │  SRE Laptop  │
   │  Laptop     │   │  Laptop     │        │              │
   │  Claude/    │   │  Claude/    │        │  Claude/     │
   │  Cursor     │   │  Copilot    │        │  Shell Agent │
   └─────────────┘   └─────────────┘        └─────────────┘
```

---

## 7. Technology Stack Reference

| Layer | Options | Recommended |
|---|---|---|
| **Embedding** | OpenAI text-embedding-3-large, Cohere, BGE | OpenAI or Cohere |
| **Vector DB** | Pinecone, Weaviate, pgvector, Qdrant | pgvector (Postgres) or Weaviate |
| **Graph DB** | Neo4j, Neptune, Memgraph | Neo4j |
| **Document Store** | Git + Elasticsearch, Notion API, Confluence API | Git-backed Markdown + OpenSearch |
| **Reranking** | Cohere Rerank, cross-encoders (BGE) | Cohere Rerank API |
| **Agent Protocol** | MCP, OpenAI tool calling, LangChain | MCP |
| **Caching** | Redis, Valkey | Redis/Valkey |
| **Auth** | OIDC + RBAC (Okta, Azure AD) | Existing enterprise IdP |
| **Orchestration** | LangChain, LlamaIndex, custom | LlamaIndex for RAG pipelines |

---

## 8. Open Challenges

1. **Knowledge freshness at scale** — automated freshness signals are hard; consider "knowledge half-life" by content type
2. **Sensitivity & access control** — context injection must respect user clearance level; retrieval must be RBAC-aware
3. **Hallucination from stale context** — injecting outdated knowledge is worse than no injection; freshness scoring is critical
4. **Multi-modal knowledge** — diagrams, architecture images, video walkthroughs don't embed well; need separate pipelines
5. **Cold start** — bootstrapping requires significant curation effort; start with onboarding docs, runbooks, ADRs
6. **Developer trust** — if agents give wrong answers citing org knowledge, trust erodes fast; needs feedback loops and correction mechanisms


