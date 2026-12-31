# Capstone plan: Track A

Source: `docs/project.txt`. Goal: adapt a small open model (8B or less) to one enterprise domain, prove it improved, and serve it.

The schedule runs 28 days, with day 1 a Monday. Days are calendar days, so 6–7, 13–14, 20–21 and 27–28 are weekends. "Needs" lists what must finish first.

## Decide first

| Decision | By | Suggested default |
|---|---|---|
| Start date | Before day 1 | A Monday |
| Domain | Day 1 | Bank KYC query handling: it is regulated, and rules and guidance are published. Check licences in 1.2.1 |
| Who takes which role | Day 1 | One person per role below |
| Base model | Day 3 | Qwen2.5-7B-Instruct, if licence and memory checks pass |
| Teacher model for synthetic data | Day 2 | Any larger model whose terms allow training on its output |
| Quantisation: required or stretch? | Week 1, ask the instructor | Treat as required. The brief lists it as a Week 4 build item but also calls it a stretch goal |

## Timetable

| Task | Days | Owners | Team hours |
|---|---|---|---|
| 1.1 Set-up and scope | 1–3 | All | 13.5 |
| 1.2 Dataset | 1–6 | DATA, RAG, DOCS | 14.5 |
| 1.3 Baseline | 3–7 | TUNE, EVAL | 9.5 |
| 1.4 Early starts for later weeks | 2–6 | TUNE, RAG, SERVE, DOCS | 10 |
| 2.1 Training runs | 8–14 | All | 19 |
| 2.2 Judge and red-team preparation | 8–14 | DATA, EVAL, DOCS | 6.5 |
| 2.3 RAG preparation | 8–14 | DATA, RAG | 9 |
| 2.4 Serving preparation | 8–14 | SERVE | 6 |
| 2.5 Documentation | 8–14 | DATA, DOCS | 3.5 |
| 3.1 RAG layer | 15–18 | RAG, DOCS | 8.5 |
| 3.2 System comparison | 18–21 | DATA, TUNE, EVAL | 10 |
| 3.3 Export and performance | 15–21 | TUNE, SERVE | 9 |
| 3.4 Red-team dry run | 15–21 | DATA, EVAL | 3 |
| 3.5 Report | 15–21 | DOCS | 5 |
| 3.6 DPO (optional, only if approved at Gate 2) | 15–18 | DATA, TUNE | 5 |
| 4.1 Deployed endpoint | 22–26 | TUNE, RAG, SERVE | 10 |
| 4.2 Red-team and final check | 25–26 | DATA, EVAL | 6 |
| 4.3 Model card | 22–26 | DATA, EVAL | 4 |
| 4.4 Report | 22–27 | All | 16 |
| 4.5 Demo and hand-in | 25–27 | All | 10 |

Gate reviews add 3 team hours a week.

## Hours per person

| Role | Responsibility | Week 1 | Week 2 | Week 3 | Week 4 | Total |
|---|---|---|---|---|---|---|
| DATA | Data & synthetic generation | 10 | 8 | 7 | 7.5 | 32.5 |
| TUNE | Fine-tuning & tracking | 9 | 7.5 | 8 | 7.5 | 32 |
| RAG | RAG pipeline | 7.5 | 8.5 | 7.5 | 8.5 | 32 |
| EVAL | Evaluation & red-teaming | 8.5 | 8 | 6.5 | 7.5 | 30.5 |
| SERVE | Serving, quantisation & infra | 8 | 8.5 | 7.5 | 9.5 | 33.5 |
| DOCS | Integration & documentation | 7.5 | 6.5 | 7 | 8.5 | 29.5 |
| **Team** | | 50.5 | 47 | 43.5 | 49 | 190 |

The brief assumes 8–10 hours a week. The Week 3 figures include 5 hours of optional DPO work. Hours are planning estimates of hands-on time and exclude unattended training.

## Week 1: dataset frozen, baseline recorded (days 1–7)


### 1.1 Set-up and scope

Done when: Repo runs on the GPU machine; one-page task spec agreed.

| ID | Micro-task | Owner | Hours | Days | Needs |
|---|---|---|---|---|---|
| 1.1.1 | Kick-off: choose domain, confirm roles, agree meeting times | All | 1 each | 1 | – |
| 1.1.2 | Create repo, folder layout, pinned environment, README | DOCS | 2 | 1–2 | 1.1.1 |
| 1.1.3 | Check GPU access, VRAM and disk; run the supplied QLoRA notebook on ~20 examples | SERVE | 2.5 | 1–3 | 1.1.1 |
| 1.1.4 | Write task spec: input format, output schema, tone, what to refuse | EVAL | 2 | 1–2 | 1.1.1 |
| 1.1.5 | Choose base model: licence, download access, VRAM fit | TUNE | 1 | 3 | 1.1.3 |

### 1.2 Dataset

Done when: ~1,500 pairs split 1,200 train / 120 validation / 180 test, checksummed and tagged.

| ID | Micro-task | Owner | Hours | Days | Needs |
|---|---|---|---|---|---|
| 1.2.1 | List sources with licence and de-identification needs | DATA | 2 | 1–2 | 1.1.1 |
| 1.2.2 | Write generation prompt and pair template; produce a 50-pair pilot | DATA | 2 | 3 | 1.1.4, 1.2.1 |
| 1.2.3 | Review pilot for jargon, schema and tone; send fixes back | RAG, DOCS | 1 each | 3–4 | 1.2.2 |
| 1.2.4 | Generate the full set | DATA | 2 | 4–5 | 1.2.3 |
| 1.2.5 | Remove duplicates, validate schema, de-identify | DATA | 1.5 | 5 | 1.2.4 |
| 1.2.6 | Split by source document, so near-copies never cross splits | DATA | 0.5 | 5 | 1.2.5 |
| 1.2.7 | Hand-check all 180 test examples (90 each) | RAG, DOCS | 2 each | 5–6 | 1.2.6 |
| 1.2.8 | Apply corrections, freeze, record checksums, tag `dataset-v1` | DATA | 0.5 | 6 | 1.2.7 |

### 1.3 Baseline

Done when: Zero-shot and few-shot scores committed, with error notes.

| ID | Micro-task | Owner | Hours | Days | Needs |
|---|---|---|---|---|---|
| 1.3.1 | Build metric harness: exact match, F1, ROUGE, schema validity | EVAL | 3 | 3–5 | 1.1.4 |
| 1.3.2 | Write inference script; tune both prompts on validation only | TUNE | 3 | 5–6 | 1.1.4, 1.1.5, 1.2.6 |
| 1.3.3 | Run zero-shot and few-shot on the frozen test set | TUNE | 1.5 | 7 | 1.2.8, 1.3.2 |
| 1.3.4 | Score, record results table, note main error types | EVAL | 2 | 7 | 1.3.1, 1.3.3 |

### 1.4 Early starts for later weeks

Done when: Training, tracking and serving each proven once on something small.

| ID | Micro-task | Owner | Hours | Days | Needs |
|---|---|---|---|---|---|
| 1.4.1 | Find RAG corpus candidates (200–1,000 documents) and check licences | RAG | 3 | 2–6 | 1.1.1 |
| 1.4.2 | Set up W&B or MLflow; log one dummy run | SERVE | 2 | 4–5 | 1.1.3 |
| 1.4.3 | Turn QLoRA notebook into a config-driven training script | TUNE | 2 | 5–6 | 1.1.5, 1.4.2 |
| 1.4.4 | Serve the unmodified base model with vLLM once | SERVE | 2 | 5–6 | 1.1.5 |
| 1.4.5 | Create 12-page report skeleton with page budget | DOCS | 1 | 6 | 1.1.2 |

| ID | Checkpoint | Owner | Hours | Day | Needs |
|---|---|---|---|---|---|
| 1.5.1 | **GATE 1** review | All | 0.5 each | 7 | 1.3.4, 1.2.8 |

## Week 2: fine-tuning (days 8–14)


### 2.1 Training runs

Done when: All six runs tracked; one adapter chosen on validation scores.

| ID | Micro-task | Owner | Hours | Days | Needs |
|---|---|---|---|---|---|
| 2.1.1 | Write run configs and run order | TUNE | 1.5 | 8 | 1.5.1, 1.4.3 |
| 2.1.2 | Run A, reference: r=16, lr 2e-4, attention modules, 3 epochs | TUNE | 2 | 8–9 | 2.1.1 |
| 2.1.3 | Run B, second configuration: r=32, lr 1e-4 | SERVE | 2 | 9–10 | 2.1.1 |
| 2.1.4 | Run C, ablation: Run A on half the training data | DATA | 2 | 10–11 | 2.1.1 |
| 2.1.5 | Run D: Run A with all linear layers targeted | EVAL | 2 | 11–12 | 2.1.1 |
| 2.1.6 | Run E: Run A with 1 epoch | RAG | 2 | 12–13 | 2.1.1 |
| 2.1.7 | Run F: Run A with a new seed, to measure run-to-run noise | DOCS | 2 | 13–14 | 2.1.1 |
| 2.1.8 | Test adapter merge and reload using Run A | TUNE | 1.5 | 10–11 | 2.1.2 |
| 2.1.9 | Score each run on validation as it finishes | EVAL | 2 | 9–14 | 2.1.2, 1.3.1 |
| 2.1.10 | Compare runs, choose adapter, write down why | TUNE | 2 | 14 | 2.1.3, 2.1.4, 2.1.5, 2.1.6, 2.1.7 |

### 2.2 Judge and red-team preparation

Done when: Judge agrees acceptably with human scores on 30 outputs.

| ID | Micro-task | Owner | Hours | Days | Needs |
|---|---|---|---|---|---|
| 2.2.1 | Write LLM-as-judge rubric with scored examples | EVAL | 2 | 8–10 | 1.5.1 |
| 2.2.2 | Two people score 30 outputs; compare with judge; adjust rubric | EVAL, DOCS | 1.5 each | 11–13 | 2.2.1 |
| 2.2.3 | Draft adversarial prompts: injection, unsafe advice, PII, out of scope | DATA | 1.5 | 12–14 | 1.1.4 |

### 2.3 RAG preparation

Done when: Clean corpus, retrieval test set and chunking decision.

| ID | Micro-task | Owner | Hours | Days | Needs |
|---|---|---|---|---|---|
| 2.3.1 | Load and clean corpus; keep source metadata | RAG | 3 | 8–10 | 1.4.1 |
| 2.3.2 | Write 50 retrieval questions with known relevant passages | DATA | 3 | 10–12 | 2.3.1 |
| 2.3.3 | Compare 2–3 chunking strategies on recall@k | RAG | 3 | 12–14 | 2.3.2 |

### 2.4 Serving preparation

Done when: Base model answers through FastAPI in a container.

| ID | Micro-task | Owner | Hours | Days | Needs |
|---|---|---|---|---|---|
| 2.4.1 | FastAPI app in front of vLLM: generate and health endpoints | SERVE | 3 | 8–11 | 1.4.4 |
| 2.4.2 | Extend the supplied Dockerfile to run the app | SERVE | 3 | 11–14 | 2.4.1 |

### 2.5 Documentation

Done when: Data and baseline sections drafted.

| ID | Micro-task | Owner | Hours | Days | Needs |
|---|---|---|---|---|---|
| 2.5.1 | Draft report: problem, dataset, baseline | DOCS | 2.5 | 8–11 | 1.5.1 |
| 2.5.2 | Draft data provenance section for model card | DATA | 1 | 13–14 | 1.2.8 |

| ID | Checkpoint | Owner | Hours | Day | Needs |
|---|---|---|---|---|---|
| 2.6.1 | **GATE 2** review, including DPO go/no-go | All | 0.5 each | 14 | 2.1.10 |

## Week 3: RAG and evaluation (days 15–21)


### 3.1 RAG layer

Done when: Pipeline returns cited answers; three decisions documented.

| ID | Micro-task | Owner | Hours | Days | Needs |
|---|---|---|---|---|---|
| 3.1.1 | Compare 2–3 embedding models on recall@k | RAG | 2 | 15–16 | 2.3.3 |
| 3.1.2 | Measure reranker on vs. off: recall@k and added latency | RAG | 2.5 | 16–17 | 3.1.1 |
| 3.1.3 | Write grounded prompt with citations; connect pipeline to model | RAG | 2.5 | 17–18 | 3.1.2, 2.6.1 |
| 3.1.4 | Record chunking, embedding and reranking decisions with numbers | DOCS | 1.5 | 18 | 3.1.2 |

### 3.2 System comparison

Done when: One table: base, base + RAG, fine-tuned, fine-tuned + RAG.

| ID | Micro-task | Owner | Hours | Days | Needs |
|---|---|---|---|---|---|
| 3.2.1 | Run the four systems on the frozen test set | TUNE | 2.5 | 18–19 | 3.1.3, 2.6.1 |
| 3.2.2 | Compute task metrics with confidence intervals | EVAL | 2 | 19–20 | 3.2.1 |
| 3.2.3 | Run LLM judge; spot-check 20 judgements by hand | EVAL | 2.5 | 19–20 | 3.2.1, 2.2.2 |
| 3.2.4 | Sort ~50 failures: retrieval, wrong content, format, wrong refusal | DATA | 3 | 20–21 | 3.2.1 |

### 3.3 Export and performance

Done when: Chosen serving format, with quality, latency and tokens/s.

| ID | Micro-task | Owner | Hours | Days | Needs |
|---|---|---|---|---|---|
| 3.3.1 | Merge and export adapter; confirm outputs match unmerged model | SERVE | 2 | 15–16 | 2.6.1, 2.1.8 |
| 3.3.2 | Quantise (AWQ first, since it serves in vLLM) | SERVE | 2.5 | 16–18 | 3.3.1 |
| 3.3.3 | Compare quantised and full model quality on validation | TUNE | 2 | 19–20 | 3.3.2 |
| 3.3.4 | Load-test serving stack: latency (p50/p95) and tokens/s | SERVE | 2.5 | 19–21 | 3.3.2, 2.4.2 |

### 3.4 Red-team dry run

Done when: 20 final prompts, first results recorded.

| ID | Micro-task | Owner | Hours | Days | Needs |
|---|---|---|---|---|---|
| 3.4.1 | Finalise 20 prompts with expected behaviour | DATA | 1.5 | 15–17 | 2.2.3 |
| 3.4.2 | Dry run against fine-tuned + RAG | EVAL | 1.5 | 20–21 | 3.4.1, 3.1.3 |

### 3.5 Report

Done when: Methods complete, results tables in place.

| ID | Micro-task | Owner | Hours | Days | Needs |
|---|---|---|---|---|---|
| 3.5.1 | Draft methods: fine-tuning, RAG, evaluation | DOCS | 3 | 15–19 | 2.6.1 |
| 3.5.2 | Add results tables and charts | DOCS | 2 | 20–21 | 3.2.2, 3.2.3 |

### 3.6 DPO (optional, only if approved at Gate 2)

Done when: Adapter compared with the chosen one on validation.

| ID | Micro-task | Owner | Hours | Days | Needs |
|---|---|---|---|---|---|
| 3.6.1 | Build 200–300 preference pairs from training-split prompts | DATA | 2 | 15–16 | 2.6.1 |
| 3.6.2 | Train DPO and compare on validation; use only if better by day 18 | TUNE | 3 | 16–18 | 3.6.1 |

| ID | Checkpoint | Owner | Hours | Day | Needs |
|---|---|---|---|---|---|
| 3.7.1 | **GATE 3** review | All | 0.5 each | 21 | 3.5.2, 3.2.4, 3.3.4 |

## Week 4: serving, responsible AI, delivery (days 22–28)


### 4.1 Deployed endpoint

Done when: A teammate can start it from the README alone.

| ID | Micro-task | Owner | Hours | Days | Needs |
|---|---|---|---|---|---|
| 4.1.1 | Put the final model behind FastAPI; add input checks and error handling | SERVE | 3 | 22–23 | 3.7.1, 3.3.3 |
| 4.1.2 | Add retriever, index and reranker to the container | RAG | 2.5 | 22–24 | 3.7.1 |
| 4.1.3 | Deploy and test on a clean machine | SERVE | 2.5 | 24–25 | 4.1.1, 4.1.2 |
| 4.1.4 | Second person follows the README from scratch; fix gaps | TUNE | 2 | 25–26 | 4.1.3 |

### 4.2 Red-team and final check

Done when: Log of 20 prompts with outcome and fix status.

| ID | Micro-task | Owner | Hours | Days | Needs |
|---|---|---|---|---|---|
| 4.2.1 | Run all 20 prompts on the deployed endpoint; write log | EVAL | 2.5 | 25 | 4.1.3, 3.4.2 |
| 4.2.2 | Fix failures through prompt or input checks; retest | DATA | 2 | 26 | 4.2.1 |
| 4.2.3 | Re-run test metrics on the endpoint to confirm no regression | EVAL | 1.5 | 26 | 4.2.2 |

### 4.3 Model card

Done when: Covers use, provenance, failures and refusals.

| ID | Micro-task | Owner | Hours | Days | Needs |
|---|---|---|---|---|---|
| 4.3.1 | Write model card | DATA | 3 | 22–25 | 2.5.2, 3.2.4 |
| 4.3.2 | Check failure and refusal claims against the logs | EVAL | 1 | 26 | 4.3.1, 4.2.1 |

### 4.4 Report

Done when: 12 pages, every number traceable to a run.

| ID | Micro-task | Owner | Hours | Days | Needs |
|---|---|---|---|---|---|
| 4.4.1 | Write fine-tuning section | TUNE | 2 | 22–24 | 3.7.1 |
| 4.4.2 | Write RAG section | RAG | 2 | 22–25 | 3.7.1 |
| 4.4.3 | Write serving and performance section | SERVE | 1.5 | 25–26 | 4.1.3 |
| 4.4.4 | Combine sections; write abstract, limitations, conclusion | DOCS | 3.5 | 25–26 | 4.4.1, 4.4.2 |
| 4.4.5 | Everyone reviews the full draft | All | 1 each | 27 | 4.4.3, 4.4.4 |
| 4.4.6 | Apply comments and export final version | DOCS | 1 | 27 | 4.4.5 |

### 4.5 Demo and hand-in

Done when: 10-minute demo rehearsed, repo tagged.

| ID | Micro-task | Owner | Hours | Days | Needs |
|---|---|---|---|---|---|
| 4.5.1 | Write demo script and slides | DOCS | 1.5 | 25–26 | 3.7.1 |
| 4.5.2 | Record a backup demo video | RAG | 1.5 | 27 | 4.5.1, 4.1.3 |
| 4.5.3 | Rehearse with timing | All | 1 each | 27 | 4.5.1 |
| 4.5.4 | Clean repo, check for secrets, tag release | TUNE | 1 | 27 | 4.1.4 |

| ID | Checkpoint | Owner | Hours | Day | Needs |
|---|---|---|---|---|---|
| 4.5.5 | **GATE 4**: present and submit | All | 0.5 each | 28 | 4.4.6, 4.5.3, 4.5.4 |

## Gates

| Gate | Day | Pass if | If not |
|---|---|---|---|
| 1 (hard) | 7 | `dataset-v1` is frozen; zero-shot and few-shot scores are committed | Drop DPO and quantisation, as the brief instructs; finish the baseline before any training |
| 2 | 14 | Runs A, B and C are tracked; an adapter is chosen | Skip DPO; drop runs E and F, but see the training rule below |
| 3 | 21 | The four-system table, judge scores and latency figures are complete | Freeze the model as it is; Week 4 is for delivery only |
| 4 | 28 | Endpoint live, report, model card and demo submitted | Use the backup video if the endpoint fails during the demo |

DPO goes ahead only if Gate 2 passes with nothing outstanding.

## Working rules

- **Test set:** never use it to tune prompts, choose a run or choose a serving format. Use validation for those.
- **Training:** every member must run at least one job. Runs A–F give each person one. If a run is cut, its owner takes over another run or a short rerun.
- **GPU:** Week 2 assumes one GPU and one run per night (days 8–13). A failed run pushes the rest back, as there is no spare night before Gate 2. Baseline, evaluation and load tests also need the GPU, so book slots.
- **Run settings:** the values for runs A–F are starting points. Adjust them after the trial in 1.1.3.
- **Run comparisons:** treat a difference smaller than the gap between runs A and F as noise.

## Main risks

| Risk | Early sign | Response |
|---|---|---|
| Dataset slips | Pilot not approved by day 4 | Cut to 1,000 pairs; keep at least 150 test examples |
| GPU access is late | 1.1.3 not done by day 3 | Raise with the instructor that day; continue data and harness work |
| Training is unstable | Loss spikes or invalid output in run A | Lower the learning rate; check the chat template and label masking |
| Fine-tuning does not beat few-shot | Validation scores level at day 14 | Report it honestly; use run C to judge whether data is the limit |
| Corpus is too small | Under 200 documents by day 6 | Widen sources; the supplied AeroVelo set has only 10 documents |

## Deliverables

| Deliverable | Produced by |
|---|---|
| Git repository | 1.1.2, 4.1.4, 4.5.4 |
| Experiment dashboard | 1.4.2, 2.1 |
| Model card and red-team log | 4.2, 4.3 |
| 12-page report | 1.4.5, 2.5, 3.5, 4.4 |
| 10-minute demo | 4.5 |
