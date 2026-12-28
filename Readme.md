# Logistics Operations RAG Assistant

**Group:** Leanova
**Mentor:** Vamsi Nandan Sale
**Members:** Annada Gumansingh, Satya Sridhara Manikumar Vadlamani, Prabaharan B, Gongati VidyaSagarReddy, Sandeep Chiluveru, Vamsi Nandan Sale

## Team status
Status: ⬜ Not started · 🟨 In progress · 🟥 Blocked · ✅ Done

| # | Task | Marks | Owner | Status | Last updated | Notes / blockers |
|---|---|---|---|---|---|---|
| 1 | Setup, data loading and cleaning | 12 | Vamsi Nandan S| ⬜ | | |
| 2 | Lengths, word frequencies, TF-IDF similarity | 16 | Manikumar V| ⬜ | | |
| 3 | Chunking, embeddings, Chroma | 28 | Prabaharan B | ⬜ | | |
| 4 | RAG chain and source display | 19 | Gumansingh Annada| ⬜ | | |
| 5 | Evaluation and unsupported question | 20 | Sagar | ⬜ | | |
| 6 | Conclusions and limitations | 5 | Sandeep C| ⬜ | | |
| 7 | Merge, full re-run and submission | Sandeep C | | ⬜ | | |

## Overview
A Retrieval-Augmented Generation (RAG) assistant for AeroVelo Logistics Global, a fictional organisation. It retrieves relevant passages from company documents and generates answers grounded in them, showing the source filenames. It provides information only and does not execute business transactions.

## Dataset
10 files (9 Markdown, 1 PDF) covering compliance, finance, governance, HR, legal, operations and supply chain. The regional governance matrix appears in both Markdown and PDF.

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
├── .vscode/
│   └── settings.json
├── AeroVelo Logistics Global/
│   ├── compliance/
│   │   └── SOP-COM-015_Regulatory_Breach_Report.md
│   ├── finance/
│   │   └── FIN-AUTH-101_Authorization_Framework.md
│   ├── governance/
│   │   └── RGM-2026_Regional_Governance_Matrix.md
│   ├── hr/
│   │   ├── HR-POL-030-EMEA_Remote_Work.md
│   │   └── HR-POL-030_Remote_Work_US.md
│   ├── legal/
│   │   └── LEG-GDPR-007_Supplier_Data_Processing.md
│   ├── operations/
│   │   └── OP-204_Incident_Management_v4.md
│   ├── pdfs/
│   │   └── RGM-2026_Regional_Governance_Matrix.pdf
│   └── supply_chain/
│       ├── AVL-PUR-012_Supplier_Qualification.md
│       └── BOM-FLT-H2NEX.md
├── Evidences.md
├── Logistics_Operations_RAG_Assistant_Starter.ipynb
├── RAG Assignment-Logistics Operations Assistant.pdf
└── Readme.md
```

## Setup
1. Install [Ollama](https://ollama.com), then run `ollama pull llama3.2:3b`.
2. Use Python 3.12 (Python 3.15 is not supported by the current dependency set) and create a virtual environment:
```bash
python3.12 -m venv .venv-py312
source .venv-py312/bin/activate
python -m pip install --upgrade pip
python -m pip install jupyter ipykernel pandas matplotlib tqdm pypdf nltk scikit-learn \
  langchain langchain-core langchain-community langchain-text-splitters \
  langchain-huggingface langchain-chroma sentence-transformers langchain-ollama
```
3. Select the `.venv-py312` Python 3.12 interpreter/kernel in VS Code, then download the stop words:
```bash
python -c "import nltk; nltk.download('stopwords')"
```

## How to run
1. Keep `AeroVelo Logistics Global/` beside the notebook, preserving its subfolders.
2. Open `Logistics_Operations_RAG_Assistant_Starter.ipynb` and run all cells from top to bottom.
3. Before re-indexing, clear the `logistics_rag` collection to avoid duplicate vectors.

## Results
_Fill in after running the notebook._

| Measure | Value |
|---|---|
| Number of chunks | |
| Average answer similarity | |
| Average retrieval similarity | |
| Unsupported question handled correctly | |

## Limitations
- Similarity scores are diagnostic only, not accuracy or proof of grounding.
- The duplicate governance matrix may take up more than one of the 4 retrieved chunks.
- Answer wording and speed depend on the environment.
- The assistant has no connection to live logistics systems.

_Add any failures you observe during testing._