# Evidences: Data Loading, Preparation, and Analysis

This document records the executed results from notebook sections through **1.3.3 Compare Document Similarity**. Dataset and source paths are shown relative to the repository root.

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

#### 10 Most Frequently Occurring Words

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

#### 10 Least Frequently Occurring Words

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
