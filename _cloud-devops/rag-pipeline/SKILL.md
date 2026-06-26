---
name: rag-pipeline
description: >
  RAG data pipeline engineering: document parsing, semantic chunking, indexing,
  retrieval strategy, evaluation, and knowledge update loop. Based on Chapter 21
  of "大模型數據工程". Use when building RAG systems, optimizing document retrieval,
  designing chunking strategies, or troubleshooting retrieval failures.
version: 1.0.0
author: energy-team
category: data-engineering
tags: [rag, retrieval, vector-search, document-engineering, chunking, indexing]
---

# RAG Data Pipeline

Build reliable RAG systems through data engineering, not just model selection.

## Core Principle

RAG failures are rarely model failures. They are **data pipeline failures** that compound across stages:

```
Document → Parse → Clean → Chunk → Index → Retrieve → Generate
   P        C        S       I       R         LLM
```

Each stage can introduce irreversible information loss. A chunking error at stage S cannot be fixed by a better retriever at stage R.

## RAG Error Accumulation Model

```
Total_Error = E_parse + E_clean + E_chunk + E_index + E_retrieve + E_generate
```

- Errors compound: early-stage problems amplify downstream
- "The answer exists in the document but the system can't find it" = pipeline failure
- The longer the chain, the more critical process quality becomes

## Stage 1: Document Parsing (P)

**Goal:** Extract structured content, not just raw text.

| Document Type | Key Challenge | Recommended Approach |
|---|---|---|
| PDF with tables | Table structure lost in text extraction | Layout analysis + table-to-HTML |
| Scanned documents | OCR errors, layout destroyed | OCR + structure reconstruction |
| HTML/web pages | Boilerplate, ads, navigation noise | DOM-based extraction, content detection |
| Building drawings/plans | Spatial relationships | Vector extraction + metadata tagging |

**Rules:**
- Never strip all formatting — headings, lists, tables carry semantic structure
- Preserve metadata: document title, section hierarchy, page numbers
- Log parse failures separately for pipeline monitoring

## Stage 2: Cleaning (C)

**Goal:** Remove noise without removing signal.

- Remove boilerplate, navigation, ads, footer/header repetition
- Normalize encoding, fix OCR artifacts
- Deduplicate near-identical documents (MinHash LSH)
- **Do NOT remove numbers, technical terms, or domain-specific abbreviations**

## Stage 3: Chunking / Splitting (S)

This is where most RAG systems fail. Bad chunking = broken retrieval.

### Anti-patterns (DO NOT DO)
- Fixed-length chunking (e.g., 500 tokens) — breaks mid-sentence, loses context
- Chunk by page — a concept may span pages
- No overlap — boundary terms get lost

### Best Practices

| Strategy | When to Use | Implementation |
|---|---|---|
| Semantic chunking | General knowledge docs | Split at heading/paragraph boundaries |
| Recursive splitting | Hierarchical docs (laws, specs) | Split by section → subsection → paragraph |
| Contextual overlap | Technical docs | Add N tokens of overlap between chunks |
| Table-aware | Documents with tables | Keep table + header together as one chunk |

### Chunk Metadata (ALWAYS include)

```python
chunk = {
    "chunk_id": "doc_001_sec_3_p2",
    "document_id": "NTU_Energy_Code_2024",
    "section_path": ["Chapter 3", "3.2 HVAC Requirements"],
    "content": "...",
    "chunk_type": "paragraph | table | list | heading",
    "token_count": 342,
    "overlap_with_previous": 50,
    "source_page": 15,
    "metadata": {
        "building_type": "office",
        "system": "AHU",
        "regulation": "EEWH",
    }
}
```

## Stage 4: Indexing (I)

### Embedding Selection

| Scenario | Recommended | Why |
|---|---|---|
| General retrieval | text-embedding-3-small / bge-large | Good balance of speed/quality |
| Domain-specific | Fine-tuned embeddings on domain corpus | Better domain vocabulary |
| Multi-modal | CLIP-based (image+text) | Cross-modal retrieval |

### Index Types

- **Dense vector index** (FAISS, Qdrant, Milvus) — semantic similarity
- **Sparse index** (BM25, SPLADE) — keyword/exact match
- **Hybrid** (dense + sparse + rerank) — best of both worlds

### Rule of Thumb
- Always start with hybrid search
- Use metadata filters to narrow results before reranking
- Cache frequent queries

## Stage 5: Retrieval Strategy (R)

### Multi-stage Retrieval

```
User Query
    ↓
Stage 1: Coarse retrieval (top-100, dense + sparse fusion)
    ↓
Stage 2: Reranking (top-10, cross-encoder or LLM-based)
    ↓
Stage 3: Context assembly (deduplicate, diversify, trim to token budget)
```

### Query Enhancement

- **Query expansion:** Add synonyms, domain terms
- **HyDE:** Generate hypothetical answer, search with that instead
- **Metadata pre-filtering:** Filter by building_type, system, date range before vector search

## Stage 6: Evaluation

### RAG-Specific Metrics

| Metric | What It Measures | Target |
|---|---|---|
| Recall@K | Did the right chunk get retrieved? | > 0.85 |
| MRR | How high is the correct chunk ranked? | > 0.7 |
| Faithfulness | Does the answer stick to retrieved context? | > 0.9 |
| Answer Relevancy | Does the answer address the question? | > 0.8 |
| Context Precision | Are retrieved chunks relevant? | > 0.75 |

### Evaluation Pipeline

```python
def evaluate_rag_pipeline(test_cases: list[dict]) -> dict:
    results = []
    for case in test_cases:
        retrieved = retrieve(case["query"], top_k=5)
        answer = generate(case["query"], context=retrieved)
        results.append({
            "recall": case["relevant_chunk_id"] in [r["id"] for r in retrieved],
            "faithfulness": check_faithfulness(answer, retrieved),
            "answer_correct": answer_matches(answer, case["expected_answer"]),
        })
    return aggregate_metrics(results)
```

## Knowledge Update Loop

```
New document → Parse → Chunk → Index
                    ↓
              Diff detection (what changed?)
                    ↓
              Incremental index update
                    ↓
              Regression test on affected queries
```

- Never rebuild the entire index for small updates
- Version your index — ability to rollback
- Track which chunks are "stale" (not retrieved in N days, or superseded by newer docs)

## Practical Checklist

1. [ ] Document types cataloged with appropriate parsers
2. [ ] Chunking strategy tested with recall@K evaluation
3. [ ] Metadata schema defined and consistently applied
4. [ ] Hybrid retrieval (dense + sparse) configured
5. [ ] Reranker deployed and tuned
6. [ ] Evaluation pipeline running on weekly cadence
7. [ ] Knowledge update process documented with rollback plan
8. [ ] Query log analysis feeding back into chunking improvements
