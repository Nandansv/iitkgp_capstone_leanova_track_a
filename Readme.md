# Logistics Operations RAG Assistant

**Group:** Leanova
**Mentor:** Vamsi Nandan Sale
**Members:** Annada Gumansingh, Satya Sridhara Manikumar Vadlamani, Prabaharan B, Gongati VidyaSagarReddy, Sandeep Chiluveru, Vamsi Nandan Sale

## Team status
Status: ⬜ Not started · 🟨 In progress · 🟥 Blocked · ✅ Done

| # | Task | Marks | Owner | Status | Last updated | Notes / blockers |
|---|---|---|---|---|---|---|
| 1 | Setup, data loading and cleaning | 12 | Vamsi Nandan S | ✅ | 2026-12-30 | All 10 source files verified readable and non-empty |
| 2 | Lengths, word frequencies, TF-IDF similarity | 16 | Vamsi Nandan S | ✅ | 2026-12-30 | Analysis results recorded in Evidences.md |
| 3 | Chunking, embeddings, Chroma | 28 | Vamsi Nandan S | ✅ | 2026-12-30 | 79 chunks embedded and stored in Chroma |
| 4 | RAG chain and source display | 19 | Vamsi Nandan S | ✅ | 2026-12-30 | Ollama answer and retrieved sources verified |
| 5 | Evaluation and unsupported question | 20 | Vamsi Nandan S | ✅ | 2026-12-30 | 5 supported questions; 100% expected-source recall; unsupported query abstained |
| 6 | Conclusions and limitations | 5 | Vamsi Nandan S | ✅ | 2026-12-30 | Findings and limitations documented |
| 7 | Merge, full re-run and submission | | Vamsi Nandan S | 🟨 | 2026-12-30 | Final merge and submission are not yet verified |

## Overview
A Retrieval-Augmented Generation (RAG) assistant for AeroVelo Logistics Global, a fictional organisation. It retrieves relevant passages from company documents and generates answers grounded in them, showing the source filenames. It provides information only and does not execute business transactions.

## Dataset
10 files (9 Markdown, 1 PDF) covering compliance, finance, governance, HR, legal, operations and supply chain. The regional governance matrix appears in both Markdown and PDF.

The dataset and assignment PDF are supplied separately and are not tracked in this repository. Obtain them from the course's authorized source.

## Workflow
1. Load documents with filename, category, file type and source path metadata
2. Clean whitespace without changing meaning
3. Analyse document lengths, word frequencies and TF-IDF cosine similarity
4. Split into chunks (800 characters, 120 overlap)
5. Embed with `sentence-transformers/all-MiniLM-L6-v2` and store in a persistent Chroma collection, `logistics_rag`
6. Retrieve 4 chunks and answer with `llama3.2:3b` (Ollama, temperature 0)
7. Evaluate 5 supported questions and 1 unsupported question

## Project structure
```
.
├── .gitignore
├── dataset/ (local input; ignored by Git)
│   ├── compliance/
│   ├── finance/
│   ├── governance/
│   ├── hr/
│   ├── legal/
│   ├── operations/
│   ├── pdfs/
│   └── supply_chain/
├── Evidences.md
├── Logisitic_Operation_RAG Leanova.ipynb
└── Readme.md
```

## Setup
1. Install [Ollama](https://ollama.com), then run `ollama pull llama3.2:3b`.
2. Use Python 3.12.13 (Python 3.15 is not supported by the current dependency set) and create the project virtual environment:
```bash
python3.12 -m venv .venv
source .venv/bin/activate
python -m pip install --upgrade pip
python -m pip install jupyter ipykernel pandas matplotlib tqdm pypdf nltk scikit-learn \
  langchain langchain-core langchain-community langchain-text-splitters \
  langchain-huggingface langchain-chroma sentence-transformers langchain-ollama
```
3. Select the `.venv` Python 3.12.13 interpreter/kernel in VS Code, then download the stop words:
```bash
python -c "import nltk; nltk.download('stopwords')"
```

## How to run
1. Obtain the dataset from the course's authorized source and extract it into `dataset/` beside the notebook, preserving the subfolders.
2. Open `Logisitic_Operation_RAG Leanova.ipynb` and run all cells from top to bottom.
3. Before re-indexing, clear the `logistics_rag` collection to avoid duplicate vectors.

## Results
Recorded from a full notebook run (Python 3.13.16) with the local Chroma index and Ollama model:

| Measure | Value |
|---|---|
| Number of chunks | 79 |
| Average answer similarity | 0.724 |
| Average retrieval similarity | 0.587 |
| Expected source retrieved | 100% (5/5 questions) |
| Unsupported question handled correctly | Yes (abstention detected by phrase match) |

## Limitations
- Similarity scores are diagnostic only, not accuracy or proof of grounding.
- The duplicate governance matrix may take up more than one of the 4 retrieved chunks.
- Answer wording and speed depend on the environment.
- The assistant has no connection to live logistics systems.
- Citations can be wrong: the emergency procurement answer had the right facts but credited LEG-GDPR-007 instead of FIN-AUTH-101.

_Add any failures you observe during testing._