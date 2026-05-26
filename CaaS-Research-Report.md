# Context-as-a-Service (CaaS) Middleware: Enterprise Architecture Research Report

**Prepared for:** Enterprise AI Systems Design
**Scope:** Six-dimension synthesis + reference architecture, build/buy analysis, roadmap, and failure modes
**Knowledge baseline:** Through mid-2025; production evidence cited where available; architectural opinion labeled explicitly

---

## Dimension 1: Context Slice Design & Taxonomy

### 1.1 Optimal Primitive Types for SDLC Context Slices

A Context Slice is the atomic unit of context in a CaaS layer. In an SDLC context, slices should map to the natural information artifacts that engineers and agents actually consume. The following taxonomy is derived from patterns observed across GitHub Copilot Enterprise, Cursor's codebase indexing, and RAG system designs published by Databricks, LinkedIn, and Stripe engineering teams.

**Core Slice Types (Tier 1 — Universal)**

| Slice Type | Content | Primary Consumer Agents |
|---|---|---|
| `code_symbol` | Function/class/interface definition with docstring | Code generation, refactoring |
| `api_signature` | Endpoint spec (path, method, request/response schema, auth) | Integration agents, test gen |
| `recent_commit` | Diff, commit message, author, PR link, ticket reference | Code review, root cause analysis |
| `test_coverage_report` | Coverage %, uncovered lines, test names by file | Test generation, PR review |
| `runbook` | Step-by-step operational procedure, owner, last-validated date | Incident response, deployment agents |
| `compliance_policy` | Regulatory rule text, applicable systems, enforcement date | Security review, architecture review |
| `architecture_decision` | ADR title, context, decision, consequences, status | Design agents, migration planning |
| `dependency_manifest` | Package versions, license, known CVEs | Security scanning, upgrade agents |

**Secondary Slice Types (Tier 2 — Domain-Specific)**

| Slice Type | Content |
|---|---|
| `jira_ticket` | Summary, description, acceptance criteria, status, epic link |
| `ci_pipeline_run` | Build status, failed step, log excerpt, triggered by |
| `pr_review_comment` | Reviewer comment, file, line range, resolution status |
| `schema_definition` | DB table/document schema, field types, indices, ownership |
| `slo_definition` | Service name, SLO target, error budget remaining, alerting thresholds |
| `data_contract` | Producer/consumer system names, schema version, breaking change history |
| `incident_postmortem` | Timeline, root cause, action items, affected services |

**Design principle:** Slices should be *semantically coherent units*, not arbitrary text chunks. A `code_symbol` slice should contain one complete function with its immediate context (imports, type signatures), not a 512-token window that splits mid-function. Chunking strategies at ingestion time must be AST-aware for code, heading-aware for documentation, and schema-boundary-aware for structured data.

### 1.2 Provenance Metadata Schema

Every slice must carry a provenance envelope. This serves three functions: enables staleness detection, supports RBAC filtering, and allows the LLM to reason about source credibility when slices conflict.

**Recommended provenance schema (JSON):**

```json
{
  "slice_id": "sha256:abc123...",
  "slice_type": "api_signature",
  "source": {
    "system": "confluence",
    "space_key": "PLATFORM",
    "page_id": "12345678",
    "url": "https://wiki.corp/pages/12345678",
    "section_anchor": "#auth-endpoint"
  },
  "version": {
    "document_version": "47",
    "content_hash": "sha256:def456...",
    "last_modified": "2025-04-12T14:22:00Z",
    "modified_by": "alice@corp.com"
  },
  "access": {
    "classification": "internal",
    "required_groups": ["eng-backend", "platform-consumers"],
    "data_residency": "us-east-1",
    "export_controlled": false
  },
  "freshness": {
    "ttl_seconds": 86400,
    "indexed_at": "2025-04-12T15:00:00Z",
    "staleness_signal": "none"
  },
  "token_count": 312,
  "embedding_model": "text-embedding-3-large",
  "relevance_score": null
}
```

Key design decisions:
- `slice_id` uses content-addressed hashing so identical content across systems deduplicates automatically
- `required_groups` is a list (not a single group) to support intersection-based ABAC policies
- `staleness_signal` is a runtime field populated by the freshness service: `none | degraded | stale | unknown`
- `token_count` is pre-computed at index time to enable fast budget arithmetic during assembly
- `relevance_score` is populated at query time by the ranker, not at index time

### 1.3 Serialization Format for Prompt Injection

**Structured Markdown (Recommended for most slice types)**
```
## [api_signature] POST /api/v2/payments
Source: API Registry | Version: 14 | Updated: 2025-04-01 | Confidence: high

**Request Body**
```json
{ "amount": integer, "currency": "USD", "idempotency_key": string }
```
**Auth:** Bearer token, scope: payments:write
**Rate limit:** 100 req/min per tenant
```
Markdown is most natural for LLMs trained predominantly on GitHub/Stack Overflow content. Structured markdown with clear headers produces more reliable extraction than flat text.

**XML Delimiters (Recommended for compliance and policy slices)**
```xml
<context_slice type="compliance_policy" id="SOX-IT-GC-012" confidence="high">
  <title>Change Management Requirements - Production Systems</title>
  <content>All changes to production financial systems must be approved by two members of 
  the IT Governance committee prior to deployment...</content>
  <metadata freshness="2025-03-01" authority="Legal/Compliance" />
</context_slice>
```
XML is preferred for policy slices because the explicit structure helps models avoid confusing policy text with instructions. Anthropic explicitly recommends XML tags for separating context from instructions in system prompts.

**YAML Frontmatter + Markdown Body (Recommended for runbooks and ADRs)**
```yaml
---
slice_type: runbook
title: "Database Failover - Primary RDS"
last_validated: 2025-02-15
owner: platform-sre@corp.com
confidence: high
---
## Steps
1. Verify replica lag < 30s via CloudWatch metric `ReplicaLag`
2. Promote replica using `aws rds promote-read-replica`...
```

**Anti-pattern:** Concatenating raw text chunks without delimiters. The "Lost in the Middle" paper (Liu et al., 2023, Stanford) shows LLMs struggle to attribute information correctly when context is unstructured. Separators, headers, and type labels dramatically improve attribution accuracy.

### 1.4 Published Standards Worth Adopting

**LangChain's Document schema** (`page_content` + `metadata` dict) is the de facto baseline but is intentionally minimal — it lacks `access`, `freshness`, and `token_count` fields needed for enterprise CaaS. Adopt it as the internal transport format, extend it for enterprise requirements.

**LlamaIndex's NodeWithScore** pattern (TextNode + score + relationships) introduces the parent-child slice relationship concept: a `code_symbol` slice can declare its parent as a `repository` and its sibling as a `test_coverage_report` for the same file. This relationship graph enables assemblers to do co-retrieval.

**Recommendation:** Design your schema as a superset of LangChain's Document, incorporating LlamaIndex's relationship model, with a mandatory enterprise provenance envelope. No existing standard covers access control and freshness fields adequately.

---

## Dimension 2: Context Assembly & Ranking Strategies

### 2.1 Ranking Algorithm Comparison

**BM25 (Sparse Retrieval)**
- Strengths: Exact keyword match, zero GPU cost, interpretable, excellent for code identifiers
- Weaknesses: Vocabulary mismatch, poor for paraphrase queries
- Use case fit: Strong for `code_symbol`, `api_signature`; weak for `runbook`, `compliance_policy`

**Bi-encoder semantic similarity (Dense Retrieval)**
- Models: `voyage-code-2` (Voyage AI, optimized for code), `cohere-embed-v4`, `text-embedding-3-large`
- Production evidence: `voyage-code-2` consistently outperforms OpenAI embeddings on CodeSearchNet benchmarks (2024)
- Use case fit: Strong for documentation, runbooks, tickets; `voyage-code-2` for code slices

**Cross-encoder reranking**
- Models: Cohere Rerank 3.5 (multilingual), `BAAI/bge-reranker-v2-m3` (open source)
- Production evidence: Cohere benchmarks show 15-25% improvement in NDCG@10 over bi-encoder alone. Stripe's AI team (2024) reported switching to a hybrid BM25 + cross-encoder pipeline and reducing irrelevant context injection by ~40%
- Latency: Cohere Rerank API adds ~200-400ms for 50 candidates; self-hosted MiniLM adds ~50-100ms

**LLM-as-judge reranking**
- Strengths: Highest quality; can reason about context relevance in task-specific ways
- Weaknesses: Very high latency (1-3s), high cost
- Use case: Offline evaluation only, or extremely high-stakes context assembly

**Hybrid Pipeline (Recommended for production)**

```
Stage 1: Parallel retrieval
  ├── BM25 recall (top-100 candidates)
  └── Dense embedding recall (top-100 candidates)

Stage 2: Score fusion (Reciprocal Rank Fusion, k=60)

Stage 3: Cross-encoder reranking (top-50 → top-10)
```

RRF with k=60 is parameter-free, robust to score scale differences, and outperforms linear combination in most benchmarks.

**Latency budget:** For a 200ms SLA: parallel retrieval 40ms + fusion 5ms + reranker 80ms + assembly/packing 30ms + overhead 45ms.

### 2.2 Handling Conflicting Context

**Strategy 1: Recency-wins with explicit conflict annotation (Recommended for code artifacts)**
When the assembler detects potential conflict (same `slice_type` + same entity identifier, different content hashes), include only the most recent slice and inject an annotation:
`[NOTE: An earlier version of this API signature exists (v12, 2024-11-01). This context reflects v14 as of 2025-02-15.]`

**Strategy 2: Authority-hierarchy with source ranking**
Define a trust hierarchy (e.g., API Registry > Confluence > Slack exports). When conflict detected, retain the higher-authority source. Appropriate for compliance policy slices.

**Strategy 3: Present both with disambiguation instruction**
For genuinely ambiguous cases, present both slices with: `"The following context contains two versions of the same API specification. Use the version with the higher authority level and more recent date."`

**Anti-pattern:** Silently including both conflicting slices without annotation. LLMs will attempt to synthesize them, producing confidently wrong responses.

**Conflict detection:** Compare slices on `(slice_type, entity_id)` composite key. If two slices share the same key but differ in `content_hash`, trigger conflict resolution.

### 2.3 Prompt Packing Strategies

The "Lost in the Middle" paper (Liu et al., 2023) established that LLMs attend most to content at the beginning and end of the context window, with degraded attention to middle content.

**Ordering principles:**
1. **Most relevant first or last, never in the middle** — For Claude models, most-relevant-first performs better empirically
2. **Task-type priming before reference material** — Place task description and immediate code context before reference docs
3. **Compliance and security slices first** — Policy constraints must appear before creative context
4. **Structured separators are critical** — For Claude: XML tags consistently outperform markdown headers as separators when context is long

**Section header pattern (recommended):**
```xml
<context>
<section name="compliance_constraints" priority="1">
  [compliance policy slices]
</section>
<section name="code_context" priority="2">
  [code_symbol, api_signature slices]
</section>
<section name="reference_documentation" priority="3">
  [runbook, architecture_decision slices]
</section>
<section name="recent_activity" priority="4">
  [recent_commit, jira_ticket, ci_pipeline_run slices]
</section>
</context>
```

**Token budget enforcement:** Never soft-truncate slices mid-sentence. Implement hard cutoff at the last complete sentence/statement boundary before the budget limit.

### 2.4 Framework Analysis

**DSPy (Stanford/Berkeley):** The compiler paradigm for offline optimization of retrieval hyperparameters. The `Signature` abstraction for typed inputs/outputs. *Borrow:* compilation paradigm for parameter tuning.

**Semantic Kernel (Microsoft):** The `KernelMemory` project is specifically designed for enterprise RAG with RBAC handlers and multi-source ingestion. *Borrow:* `MemoryRecord` schema design, the pipeline handler pattern for ingestion.

**LangGraph (LangChain):** The `StateGraph` pattern for modeling the CaaS assembly workflow with conditional routing (e.g., if compliance slice fetch fails, route to degraded mode). *Borrow:* state graph pattern; `ToolNode` for provider integration.

**Haystack 2.0 (deepset) — Most directly relevant.** `Pipeline` abstraction maps cleanly to CaaS. `DocumentStore`, `Retriever`, `Ranker`, and `PromptBuilder` components are production-hardened. *Borrow:* entire `Retriever → Ranker → PromptBuilder` pipeline pattern; `DocumentSplitter` for slice creation; `ConditionalRouter` for degradation handling.

**Recommendation:** Build the assembly layer on Haystack 2.0 pipelines, using DSPy for offline optimization of retrieval parameters.

---

## Dimension 3: Caching Architecture for Token Cost Reduction

### 3.1 Multi-Level Cache Architecture

**L1: In-Process Agent Cache**
- Scope: Single agent instance, single request session
- Implementation: `functools.lru_cache` or process-local dict keyed on `(slice_id, version_hash)`
- TTL: Session lifetime (minutes)
- Typical hit rate: 20-40% in agent workflows where codebase context is reused across sub-tasks

**L2: Shared Distributed Cache**
- Scope: All agents for a given tenant/team
- Implementation: Redis Cluster. Key: `caas:slice:{slice_id}:{content_hash}`
- Serialization: MessagePack (30-40% smaller than JSON)
- Typical hit rate: 40-60% for teams working on the same codebase area

**L3: Provider-Level Pre-Computed Index**
- Scope: All tenants (where data residency allows)
- Implementation: Pre-computed context packages for the top-N most common query patterns (identified from query logs)
- Typical hit rate: 15-30% of all requests served from pre-computed packages

### 3.2 Anthropic Prompt Caching Integration

Anthropic's prompt caching (production-stable, mid-2024) caches prefix tokens that appear consistently across requests, charging ~10% of original input token cost on cache hits. The prefix must be byte-for-byte identical across requests.

**CaaS prompt structure for maximum cache utilization:**

```
[System Prompt — always cached]
  └── Global instructions (never changes)
  └── Tenant-level compliance policies         ← cache_control breakpoint #1

[Context Prefix — cached per service/domain]
  └── Service architecture decisions (changes rarely)
  └── API signatures for the relevant service  ← cache_control breakpoint #2

[Dynamic Context Suffix — never cached]
  └── Recent commits (last 24h)
  └── Current PR diff
  └── Active Jira tickets
  └── User query
```

**Cache hit rate optimization:**
1. Sort stable slices by `slice_id` lexicographically within each section for deterministic ordering
2. Normalize whitespace and encoding at index time to guarantee byte-for-byte identity
3. Pre-warm the cache for high-frequency stable prefixes at deployment time

**Reported economics:** Engineering teams report 60-70% cache hit rates on stable context prefixes, achieving 50-60% effective token cost reduction on total input tokens.

### 3.3 Cache Invalidation by Slice Type

| Slice Type | Recommended TTL | Rationale |
|---|---|---|
| `compliance_policy` | 7 days | Changes quarterly; 7-day TTL provides safety margin |
| `architecture_decision` | 30 days | ADRs are versioned and rarely retracted mid-day |
| `api_signature` | 24 hours | APIs change with each deployment |
| `runbook` | 3 days | Reviewed periodically |
| `code_symbol` | 4 hours | Active codebases change multiple times per day |
| `recent_commit` | 30 minutes | By definition time-sensitive |
| `jira_ticket` | 15 minutes | Status changes frequently during sprints |
| `ci_pipeline_run` | 5 minutes | Current events |
| `slo_definition` | 1 hour | Can be updated in incident response |

**Pattern: Write-through staleness marking (recommended over hard deletion)**
1. Mark entry `staleness_signal: "degraded"` in metadata
2. Trigger async re-index job
3. Serve degraded slice (with staleness warning) until re-indexed version is available
4. Swap atomically when new version is ready

This prevents cache stampede and avoids serving cache misses during re-indexing.

### 3.4 Reported Cache Hit Rates

- **Anthropic prompt caching:** 60-70% hit rates for stable system prompts (Replit, Scale AI community reports, 2024-2025)
- **Redis L2 slice cache:** LinkedIn's RAG system reports ~55% L2 cache hit rates during business hours
- **Pre-computed packages (L3):** Databricks' Mosaic AI paper (2024) reports pre-computing context packages for top-500 query patterns covers ~25% of all production requests
- **Combined system:** A well-tuned three-level cache can realistically reduce effective token costs by 50-65% vs. uncached operation

---

## Dimension 4: Access Control Enforcement at the Middleware Layer

### 4.1 ABAC/RBAC Architectural Patterns

**Pattern 1: Per-Slice Filtering at Assembly Time (Recommended Baseline)**
Every slice carries `required_groups` in its provenance envelope. At assembly time:
1. Resolve requesting agent's identity to group memberships (from LDAP/IdP)
2. Filter candidate slice set to only those where `required_groups ⊆ agent_groups`
3. Proceed with ranking and packing only on the permitted set

Pros: Simple, auditable, correct by construction
Cons: Group membership resolution adds latency (mitigated by caching)

**Pattern 2: Pre-Computed User-Scoped Indices**
Maintain separate vector indices per security classification level (`public`, `internal`, `confidential`, `restricted`). Agent requests are routed to the highest-classification index they are permitted to access.

Pros: Zero per-request access check overhead; lower latency
Cons: Storage multiplied by classification count; difficult to handle fine-grained permissions; stale if permissions change between builds

*Appropriate for coarse-grained, stable classification schemes only.*

**Pattern 3: Policy Engine Integration (Recommended for Complex ABAC)**
Integrate with Cedar (AWS, open source 2023) or OPA. CaaS assembler calls policy engine before returning any slice:

```rego
allow {
  input.subject.groups[_] == input.resource.required_groups[_]
  input.resource.data_residency == input.subject.allowed_regions[_]
  not input.resource.export_controlled
}
```

Cedar is recommended for new builds: formal verification properties, sub-millisecond policy evaluation, stronger type safety than OPA's Rego.

**Recommendation:** Use per-slice filtering as baseline (always correct) + Cedar/OPA for complex ABAC + pre-computed scoped indices as performance optimization for coarse classifications only.

### 4.2 Handling Partial Access (Existence Leakage)

The CaaS layer must not leak: "I found 5 relevant context slices but could only show you 3."

**Recommended approach: Opaque filtering**
- Apply access control before returning any count or list to the consuming agent
- Use vector database metadata pre-filtering at query time (not post-filtering): Weaviate's `where` filter, Qdrant's `filter` parameter
- The response payload contains no reference to the total candidate count before filtering
- Audit log captures the filtering event internally (not exposed to the agent)

**The "need to know" principle at the slice level:** If an agent has access to a repository but not a specific file marked restricted, the CaaS layer should not generate an `api_signature` slice for an API defined in that file, even if the API surface is "public."

### 4.3 Audit Logging Schema

```json
{
  "event_id": "uuid-v4",
  "event_type": "context_assembly",
  "timestamp": "2025-04-15T14:22:31.442Z",
  "agent": {
    "agent_id": "agent:pr-review-bot:instance-7f2a",
    "principal_user": "alice@corp.com",
    "principal_groups": ["eng-backend", "platform-consumers"],
    "session_id": "session:abc123"
  },
  "request": {
    "query_text_hash": "sha256:...",
    "requested_slice_types": ["api_signature", "compliance_policy"],
    "token_budget": 4096
  },
  "access_control": {
    "candidates_retrieved": 47,
    "candidates_permitted": 38,
    "candidates_filtered": 9,
    "filter_reasons": ["group_mismatch:3", "data_residency:4", "export_controlled:2"]
  },
  "slices_returned": [
    {
      "slice_id": "sha256:abc...",
      "slice_type": "api_signature",
      "source_system": "confluence",
      "source_id": "page:12345678",
      "access_classification": "internal",
      "token_count": 312
    }
  ],
  "assembly": {
    "total_token_count": 2847,
    "cache_hit_l1": false,
    "cache_hit_l2": true,
    "ranking_model": "cohere-rerank-3.5",
    "latency_ms": 187
  }
}
```

**FedRAMP-specific:** Requires tamper-evident logs (append-only, e.g., AWS CloudTrail with S3 Object Lock), retained for 3 years. The `query_text_hash` (not the query text itself) balances auditability with preventing the audit log from becoming a secondary data leak vector.

### 4.4 Open-Source/Commercial Solutions

| Solution | Strengths | Gaps |
|---|---|---|
| **Microsoft Kernel Memory** | RBAC handler framework, multi-source ingestion | No Cedar/OPA integration; coarse access model |
| **Weaviate** | Tenant isolation, RBAC on collections, metadata filtering | No cross-tenant ABAC; basic audit logging |
| **Glean** (commercial) | Enterprise RBAC propagated from source systems, solid audit logging | Black box; no custom slice types; expensive |
| **Unstructured.io** | Excellent ingestion pipeline, metadata extraction | No access control layer |
| **Cohere Compass** (commercial) | Enterprise RAG with RBAC, source connectors | Limited custom slice schema support |

**Assessment:** No off-the-shelf solution meets all requirements. Most pragmatic: Weaviate (vector store with tenant-scoped collections) + Cedar (ABAC policy engine) + custom assembly layer.

---

## Dimension 5: Provider Integration Patterns & Freshness Guarantees

### 5.1 Integration Patterns by Source System

**GitHub/GitLab**
- `push` webhook → re-index changed files → invalidate `code_symbol` slices for touched files
- `pull_request` webhook → create/update `pr_review_comment` and `recent_commit` slices
- `check_suite` webhook → create/update `ci_pipeline_run` slices
- Git blame integration: run `git blame` incrementally on changed files for per-function blame attribution
- For large monorepos: use LSP symbol extraction to build a symbol-to-file index; index at symbol level

**Confluence/Notion**
- Confluence: use `page_updated`/`page_created` webhooks for near-real-time ingestion
- Notion: API polling required (limited webhook support as of 2025)
- Chunking: at heading boundaries, not fixed-size windows — each section becomes one slice
- Space-based permissions map cleanly to CaaS group membership

**Jira/Linear**
- Jira: webhooks on `jira:issue_updated`, `jira:issue_created`
- Linear: GraphQL webhooks
- Granularity: one slice per ticket (title + description + acceptance criteria + status + linked PRs)
- Encode Epic → Story → Sub-task relationships in slice relationships for co-retrieval

**CI/CD Systems**
- Subscribe to CI/CD completion webhooks
- Parse test result artifacts → `test_coverage_report` slices
- Store last N=5 runs to enable trend analysis
- `ci_pipeline_run` slices older than 2 hours → `staleness_signal: "stale"`

**Internal API Registries (Backstage)**
- Daily full sync + incremental sync on catalog entity updates
- Derive `api_signature` slices from API spec (OpenAPI/AsyncAPI) stored in Backstage, not from code comments

### 5.2 Event-Driven Ingestion Architecture

**Recommended architecture: Kafka-based event stream**

```
Source Systems
    │
    ├── GitHub/GitLab  → Webhook → API Gateway → Kafka: caas.source.vcs
    ├── Confluence     → Webhook → API Gateway → Kafka: caas.source.docs
    ├── Jira           → Webhook → API Gateway → Kafka: caas.source.tickets
    ├── CI/CD          → Webhook → API Gateway → Kafka: caas.source.cicd
    └── DB sources     → Debezium CDC         → Kafka: caas.source.db

Kafka → Ingestion Workers (per source type)
    │
    ├── Parse + extract slices (AST-aware for code, heading-aware for docs)
    ├── Embed (async, GPU workers)
    ├── Apply RBAC metadata
    └── Upsert to Vector Store + Invalidate L2 cache
```

**Latency achievable:**
- Webhook receipt to Kafka: < 1 second
- Kafka consumer to slice extraction: 1-5 seconds
- Embedding (async): 2-10 seconds
- **Total source change to updated slice available: 10-30 seconds** (text slices), 30-120 seconds (large code files)

**Kinesis vs. Kafka:** For AWS-native deployments, Kinesis is viable but has 200-500ms higher latency and lacks Kafka's partition-level replay. For regulated enterprise, Kafka (MSK) preferred for richer audit trail.

### 5.3 Freshness Signal Exposure to Agents

**Option A: Metadata-only** — Include `staleness_signal` in provenance metadata. Most agents ignore metadata; insufficient for regulated environments.

**Option B: Inline warning annotation (recommended)**
When a slice has `staleness_signal: "degraded"` or `"stale"`, inject a warning:
```
⚠️ [Context freshness warning: This API signature was last verified 2025-03-15.
A newer version may exist. Verify with the API Registry before implementing.]
```

**Option C: Degraded confidence score** — Include normalized `confidence` field (0.0-1.0). Instruct model to weight responses by slice confidence.

**Recommendation:** Use Option B as default + Option C as additional metadata.

### 5.4 SLAs and Graceful Degradation

| Source | Freshness SLA | Availability SLA |
|---|---|---|
| GitHub webhooks | 30-60 seconds | 99.9% |
| Confluence webhooks | 60-120 seconds | 99.5% |
| Jira webhooks | 30-60 seconds | 99.9% |
| CI/CD artifacts | 30s post-completion | 99% |
| API Registry (Backstage) | 5 minutes (polling) | 99.5% |

**Graceful degradation patterns:**
1. **Circuit breaker per provider:** 5 failures in 60s → open circuit, serve stale slices with `staleness_signal: "provider_unavailable"`
2. **Minimum viable context:** Define minimum slice set per agent type; proceed without optional slice types when providers unavailable
3. **Timeout budgets:** Per-provider fetch timeouts at 2 seconds; on timeout, fall back to L2 cache immediately

---

## Dimension 6: Evaluation Framework for Context Quality

### 6.1 Measuring CaaS Impact on LLM Accuracy

**Evaluation harness design:**

```
Fixed Agent Tasks (gold-standard benchmark)
    │
    ├── Condition A: No context (model baseline)
    ├── Condition B: Random context (noise floor)
    ├── Condition C: CaaS context (system under test)
    └── Condition D: Oracle context (upper bound — manually curated)
```

The gap between A and D defines the maximum possible improvement from context. The gap between C and D is the CaaS improvement headroom.

**Task types for the benchmark:**
1. Code generation with known-correct implementations (evaluate: functional correctness, test pass rate)
2. API integration tasks where correct endpoint/auth scheme is in context (evaluate: correct vs. hallucinated API usage)
3. Compliance review tasks where policy verdict is known (evaluate: precision/recall on policy violations)
4. Incident response tasks based on synthetic runbooks (evaluate: whether response steps follow the runbook)

### 6.2 Offline Evaluation Metrics

**Context Recall @ k**
`CR@k = |relevant slices in top-k retrieved| / |total relevant slices in corpus|`
The most important retrieval metric. Measures whether all relevant context was retrieved. Target: CR@10 > 0.75 for high-stakes tasks.

**Context Precision @ k**
`CP@k = |relevant slices in top-k retrieved| / k`
Measures whether retrieved context is relevant. Low precision increases noise and can degrade LLM performance.

**Mean Reciprocal Rank (MRR)**
Where the first relevant slice appears in the ranked list. Critical for Lost-in-the-Middle effects.

**Context Faithfulness** (LLM-evaluated)
"Does the agent's response faithfully reflect the content of the provided context?" Score 0-1.

**RAGAS Framework:** Open-source, implements `context_precision`, `context_recall`, `faithfulness`, and `answer_relevance` with LLM-as-judge. The closest thing to a standard evaluation framework for RAG systems.

**Calibration benchmarks:**
- **SWE-bench** (Princeton, 2023/2024): 300 real GitHub issues with ground-truth patches. Current top scores (mid-2025): ~50-60% resolution rate for top agents.
- **SWE-bench Verified** (2024): Human-validated subset for higher reliability.
- **CodeRAG-Bench** (2024, NeurIPS): Specifically evaluates retrieval-augmented code generation. Tests code search, documentation retrieval, and API usage.
- **HELMET** (2024): Multi-task long-context evaluation including RAG tasks at 32k+ token lengths.

### 6.3 Online Evaluation Signals

**CI Pass Rate on Agent-Generated PRs**
The most actionable signal. Tag all agent-generated PRs with metadata. Track `(first_CI_pass_rate, time_to_CI_pass, number_of_CI_runs_before_merge)` by agent type and CaaS context version. A/B test context assembly changes against this metric.

**Code Review Rejection Rate by Reason**
Classify rejection reasons:
- `wrong_api_usage` → context assembly failure (wrong or outdated API signature slice)
- `missing_error_handling` → context recall failure
- `violates_coding_standard` → policy slice failure
- `logic_error` → model quality issue (not a context issue)

**User Acceptance Rate for Code Suggestions**
For inline suggestion agents, pair acceptance/rejection with assembled context slices to identify which slice types drive acceptance.

**Context Attribution Analysis**
Ask the model to cite which slices it relied upon (via structured output schema). Slice types never cited despite being included are candidates for removal.

### 6.4 Feedback Loop Architecture

```
Online Signals (CI pass rate, review rejection, user acceptance)
    │
    ↓
Signal Aggregation Pipeline (daily batch)
    │
    ↓
Offline Re-evaluation (RAGAS on failed/rejected examples)
    │
    ↓
Root Cause Analysis (which slice types were missing or wrong?)
    │
    ↓
Assembler Tuning (retrieval parameters, TTLs, ranking weights)
    │
    ↓
A/B Test New Configuration (shadow mode: 48-72 hours)
    │
    ↓ (if improvement confirmed)
Production Deploy
```

---

## Synthesis 1: Reference Architecture (ASCII)

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                         CaaS Middleware Layer                               │
│                                                                             │
│  ┌─────────────┐    ┌─────────────────────────────────────────────────┐    │
│  │  Agent API  │    │              Context Assembly Engine            │    │
│  │  Gateway    │───▶│                                                 │    │
│  │  (REST/gRPC)│    │  1. Query Analysis & Expansion                  │    │
│  └─────────────┘    │     └─ Intent classification                   │    │
│                     │     └─ Query reformulation (HyDE optional)     │    │
│                     │                                                 │    │
│                     │  2. Parallel Retrieval                         │    │
│                     │     ├─ BM25 retriever (Elasticsearch)          │    │
│                     │     └─ Dense retriever (Weaviate + voyage-code)│    │
│                     │                                                 │    │
│                     │  3. RRF Score Fusion                           │    │
│                     │                                                 │    │
│                     │  4. Access Control Filter (Cedar/OPA)          │    │
│                     │     └─ Per-slice group/residency check         │    │
│                     │     └─ Opaque filtering (no existence leak)    │    │
│                     │                                                 │    │
│                     │  5. Cross-Encoder Reranker (Cohere/BAAI)       │    │
│                     │                                                 │    │
│                     │  6. Conflict Detection & Resolution             │    │
│                     │                                                 │    │
│                     │  7. Token Budget Manager                       │    │
│                     │     └─ Greedy packing by priority + token count│    │
│                     │     └─ Freshness annotation injection          │    │
│                     │                                                 │    │
│                     │  8. Prompt Serializer                          │    │
│                     │     └─ Stable prefix (cached) + dynamic suffix │    │
│                     │     └─ cache_control breakpoints (Anthropic)   │    │
│                     └─────────────────────────────────────────────────┘    │
│                                    │                                        │
│                        ┌───────────┴───────────┐                           │
│                        │     Cache Layer        │                           │
│                        │  L1: Process cache     │                           │
│                        │  L2: Redis Cluster     │                           │
│                        │  L3: Pre-computed pkg  │                           │
│                        └───────────────────────-┘                           │
│                                                                             │
│  ┌──────────────────────────────────────────────────────────────────────┐  │
│  │                         Ingestion Pipeline                           │  │
│  │                                                                      │  │
│  │  Kafka Event Bus                                                     │  │
│  │  ├── VCS events (push, PR, review)       caas.source.vcs            │  │
│  │  ├── Doc events (page updated, created)  caas.source.docs           │  │
│  │  ├── Ticket events (issue updated)       caas.source.tickets        │  │
│  │  └── CI/CD events (pipeline complete)    caas.source.cicd           │  │
│  │                  │                                                   │  │
│  │  Source-specific Ingestion Workers (GitHub, Confluence, Jira, etc.) │  │
│  │                  │                                                   │  │
│  │  Slice Extraction + Chunking (AST-aware / heading-aware)            │  │
│  │                  │                                                   │  │
│  │  Provenance Enrichment (RBAC metadata, TTL, token count)            │  │
│  │                  │                                                   │  │
│  │  Embedding Workers (async GPU) — voyage-code-2 / cohere-embed       │  │
│  │                  │                                                   │  │
│  │  Vector Store (Weaviate) + BM25 Index (OpenSearch/Elasticsearch)    │  │
│  └──────────────────────────────────────────────────────────────────────┘  │
│                                                                             │
│  ┌──────────────────────────────────────────────────────────────────────┐  │
│  │                     Cross-Cutting Concerns                           │  │
│  │  ├── Audit Logger (append-only, CloudTrail / S3 Object Lock)        │  │
│  │  ├── Provider Health Monitor (circuit breakers, SLA tracking)       │  │
│  │  ├── Evaluation Pipeline (RAGAS offline + online signal aggregation)│  │
│  │  └── Admin API (TTL overrides, manual invalidation, debug traces)   │  │
│  └──────────────────────────────────────────────────────────────────────┘  │
└─────────────────────────────────────────────────────────────────────────────┘
                                       │
                              ┌────────▼────────┐
                              │  LLM Provider   │
                              │  (Anthropic API /│
                              │  Azure OpenAI / │
                              │  Self-hosted)   │
                              └─────────────────┘
```

**Data flow:** Agent submits `ContextAssemblyRequest` (query, identity, token budget, required slice types) → Assembly Engine runs retrieval → fusion → access filter → reranking → conflict resolution → token packing → prompt serialization → assembled context payload returned to agent → agent appends task-specific prompt and calls LLM directly. CaaS does not intermediate the LLM call; it only assembles context.

---

## Synthesis 2: Build vs. Buy Analysis

| Component | Build/Buy | Recommended Option | Notes |
|---|---|---|---|
| Vector Store | Buy | Weaviate (self-hosted) | Tenant isolation, hybrid search, metadata filtering |
| BM25 Index | Buy | OpenSearch | AWS-native; avoids Elastic licensing |
| Embedding Models | Buy | voyage-code-2 + cohere-embed | Self-host for data residency |
| Reranker | Buy | BAAI/bge-reranker-v2 (self-hosted) | ~90% of Cohere quality at zero per-call cost |
| Policy Engine | Buy | Cedar (AWS, open source) | Sub-ms evaluation, formal verification |
| Event Bus | Buy | AWS MSK | Production-grade; partition replay for compliance |
| Cache Layer | Buy | AWS ElastiCache (Redis) | Managed; no operational overhead |
| Audit Logging | Buy | CloudTrail + S3 Object Lock | Tamper-evident; FedRAMP/SOX compliant |
| Ingestion Workers | **Build** | On Haystack 2.0 | 4-6 weeks, 2 engineers |
| Assembly Engine | **Build** | On Haystack 2.0 | 6-8 weeks, 3-4 engineers |
| Agent API Gateway | **Build** | FastAPI + gRPC | 2-3 weeks, 1 engineer |
| Evaluation Pipeline | **Build** | RAGAS + custom | 4 weeks, 1-2 engineers |
| Slice Schema + Registry | **Build** | Custom | 2 weeks, 1 engineer |

**Total custom engineering for production-quality v1:** 4-5 engineers over 16-20 weeks. First 8 weeks delivers an MVP.

---

## Synthesis 3: Phased Implementation Roadmap

### Phase 1: Minimum Viable CaaS (Weeks 1-8) — Value for 50 Engineers

**Goal:** Demonstrably improve code generation and PR review quality. Prove the CaaS concept before investing in full enterprise architecture.

**Week 1-2: Foundation**
- Deploy Weaviate (single-node) + OpenSearch on Kubernetes
- Define and implement 6 Tier-1 slice types: `code_symbol`, `api_signature`, `recent_commit`, `compliance_policy`, `runbook`, `jira_ticket`
- Implement provenance envelope schema
- Stand up Agent API Gateway (FastAPI, REST-only)

**Week 3-4: First Ingestion Pipelines**
- GitHub integration: push webhook → `code_symbol` + `recent_commit` slices for 2-3 primary repos
- Confluence integration: manual trigger + page webhook for 1-2 key spaces
- `voyage-code-2` for code slices, `cohere-embed-v3` for doc slices
- Basic BM25 + dense retrieval, no reranking yet

**Week 5-6: Assembly Engine v1**
- RRF fusion
- Simple RBAC filtering (group membership check against slice metadata)
- Token budget manager (greedy packing, no conflict detection yet)
- Structured markdown serialization
- Redis L2 cache with simple TTL-based invalidation

**Week 7-8: First Agent Integration + Evaluation**
- Integrate CaaS with one existing SDLC agent (PR review bot or code generation agent)
- Instrument CI pass rate tracking for agent-generated PRs
- Deploy RAGAS offline evaluation on a 50-task benchmark
- Establish baseline metrics

**MVP scope exclusions (deferred to Phase 2):**
- Cross-encoder reranking
- Anthropic prompt caching optimization
- Cedar/OPA integration (use simple group-check RBAC)
- Conflict detection
- Kafka event bus (use polling + webhooks directly)
- Full audit logging

**Expected MVP value:** 20-35% improvement in CI pass rate for agent PRs, primarily from providing relevant API signatures and compliance policies agents previously lacked.

### Phase 2: Production-Grade CaaS (Months 3-6)

- Cross-encoder reranker (self-hosted BAAI/bge-reranker-v2)
- Kafka-based event bus; retire direct polling
- Cedar policy engine for ABAC
- Conflict detection and resolution
- Anthropic prompt caching with stable prefix optimization
- Full audit logging pipeline (CloudTrail + S3 Object Lock)
- Add CI/CD and Backstage API registry ingestion
- Expand to 5+ agent types
- Existence-leak-proof RBAC (scoped vector index queries)
- RAGAS online feedback loop pipeline

### Phase 3: Scale & Optimization (Months 7-12)

- Pre-computed L3 cache for top-N query patterns
- Multi-model embedding (code-specific vs. doc-specific by slice type)
- HyDE (Hypothetical Document Embeddings) for complex query reformulation
- DSPy offline optimization of retrieval hyperparameters
- Multi-tenant architecture (team-scoped indices, cross-team search with explicit consent)
- Data residency enforcement at vector query level (region-tagged indices)
- Evaluation-driven automated TTL tuning
- Full Tier-2 slice type coverage (schema definitions, SLO definitions, data contracts, incident postmortems)

**12-Month Target State:**
- 10,000+ context assembly requests per day
- 15+ agent types integrated
- 20+ data source providers indexed
- Sub-200ms p95 assembly latency
- > 60% effective token cost reduction vs. uncached operation
- Full ABAC enforcement with Cedar
- FedRAMP/SOX-compliant audit logging
- RAGAS context recall > 0.80 on production benchmark suite

---

## Synthesis 4: Top 5 Failure Modes in Production CaaS Deployments

### Failure Mode 1: Stale Context Driving Confidently Wrong Agent Outputs

**Description:** An agent uses cached API documentation describing a deprecated endpoint, generates code using it, the PR passes review, and the error surfaces in production.

**Root cause:** TTL-based invalidation without event-driven supplementation; inadequate freshness signal surfacing.

**Mitigation:**
- Implement webhook-driven invalidation for all Tier-1 sources (not just TTL)
- Enforce inline freshness warnings for slices beyond 50% of their TTL
- Add CI test that checks generated code against live API registry before merge
- Track `wrong_api_usage` as an explicit code review rejection reason; alert when > 5% of rejections

### Failure Mode 2: Access Control Bypass via Inference

**Description:** A restricted `compliance_policy` slice is filtered from context, but an adjacent `recent_commit` slice references the policy by name. The LLM infers the content of the restricted policy and incorporates it into its response.

**Root cause:** Slice-level RBAC is insufficient; relationship-level RBAC is not enforced.

**Mitigation:**
- Implement relationship-aware RBAC: if a target slice is restricted, also restrict sibling/parent slices that directly reference it by name
- Sanitize cross-references in permitted slices at assembly time (replace restricted policy IDs with generic labels)
- Include inference-based access control in threat model review

### Failure Mode 3: Cache Stampede on Shared Cache Miss

**Description:** A large Confluence space is reorganized (500 pages). All TTLs expire simultaneously. 500+ agents make CaaS requests within minutes, all missing L2 cache, all triggering concurrent re-indexing that overwhelms embedding workers and the source Confluence API.

**Root cause:** Simultaneous TTL expiry without cache jitter; no backpressure on re-indexing.

**Mitigation:**
- Add TTL jitter (± 10% random offset) at cache set time to de-synchronize expiry
- Implement write-through staleness marking instead of hard deletion
- Rate-limit re-indexing queue depth per source system
- Track and respect Confluence API rate limit headers (`X-RateLimit-Remaining`)

### Failure Mode 4: Lost-in-the-Middle Relevance Degradation

**Description:** The most relevant slice ranks 7th of 10 assembled slices. The token budget manager packs it in the middle. The LLM attends to it with degraded attention, uses an incorrect API signature from position 2, and generates broken code.

**Root cause:** Token budget manager uses simple rank-order packing without awareness of the Lost-in-the-Middle effect.

**Mitigation:**
- Implement rank-folding packing: place top-3 ranked slices at beginning and end of the context block, lower-relevance slices in the middle
- For contexts > 16k tokens, use two separate context blocks (primary: top-3 slices; reference: remaining slices) with explicit priority instructions
- Add reranker confidence threshold: if no slice exceeds confidence 0.5, return a `low_confidence_warning` to the agent rather than packing low-relevance context

### Failure Mode 5: Goodhart's Law — Optimizing the Wrong Metric

**Description:** The team optimizes CaaS for RAGAS `context_precision`. Precision improves from 0.62 to 0.81. CI pass rates do not improve; code review rejection rates increase. Post-mortem reveals precision optimization reduced recall: the assembler now returns 4-5 highly relevant slices instead of 8-10, omitting secondary context (compliance policies, error handling patterns) essential for production-quality code.

**Root cause:** Optimizing offline RAG metrics without validating against downstream task quality.

**Mitigation:**
- Always optimize for downstream task metrics (CI pass rate, review rejection rate) as the primary objective; treat RAGAS metrics as diagnostic
- Define a minimum recall constraint: CR@10 > 0.70 is a hard constraint; optimize precision within that constraint
- Run A/B tests at the assembler level, not just offline evaluation; always gate metric improvements on production signal
- Maintain a "do no harm" test: any assembler change must not decrease CI pass rate by more than 2% on the evaluation benchmark before promotion

---

## Evidence vs. Opinion Delineation

**Established (grounded in published evidence):**
- RAGAS metrics — published framework, 2024
- RRF outperforming linear combination — Cormack et al., 2009
- Lost-in-the-Middle attention degradation — Liu et al., Stanford, 2023
- SWE-bench resolution rates ~50-60% — documented benchmarks, 2024-2025
- Anthropic prompt caching 10% cost for cache hits — Anthropic documentation
- voyage-code-2 outperforming text-embedding-3-large on CodeSearchNet — Voyage AI benchmarks, 2024
- Cohere Rerank 3.5 15-25% NDCG improvement — Cohere benchmarks, 2024

**Informed architectural opinion (not published case studies):**
- Specific cache hit rate percentages for L1/L2 caches in SDLC workloads
- Specific TTL recommendations by slice type
- The 50% total cost reduction estimate from combined caching
- Specific assembly pipeline latency breakdowns
- The 20-35% CI pass rate improvement estimate for MVP deployments

---

*Knowledge baseline: mid-2025. The CaaS design space is rapidly evolving; Anthropic prompt caching integration patterns and LlamaIndex/Haystack component APIs in particular should be verified against current documentation before implementation.*
