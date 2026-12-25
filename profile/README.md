<div align="center">

# Open AGI Stack SenseGraph

### Intelligence into the products

**The Semantic Intelligence for enterprise AI**

*From AI that sounds right to AI that understands.*
*Give your AI the context your people already carry.*

[![Open AGI Stack Semantic Intelligence](../assets/semantic-intelligence.png)](https://www.openagistack.com/articles/open-agi-stack-semantic-article/)

---

## Overview

Natural human language is messy, casual, and ambiguous. **SenseGraph**, the Agent Interaction layer, resolves unstructured user queries to concepts in a governed **knowledge graph** and retrieves only the **context scoped to them**, so agents can act on meaning rather than surface text.

*Next* marks what is on the roadmap and not live yet.

Start with ready-made **ontology starter packs** such as **Enterprise Core** and Industry related packs like **Healthcare Core**, written in **Turtle** or **RDF/XML**. Then shape them into a semantic intelligence that is fully grounded in your organization's own vocabulary.

[![SenseGraph 6-Stage Pipeline](../assets/semantic-intelligence-sensegraph.png)](https://www.openagistack.com/images/products/semantic-intelligence-sensegraph.png)

---

## Bridging User Queries to Deep Understanding

Most AI systems match text to text. SenseGraph matches **meaning** to **meaning**:

Raw user input is resolved into unambiguous concepts with persistent URIs.

The ontology graph defines strict, deterministic boundaries for what is relevant.

Retrieval stays inside those boundaries. *Next:* vector and keyword engines rank text within them.

Every concept that reaches the model carries its reference and version, and every run leaves a receipt of what it used.

The result is an agent that knows what the user meant, can explain how it got there, and stays inside the vocabulary your domain experts govern.

---

## Ontology Starter Packs

| Pack | Purpose | Formats |
|------|---------|---------|
| **Enterprise Core** | Foundational concepts shared across organizations | Turtle (`.ttl`), RDF/XML (`.rdf`) |
| **Healthcare Core** | Domain vocabulary for healthcare use cases | Turtle (`.ttl`), RDF/XML (`.rdf`) |

Starter packs are a foundation, not a ceiling. Extend them with your own concepts, synonyms, and relationships until the ontology reflects how your organization actually speaks.

---

## The SenseGraph Engine: From Query to Grounded Action

### 6-Stage Query Understanding Pipeline

| Stage | Name | What it does |
|:-----:|------|--------------|
| **1** | **Normalize** *(String Ingestion)* | Cleans case and punctuation in raw human input. *Next:* Unicode normalization and linguistic lemmas. |
| **2** | **Concept Resolution** *(Concepts, Not Strings)* | Matches exact labels, synonyms, and fuzzy variants to resolve inputs into unambiguous, persistent URIs. *Next:* vector embeddings. |
| **3** | **Confidence Policy** *(Tri-State Guardrails)* | Evaluates certainty. High-confidence concepts auto-resolve, medium-confidence concepts come with a stated assumption, and low-confidence concepts are disambiguated by asking the user. |
| **4** | **Bounded Expansion** *(Constrained Traversal)* | Traverses ontology relationships (such as `narrower`, `broader`, `related`), strictly capped at 1 to 2 hops. |
| **5** | **Scoped Retrieval** *(Graph Narrows)* | Uses the graph around the resolved concepts to bound what may be retrieved. *Next:* vector and keyword engines rank text chunks within it. |
| **6** | **Context Packaging** *(Token-Budgeted Grounding)* | Compiles verbalized concepts, approved facts, and the passages behind them into token-budgeted prompts, with a receipt of what was used. *Next:* PROV-O receipts. |

```text
User query
   │
   ▼
[1] Normalize ──► [2] Concept Resolution ──► [3] Confidence Policy
                                                   │
                     ┌─────────────────────────────┼───────────────────────┐
                     ▼                             ▼                       ▼
                auto-resolve                state assumption          ask the user
                     │                             │
                     └──────────────┬──────────────┘
                                    ▼
                          [4] Bounded Expansion (1–2 hops)
                                    ▼
                          [5] Scoped Retrieval (graph filters; vector ranking next)
                                    ▼
                          [6] Context Packaging (concepts + facts + receipt)
                                    ▼
                             Grounded agent action
```

---

## SenseGraph Design Principles

### Concepts, Not Strings
Everything resolves to persistent URIs. No more ambiguity between "ATM" (the machine) and "ATM" (the mode).

### Graph Narrows, Vectors Rank
Ontology graphs define strict, deterministic boundaries. *Next:* vector search ranks the best matches within them.

### Bounded and Explainable
Predictable, shallow-hop traversals with explicit reasoning paths eliminate runaway hallucinations.

### Humans Own the Vocabulary
Domain curators have final approve/deny control. *Next:* LLMs suggest synonyms and mappings for them to review.

### Close the Loop
*Next:* failed query resolutions and unmapped phrases automatically queue up to expand future vocabulary.

### Traceable and Versioned
Every concept retrieved carries its reference and version, and every run leaves a receipt.

---

[![SenseGraph 6-Stage Pipeline](../assets/openagi-semantics-sensegraph.png)](https://go.openagistack.com)

---

## Why SenseGraph

| Without SenseGraph | With SenseGraph |
|--------------------|-----------------|
| Matches strings and hopes for the best | Resolves concepts to persistent URIs |
| Search space is the whole corpus | Search space is narrowed by the graph first |
| Unbounded, hard-to-audit reasoning | 1 to 2 hop traversals with explicit paths |
| Vocabulary drifts silently | Curators approve every release |
| Misses are lost | *Next:* misses feed the vocabulary backlog |
| Answers without receipts | Concept references, versions, and a receipt for every run |

---

## Learn More

Product page: [openagistack.com](https://go.openagistack.com)

[![SenseGraph 6-Stage Pipeline](../assets/openagi-stack-business-context.png)](https://go.openagistack.com)

---

**Open AGI Stack SenseGraph** · Semantic Intelligence for enterprise AI

</div>
