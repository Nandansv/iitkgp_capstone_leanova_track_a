# Evidences: Data Loading, Preparation, Analysis, and RAG Evaluation

This document records the verified results from notebook sections through **4.1.1 Summarise Findings and Limitations**. Dataset and source paths are shown relative to the repository root.

## 1.1 Data Understanding

The dataset contains documents from AeroVelo Logistics Global covering different operational and business functions.

The documents are organised into:

| Folder | Document Type |
|---|---|
| `compliance` | Regulatory and compliance documents |
| `finance` | Financial authorisation and procurement documents |
| `governance` | Regional governance information |
| `hr` | Human resources policies |
| `legal` | Legal and supplier data-processing documents |
| `operations` | Logistics incident management procedures |
| `pdfs` | Documents available in PDF format |
| `supply_chain` | Supplier qualification and Bill of Materials information |

The dataset contains Markdown (`.md`) and PDF (`.pdf`) files. The documents are loaded as LangChain document objects with filename, business category, file type, and source-path metadata.

## 1.2 Load and Preprocess the Data

### 1.2.1 Load Logistics Documents

The notebook located the dataset at:

```text
Dataset folder: dataset
```

The loading step produced:

```text
Loaded 10 logistics documents
business_category
hr              2
supply_chain    2
governance      2
compliance      1
finance         1
legal           1
operations      1
file_type
.md     9
.pdf    1
```

The governance matrix PDF is categorized as `governance`; its `.pdf` file type remains available to distinguish it from the Markdown version.

All 10 source files were checked. Markdown files were read and the PDF text was extracted; each contained non-empty text.

| Source path | Category | Type | Extracted characters |
|---|---|---|---:|
| `dataset/compliance/SOP-COM-015_Regulatory_Breach_Report.md` | compliance | `.md` | 2,991 |
| `dataset/finance/FIN-AUTH-101_Authorization_Framework.md` | finance | `.md` | 5,087 |
| `dataset/governance/RGM-2026_Regional_Governance_Matrix.md` | governance | `.md` | 4,979 |
| `dataset/hr/HR-POL-030-EMEA_Remote_Work.md` | hr | `.md` | 5,612 |
| `dataset/hr/HR-POL-030_Remote_Work_US.md` | hr | `.md` | 3,962 |
| `dataset/legal/LEG-GDPR-007_Supplier_Data_Processing.md` | legal | `.md` | 4,738 |
| `dataset/operations/OP-204_Incident_Management_v4.md` | operations | `.md` | 4,152 |
| `dataset/pdfs/RGM-2026_Regional_Governance_Matrix.pdf` | governance | `.pdf` | 1,402 |
| `dataset/supply_chain/AVL-PUR-012_Supplier_Qualification.md` | supply_chain | `.md` | 2,841 |
| `dataset/supply_chain/BOM-FLT-H2NEX.md` | supply_chain | `.md` | 5,069 |

The first loaded document was inspected successfully:

```text
{'file_name': 'SOP-COM-015_Regulatory_Breach_Report.md', 'business_category': 'compliance', 'file_type': '.md', 'source': 'dataset/compliance/SOP-COM-015_Regulatory_Breach_Report.md'}
```

Text sample:

```markdown
# AeroVelo Logistics Global — Regulatory Breach Reporting

**Document ID:** SOP-COM-015
**Version:** 2.0 (Current)
**Effective Date:** 2025-03-01
**Classification:** Internal — Compliance Officers and Above
**Owner:** Global Compliance Directorate
**Approved By:** General Counsel and Board Risk Committee

---

## 1. Purpose

This procedure defines the reporting obligations, escalation timelines, and remediation requirements for regulatory breaches across all AVL operating jurisdictions.

## 2. Breach Classification

### Table 1: Regulatory Breach Severity Levels

| Level | Definition | Reporting Window | Mandatory Notification To |
|-------|-----------|-----------------|--------------------------|
| Critical | Potential criminal liability, >$1M in fines, or imminent safety risk | 2 hours from discovery | Regional VP, General Counsel, relevant regulator |
| Major | Civil penalty exposure $100K–$1M, or service suspension risk | 24 hours |
```

### 1.2.2 Clean and Normalise Document Text

The cleaning step removed unnecessary whitespace and line-ending inconsistencies while preserving document meaning and metadata.

```text
Cleaned 10 documents
Character count before cleaning: 40833
Character count after cleaning: 40731
```

Cleaned text sample:

```markdown
# AeroVelo Logistics Global — Regulatory Breach Reporting

**Document ID:** SOP-COM-015
**Version:** 2.0 (Current)
**Effective Date:** 2025-03-01
**Classification:** Internal — Compliance Officers and Above
**Owner:** Global Compliance Directorate
**Approved By:** General Counsel and Board Risk Committee

---

## 1. Purpose

This procedure defines the reporting obligations, escalation timelines, and remediation requirements for regulatory breaches across all AVL operating jurisdictions.

## 2. B
```

## 1.3 Exploratory Data Analysis

### 1.3.1 Analyse Document Lengths

```text
Average document length: 4073.10 characters
Maximum document length: 5599 characters
Minimum document length: 1393 characters
```

### 1.3.2 Analyse Word Frequencies

The analysis excluded English stop words and words containing only one character.

#### 20 Most Frequently Occurring Words

| Word | Frequency |
|---|---:|
| regional | 61 |
| remote | 53 |
| document | 46 |
| operations | 40 |
| avl | 36 |
| emea | 30 |
| logistics | 29 |
| work | 29 |
| must | 27 |
| incident | 27 |
| tier | 26 |
| global | 25 |
| compliance | 25 |
| hours | 24 |
| nex | 24 |
| annual | 22 |
| see | 21 |
| id | 20 |
| operating | 20 |
| within | 20 |

#### 20 Least Frequently Occurring Words

| Word | Frequency |
|---|---:|
| acceptable | 1 |
| acceptance | 1 |
| accesses | 1 |
| accessories | 1 |
| adaptation | 1 |
| additionally | 1 |
| adherence | 1 |
| administrative | 1 |
| affected | 1 |
| africa | 1 |
| aggregate | 1 |
| agvs | 1 |
| alc | 1 |
| allowed | 1 |
| alternative | 1 |
| amount | 1 |
| analyzes | 1 |
| ancillary | 1 |
| angeles | 1 |
| appendix | 1 |

### 1.3.3 Compare Document Similarity

TF-IDF vectors were generated for the cleaned documents, and cosine similarity was used to compare them.

#### TF-IDF Document Similarity Matrix

| Document | SOP-COM-015 | FIN-AUTH-101 | RGM-2026 MD | HR EMEA | HR US | LEG-GDPR-007 | OP-204 | RGM-2026 PDF | AVL-PUR-012 | BOM-FLT-H2NEX |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| SOP-COM-015_Regulatory_Breach_Report.md | 1.000 | 0.197 | 0.222 | 0.108 | 0.080 | 0.264 | 0.229 | 0.285 | 0.092 | 0.064 |
| FIN-AUTH-101_Authorization_Framework.md | 0.197 | 1.000 | 0.451 | 0.093 | 0.090 | 0.153 | 0.247 | 0.374 | 0.101 | 0.140 |
| RGM-2026_Regional_Governance_Matrix.md | 0.222 | 0.451 | 1.000 | 0.121 | 0.081 | 0.140 | 0.293 | 0.641 | 0.107 | 0.150 |
| HR-POL-030-EMEA_Remote_Work.md | 0.108 | 0.093 | 0.121 | 1.000 | 0.884 | 0.086 | 0.085 | 0.105 | 0.054 | 0.043 |
| HR-POL-030_Remote_Work_US.md | 0.080 | 0.090 | 0.081 | 0.884 | 1.000 | 0.063 | 0.077 | 0.076 | 0.050 | 0.046 |
| LEG-GDPR-007_Supplier_Data_Processing.md | 0.264 | 0.153 | 0.140 | 0.086 | 0.063 | 1.000 | 0.162 | 0.106 | 0.197 | 0.092 |
| OP-204_Incident_Management_v4.md | 0.229 | 0.247 | 0.293 | 0.085 | 0.077 | 0.162 | 1.000 | 0.204 | 0.090 | 0.147 |
| RGM-2026_Regional_Governance_Matrix.pdf | 0.285 | 0.374 | 0.641 | 0.105 | 0.076 | 0.106 | 0.204 | 1.000 | 0.058 | 0.104 |
| AVL-PUR-012_Supplier_Qualification.md | 0.092 | 0.101 | 0.107 | 0.054 | 0.050 | 0.197 | 0.090 | 0.058 | 1.000 | 0.511 |
| BOM-FLT-H2NEX.md | 0.064 | 0.140 | 0.150 | 0.043 | 0.046 | 0.092 | 0.147 | 0.104 | 0.511 | 1.000 |

#### Five Most Similar Document Pairs

```text
HR-POL-030-EMEA_Remote_Work.md — HR-POL-030_Remote_Work_US.md: 0.884
RGM-2026_Regional_Governance_Matrix.md — RGM-2026_Regional_Governance_Matrix.pdf: 0.641
AVL-PUR-012_Supplier_Qualification.md — BOM-FLT-H2NEX.md: 0.511
FIN-AUTH-101_Authorization_Framework.md — RGM-2026_Regional_Governance_Matrix.md: 0.451
FIN-AUTH-101_Authorization_Framework.md — RGM-2026_Regional_Governance_Matrix.pdf: 0.374
```

## 1.4 Document Creation and Chunking

The 10 cleaned documents were split into overlapping chunks of up to 800 characters, with 120 characters of overlap. Chunk metadata, including the source filename and business category, was preserved.

```text
Total documents: 10
Total chunks generated: 79
```

#### Chunks by Business Category

| Category | Chunks |
|---|---:|
| hr | 17 |
| supply_chain | 15 |
| governance | 13 |
| finance | 10 |
| legal | 9 |
| operations | 9 |
| compliance | 6 |

The first chunk retained the source metadata:

```text
{'file_name': 'SOP-COM-015_Regulatory_Breach_Report.md',
 'business_category': 'compliance',
 'file_type': '.md',
 'source': 'dataset/compliance/SOP-COM-015_Regulatory_Breach_Report.md',
 'start_index': 0}
```

## 2. Vector Database and RAG Chain Creation

### 2.1 Vector Embeddings and Database Creation

The embedding model was initialized as `sentence-transformers/all-MiniLM-L6-v2` on CPU with normalized embeddings. The Chroma collection `logistics_rag` was populated successfully and contains all 79 document chunks. Sample stored metadata confirmed that source filenames and categories were available in the collection.

```text
Successfully initialized embedding model: sentence-transformers/all-MiniLM-L6-v2
Persistent Chroma vector database populated and saved to ./chroma_db
Number of vectors stored in the 'logistics_rag' collection: 79
```

### 2.2 Create the RAG Chain

#### 2.2.1 Build the RAG Pipeline

The retriever was configured to return four chunks per question. A context formatter adds each retrieved chunk's source filename and category. The prompt instructs the model to answer only from the supplied context and to say when the documents do not provide enough information.

The chain initialized with Ollama's `llama3.2:3b` model at temperature 0:

```text
Retriever initialized with k=4
Using ChatOllama for RAG LLM ... model='llama3.2:3b' temperature=0.0
RAG chain initialized successfully
```

#### 2.2.2 Generate Answers and Display Sources

The example question was:

> What are the reporting timelines for critical regulatory breaches?

The recorded model answer was:

> According to SOP-COM-015, if the breach is classified Critical (Level 1), the two-hour internal reporting window applies in parallel with the 72-hour regulatory window.

The notebook also made a direct Ollama probe and received `OLLAMA_HOST_OK`, confirming that the configured model call completed. The answer cell printed `rag_llm.base_url` as `None`; `ChatOllama` uses its default local Ollama endpoint when no base URL is explicitly set.

Retrieved source documents displayed by the notebook:

```text
- SOP-COM-015_Regulatory_Breach_Report.md (compliance)
- LEG-GDPR-007_Supplier_Data_Processing.md (legal)
- LEG-GDPR-007_Supplier_Data_Processing.md (legal)
- OP-204_Incident_Management_v4.md (operations)
```

The answer above is the recorded model output, not an independent verification of its factual accuracy. The repeated legal source reflects two of the four retrieved chunks.

## 3. RAG Evaluation

Five supported logistics questions were evaluated using the local Ollama model and the persisted Chroma collection. Each expected source was present among the four retrieved chunks.

| Evaluation question | Answer/reference cosine similarity | Best context/reference cosine similarity | Expected source retrieved |
|---|---:|---:|---|
| Critical regulatory breach reporting deadline and recipients | 0.843 | 0.543 | Yes |
| Tier-3 incident notification recipients and deadline | 0.748 | 0.704 | Yes |
| Strategic supplier qualification and audit requirements | 0.778 | 0.567 | Yes |
| Supplier Data Processing Agreement timing | 0.798 | 0.664 | Yes |
| Approval for emergency procurement of $5,001–$50,000 | 0.451 | 0.460 | Yes |
| **Average** | **0.724** | **0.587** | **100% source recall** |

Read against their references, all five generated answers contain the correct facts. The emergency procurement answer scored lowest and credited LEG-GDPR-007, although its rules come from FIN-AUTH-101. The notebook shows every generated answer beside its reference.

These results come from a full run with Python 3.13.16 and `llama3.2:3b`. Scores can vary between machines, even at temperature 0.

The unsupported question asked for yesterday's exact Los Angeles fleet fuel consumption. The model replied that it did not have enough information in the provided context and did not invent a value. The notebook's `Abstention detected: True` result is a phrase-match heuristic; it is not a comprehensive factuality check.

## 4. Conclusion

The source audit found 10 readable, non-empty logistics documents. The notebook cleaned and analyzed these documents, created 79 overlapping chunks, persisted their embeddings in Chroma, and generated an answer with source references using Ollama's `llama3.2:3b`. In the five-question evaluation, all expected source files were retrieved, with average answer/reference and best context/reference cosine similarities of 0.724 and 0.587. The unsupported-query test produced an abstention.

Similarity scores are diagnostic only and do not establish correctness or grounding. Retrieved chunks can repeat a source, the source collection may be incomplete or outdated, and the assistant is not connected to live logistics systems. Verify consequential answers against the cited controlled documents.
