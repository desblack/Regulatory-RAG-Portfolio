# Regulatory RAG Portfolio

Three retrieval-augmented generation systems built on a shared core, demonstrating that one well-designed RAG architecture serves any regulated industry where institutional knowledge lives in controlled documents.

> **Note for recruiters and hiring managers:** This repository contains reference implementations for portfolio review. Production tuning, evaluation refinements, and proprietary prompt engineering are maintained separately. Available for technical walkthrough during interview processes under appropriate confidentiality.

## What's in This Portfolio

| Project | Description | Demonstrates |
|---|---|---|
| `pharma-rag/` | Pharmaceutical regulatory RAG (FDA, EMA, MHRA, ICH) | Domain-specific RAG with all three production upgrades |
| `rail-rag/` | Passenger rail regulatory RAG (FRA, NORAC, GCOR) | Same architecture applied to a safety-critical operating domain |
| `unified-rag/` | Cross-domain RAG with auto-detection and metadata filtering | Architectural reuse — one system, multiple regulated industries |
| `shared/` | Reusable core, evaluation harness, and Streamlit frontend | Senior-level code organization |
| `knowledge-guides/` | Reference material on RAG and on AI architect roles | Interview preparation depth |
| `CHANGES.md` | Per-project differences and what was added | Engineering transparency |

## The Three Production Upgrades

All three projects implement the upgrades that separate production RAG from tutorial RAG. All three live in the shared module so every project benefits automatically.

**Hybrid search.** Dense semantic search alongside BM25 keyword search, combined via reciprocal rank fusion. Catches queries with exact regulatory citations that semantic search alone misses.

**Cross-encoder re-ranking.** A second-stage neural model re-scores the candidate set with much higher precision than vector similarity allows. Typically moves context precision from ~0.65 to ~0.85.

**Confidence-gated refusal.** Below a calibrated threshold, the system refuses to answer rather than guessing. The single most important behavior in any regulated-industry RAG.

## Quick Tour

```
regulatory-rag-portfolio/
├── README.md                       ← You are here
├── CHANGES.md                      ← Per-project differences explained
├── shared/                         ← Reusable code across all three projects
│   ├── rag_core.py                 ← Embedding, retrieval, ranking, generation
│   ├── evaluate.py                 ← Ragas evaluation harness
│   └── streamlit_app.py            ← Web frontend (one app, three projects)
├── pharma-rag/                     ← Pharmaceutical regulatory RAG
│   ├── ingest.py                   ← Document ingestion pipeline
│   ├── query.py                    ← Query pipeline with all three upgrades
│   ├── server.py                   ← FastAPI REST endpoint
│   ├── eval_runner.py              ← Run Ragas evaluation
│   ├── test_set_pharma.json        ← 10 evaluation questions + ground truth
│   ├── requirements.txt
│   └── README.md
├── rail-rag/                       ← Passenger rail regulatory RAG
│   ├── ingest.py
│   ├── query.py
│   ├── server.py
│   ├── eval_runner.py
│   ├── test_set_rail.json
│   ├── requirements.txt
│   └── README.md
├── unified-rag/                    ← Cross-domain RAG
│   ├── ingest.py
│   ├── query.py
│   ├── server.py
│   ├── eval_runner.py
│   ├── test_set_unified.json
│   ├── requirements.txt
│   └── README.md
└── knowledge-guides/               ← Reference material
    ├── RAG_KNOWLEDGE_GUIDE.md      ← What you need to know about RAG
    └── AI_ROLES_KNOWLEDGE_GUIDE.md ← AI architect / engineer / ML engineer roles
```

## Get It Running in Under an Hour

```bash
# 1. Install Ollama and pull models
# Visit https://ollama.com to install for your OS, then:
ollama pull nomic-embed-text     # Embedding model
ollama pull qwen3:14b            # Local generation model

# 2. Set up Python environment
python -m venv venv
source venv/bin/activate         # Or `venv\Scripts\activate` on Windows

# 3. Install dependencies for the project you want to run first
cd pharma-rag
pip install -r requirements.txt

# 4. Place regulatory PDFs in the documents folder
mkdir -p documents/pharma
# Download FDA, EMA, MHRA, etc. PDFs from public sources
# Place them in documents/pharma/

# 5. Ingest the corpus (one-time, ~5-15 minutes)
python ingest.py

# 6. Test the pipeline
python query.py

# 7. (Optional) Launch the API
uvicorn server:app --reload --port 8000

# 8. (Optional) Launch the web frontend in another terminal
cd ..
PROJECT=pharma RAG_API_URL=http://localhost:8000 streamlit run shared/streamlit_app.py

# 9. (Optional) Run Ragas evaluation
cd pharma-rag
python eval_runner.py
```

Repeat for `rail-rag/` and `unified-rag/` as desired.

## Why This Portfolio

Most RAG portfolio projects target a single domain and stop after basic retrieval. This portfolio is structured to demonstrate three things that hiring managers actually want to see:

**Architectural thinking.** The shared module shows that I separate reusable infrastructure from domain-specific configuration. Three projects share one core because the architecture generalizes.

**Production discipline.** Hybrid retrieval, cross-encoder re-ranking, confidence-gated refusal, Ragas evaluation, rate limiting, and cost ceilings are all wired in. None of them are theoretical.

**Domain credibility.** I have spent years working in regulated industries — teaching 49 CFR Part 213, NORAC, MW-1000, and Roadway Worker Protection at Amtrak, and applying GxP data integrity principles in pharmaceutical work. The corpora are the regulations I have actually worked with. The prompts and refusal behaviors are calibrated to the failure modes I have actually seen.

## Roles This Portfolio Targets

AI Solution Architect, Technical Architect, Enterprise Architect, AI Engineer, ML Engineer, and AI Consultant roles — particularly at organizations in pharmaceutical, life sciences, medical device, transportation, financial services, or other regulated industries where citation, traceability, and graceful refusal are non-negotiable.

## Contact

- **LinkedIn:** https://www.linkedin.com/in/desarael-black/
- **Email:** desaraelblack@yahoo.com 
- **Available for:** technical walkthroughs, deep-dive interviews, consulting engagements

---

*Portfolio project. The implementation files in this repository demonstrate the architecture. Production deployments use additional proprietary tuning and evaluation data not published here.*
