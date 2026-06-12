# Domain RAG Chatbot

A Retrieval-Augmented Generation chatbot specialized for a specific document corpus, with a built-in evaluation harness to measure retrieval quality and answer faithfulness — not just a "wrapper around an LLM."

## Problem Statement

Generic LLMs don't have access to domain-specific or private documents (e.g., course materials, internal docs, legal/medical references). RAG solves this by retrieving relevant chunks from a custom knowledge base and grounding the LLM's answer in that retrieved context. This project builds a full RAG pipeline — ingestion, chunking, embedding, retrieval, reranking, generation — plus an evaluation suite (using RAGAS or a custom framework) to *prove* the system retrieves relevant context and reduces hallucination, rather than just demoing it.

## Architecture

```
Documents (PDF/Text/Markdown)
    |
    v
[Chunking] -- split into overlapping chunks
    |
    v
[Embedding Model] -- convert chunks to vectors
    |
    v
[Vector Database] -- store embeddings (Chroma/FAISS/Pinecone)
    |
    v
User Query --> [Embed Query] --> [Retrieve Top-K Chunks] --> [Rerank]
    |
    v
[LLM Generation] -- answer grounded in retrieved chunks, with citations
    |
    v
[Evaluation Layer] -- RAGAS metrics: faithfulness, answer relevancy, context precision/recall
```

## Tech Stack

- **Vector DB**: Chroma (local, free) — swappable to FAISS for benchmarking
- **Embeddings**: sentence-transformers (open-source) or OpenAI/Anthropic embeddings
- **Reranking**: Cross-encoder reranker (e.g., bge-reranker)
- **LLM**: Claude API
- **Evaluation**: RAGAS framework
- **Backend**: FastAPI
- **Frontend**: Simple chat UI (React or Streamlit)

## Domain Corpus (To Be Decided)

Candidates: GTU exam papers/syllabus docs, technical documentation set, or a personal knowledge base of ML papers. Decision should be made based on what produces the most *demonstrable* and *evaluable* results.

## Project Status

🟡 **Planning / Early Development** — architecture defined, corpus not yet selected, no code written.

## Setup (Planned)

```bash
git clone <repo-url>
cd domain-rag-chatbot
python -m venv venv
source venv/bin/activate
pip install -r requirements.txt
python src/ingest.py --docs ./data/raw
python src/app.py
```

## Roadmap

- [ ] Select and prepare domain corpus
- [ ] Implement chunking strategy (test fixed-size vs semantic chunking)
- [ ] Build embedding + vector store pipeline
- [ ] Implement retrieval + reranking
- [ ] Build generation step with citation formatting
- [ ] Create evaluation question set (20-30 Q&A pairs with ground truth)
- [ ] Run RAGAS evaluation, document baseline metrics
- [ ] Experiment with chunking/retrieval parameters, document improvement in metrics
- [ ] Build minimal chat frontend

## What I'd Improve With More Time

- Hybrid search (keyword + semantic) for queries with specific terms/codes
- Query rewriting/expansion step before retrieval
- Multi-turn conversation memory with context-aware retrieval

## License

MIT
