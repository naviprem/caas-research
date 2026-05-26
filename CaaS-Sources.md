---
session_id: "CC-20260523-3599pe"
title: "Context-as-a-Service — 20 Curated Sources"
date: 2026-05-23
type: artifact
tags:
  - CaaS
  - enterprise-ai
  - knowledge-management
  - sources
  - literature-review
status: in-progress
---

# Context-as-a-Service — 20 Curated Sources

> Compiled: 2026-05-23

---

## Research Papers (Academic & Technical)

### 1. Knowledge Activation: AI Skills as the Institutional Knowledge Primitive for Agentic Software Development
- **Author**: Gal Bakal
- **Published**: arXiv, March 2026
- **URL**: https://arxiv.org/abs/2603.14805
- **Why it matters**: Directly addresses the CaaS thesis — the bottleneck to agentic software development is knowledge architecture, not model capability. Introduces "Atomic Knowledge Units" (AKUs) as action-ready institutional knowledge primitives for agents. Covers governance-aware delivery of architectural decisions, deployment procedures, compliance policies, and incident playbooks to AI agents.

---

### 2. AgenticAKM: Enroute to Agentic Architecture Knowledge Management
- **Authors**: Rudra Dhar, Karthik Vaidhyanathan, Vasudeva Varma
- **Published**: arXiv / ICSE AGENT Workshop 2026
- **URL**: https://arxiv.org/abs/2602.04445
- **Why it matters**: Multi-agent system for automating architecture knowledge extraction, refinement, and ADR generation from code repositories. Four-agent pipeline (Extract → Retrieve → Generate → Validate) coordinated by an orchestrator. Directly applicable to enterprise codebase knowledge capture at scale.

---

### 3. Context Engineering for AI Agents in Open-Source Software
- **Published**: arXiv, October 2025
- **URL**: https://arxiv.org/abs/2510.21413
- **Why it matters**: Empirical study of context engineering patterns in production agentic systems. Proposes five production-grade context quality criteria: relevance, sufficiency, isolation, economy, and provenance. Frames context as the agent's operating system.

---

### 4. Context Engineering: From Prompts to Corporate Multi-Agent Architecture
- **Published**: arXiv, March 2026
- **URL**: https://arxiv.org/pdf/2603.09619
- **Why it matters**: Covers multi-agent context orchestration patterns at enterprise scale. Addresses how context flows between agents, how to maintain coherence across agent handoffs, and how to structure context for corporate deployments.

---

### 5. xRAG: Extreme Context Compression for Retrieval-Augmented Generation with One Token
- **Published**: arXiv 2405.13792 / NeurIPS 2024
- **URL**: https://arxiv.org/abs/2405.13792
- **Why it matters**: Foundational paper on token-optimized RAG. Reinterprets document embeddings as features from the retrieval modality, integrating them into the language model representation space. Achieves 10%+ average improvement across six knowledge-intensive tasks with extreme compression.

---

### 6. Contextual Compression in Retrieval-Augmented Generation for Large Language Models: A Survey
- **Published**: arXiv 2409.13385
- **URL**: https://arxiv.org/html/2409.13385v1
- **Why it matters**: Comprehensive survey of compression techniques for reducing retrieved context tokens while preserving relevance. Covers FiD-Light, LongRAG, COCOM, and filtering approaches. Essential reference for CaaS token budget optimization.

---

### 7. Retrieval-Augmented Generation: A Comprehensive Survey of Architectures, Enhancements, and Robustness Frontiers
- **Published**: arXiv 2506.00054, 2025/26
- **URL**: https://arxiv.org/html/2506.00054v1
- **Why it matters**: State-of-the-art survey covering chunking strategies, reranking, multi-hop retrieval, hybrid search, and enterprise deployment patterns. Best single reference for the RAG architecture layer of CaaS.

---

### 8. A Formal Security Framework for MCP-Based AI Agents: Threat Taxonomy, Verification Models, and Defense Mechanisms
- **Published**: arXiv, April 2025
- **URL**: https://arxiv.org/pdf/2604.05969
- **Why it matters**: Critical reading for enterprise CaaS deployments. Covers prompt injection via poisoned knowledge chunks, tool permission abuse, lookalike tool attacks, and data exfiltration risks in MCP-based architectures. Informs security design for the CaaS API layer.

---

### 9. The Model Context Protocol (MCP): Emergence, Technical Architecture, and the Future of Agentic AI Infrastructure
- **Published**: ResearchGate, 2025
- **URL**: https://www.researchgate.net/publication/396678686_The_Model_Context_Protocol_MCP_Emergence_Technical_Architecture_and_the_Future_of_Agentic_AI_Infrastructure
- **Why it matters**: Technical deep-dive on MCP's architecture — server/client protocol design, resource exposure patterns, tool registration, and enterprise integration. Foundation for understanding MCP as the distribution layer of CaaS.

---

## Industry Research & Reports

### 10. 2025 DORA Report: State of AI-Assisted Software Development
- **Publisher**: Google Cloud / DORA Research Program
- **URL**: https://dora.dev/dora-report-2025/
- **Full PDF**: https://services.google.com/fh/files/misc/2025_state_of_ai_assisted_software_development.pdf
- **Why it matters**: N=5,000 survey. Key finding: AI acts as a multiplier of existing engineering conditions. Teams with high-quality documentation, searchable knowledge repositories, and structured internal data get far more from AI tools. Core empirical backing for the CaaS business case. Also: 90% AI adoption among developers, 14% YoY increase.

---

### 11. The State of Enterprise AI 2025
- **Publisher**: OpenAI
- **URL**: https://openai.com/business/guides-and-resources/the-state-of-enterprise-ai-2025-report/
- **Why it matters**: Documents how leading enterprises deploy GPTs to codify institutional knowledge into reusable assistants. Weekly Enterprise messages grew ~8x since Nov 2024. Workers save 40-60 min/day. Key insight: "it's essential to codify institutional knowledge so the models can draw on it effectively."

---

### 12. AI Governance Alliance Briefing Paper Series 2024
- **Publisher**: World Economic Forum
- **URL**: https://www.weforum.org/publications/ai-governance-alliance-briefing-paper-series/
- **Why it matters**: Governance frameworks for enterprise AI deployments — relevant to RBAC-aware context distribution, audit trails, and federated knowledge governance across business units. Covers regulatory compliance and trustworthy AI standards.

---

### 13. Measuring the Impact of Early-2025 AI on Experienced Open-Source Developer Productivity
- **Publisher**: METR Research
- **URL**: https://arxiv.org/abs/2507.09089
- **Why it matters**: Controlled study finding AI increases task completion time by 19% for experienced developers on complex tasks without good context. Underscores why context quality — not just AI availability — is the decisive variable. Strong motivation for investing in CaaS infrastructure.

---

## Expert Blogs & Practitioner Guides

### 14. Effective Context Engineering for AI Agents
- **Publisher**: Anthropic Engineering Blog
- **Published**: September 29, 2025
- **URL**: https://www.anthropic.com/engineering/effective-context-engineering-for-ai-agents
- **Why it matters**: Anthropic's own canonical framework for context as the core engineering primitive. Defines context engineering as "determining what configuration of context will generate desired model behavior." Covers context window constraints, token utility, and agent consistency across context windows.

---

### 15. From RAG to Context: A 2025 Year-End Review
- **Publisher**: RAGFlow Team
- **URL**: https://ragflow.io/blog/rag-review-2025-from-rag-to-context
- **Why it matters**: Documents the industry shift from RAG-as-retrieval to Context Platform as infrastructure. Argues context quality, real-time assembly capability, and productization level are the competitive differentiators. Describes the "Context Engine" as the next evolution of enterprise AI infrastructure.

---

### 16. GraphRAG: Unlocking LLM Discovery on Narrative Private Data
- **Publisher**: Microsoft Research Blog
- **URL**: https://www.microsoft.com/en-us/research/blog/graphrag-unlocking-llm-discovery-on-narrative-private-data/
- **GitHub**: https://github.com/microsoft/graphrag
- **Why it matters**: Introduces the open-source GraphRAG framework — knowledge graph + community hierarchy summaries for multi-hop reasoning over enterprise private data. Extracts a knowledge graph from raw text, builds community summaries, and leverages them for RAG. Directly applicable to the graph store layer in CaaS.

---

### 17. Context Graphs Unlock a New Seam of Enterprise Knowledge for AI Agents
- **Publisher**: Diginomica / Foundation Capital (Ashu Garg & Jaya Gupta)
- **URL**: https://diginomica.com/context-graphs-unlock-new-seam-enterprise-knowledge-ai-agents
- **Why it matters**: Foundation Capital VCs introduce "context graphs" and "decision traces" — knowledge about the decisions surrounding transactions, argued to be the highest-signal layer for enterprise AI agents. Goes beyond transactional data and process flows to capture organizational reasoning.

---

### 18. How Knowledge Graphs Work and Why They Are the Key to Context for Enterprise AI
- **Publisher**: Glean Research Blog
- **URL**: https://www.glean.com/blog/knowledge-graph-agentic-engine
- **Why it matters**: Enterprise search practitioner perspective on building knowledge graphs that overlay business rules, ownership metadata, and entity relationships for RAG pipelines. Covers multi-hop reasoning, enterprise-specific language understanding, and process/usage patterns.

---

### 19. Data Governance for Retrieval-Augmented Generation (RAG)
- **Publisher**: Enterprise Knowledge (Joe Hilger)
- **URL**: https://enterprise-knowledge.com/data-governance-for-retrieval-augmented-generation-rag/
- **Why it matters**: Practitioner guide on governance design for enterprise RAG: data quality controls, access governance (RBAC), freshness policies, audit requirements, and data lineage. Essential for the compliance and governance layer of a production CaaS system.

---

### 20. The Model Context Protocol's Impact on 2025
- **Publisher**: Thoughtworks Technology Radar
- **URL**: https://www.thoughtworks.com/en-us/insights/blog/generative-ai/model-context-protocol-mcp-impact-2025
- **Why it matters**: Thoughtworks' tech radar assessment of MCP adoption curves, enterprise readiness, integration patterns, and implementation risk. Valuable for evaluating organizational maturity before committing to MCP as the CaaS distribution layer.

---

## Thematic Index

| Theme | Sources |
|---|---|
| Institutional knowledge primitives for agents | #1, #2, #17 |
| Context engineering theory & frameworks | #3, #4, #14 |
| RAG architecture & token compression | #5, #6, #7, #15 |
| MCP protocol & distribution layer | #9, #20 |
| MCP security | #8 |
| Enterprise developer productivity & business case | #10, #11, #13 |
| Knowledge graphs & GraphRAG | #16, #18 |
| Governance, RBAC & compliance | #12, #19 |

---

## Key Insights Across Sources

1. **The bottleneck is knowledge architecture, not model capability** (sources #1, #10, #13) — enterprises with structured knowledge repositories extract 2-3x more value from AI tools
2. **Context Platform is the next infrastructure layer** (sources #14, #15, #4) — RAG is being subsumed into a broader context engineering discipline
3. **MCP is becoming the standard distribution protocol** (sources #9, #20) — from ~100K downloads in Nov 2024 to 97M monthly SDK downloads by early 2026
4. **Decision traces are the highest-signal knowledge** (source #17) — capturing why decisions were made, not just what was decided
5. **Token compression is a solved engineering problem** (sources #5, #6) — 50-70% reduction achievable without meaningful quality loss
6. **Security must be designed in from the start** (source #8) — MCP introduces new attack surfaces that naive enterprise deployments will overlook
