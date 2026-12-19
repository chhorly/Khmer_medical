# Khmer Medical Search and RAG Project

This repository implements the Web Information Retrieval and Analytics final project:

1. Build a Khmer medical passage collection.
2. Implement sparse, dense, hybrid, and re-ranked retrieval.
3. Build a retrieval-augmented generation (RAG) assistant.
4. Evaluate retrieval and generation with a test collection.
5. Analyze failures and answer one research question.

## Recommended repository structure

```text
final_project/
|-- README.md
|-- requirements.txt
|-- data/
|   |-- raw/
|   |   `-- khmer_medical_qa_raw/
|   |-- processed/
|   |   `-- passages.parquet
|   |-- qrels/
|   |   |-- search_queries.csv
|   |   |-- relevance_judgments.csv
|   |   `-- rag_questions.csv
|   `-- khmer_medi.ipynb
|-- notebooks/
|   |-- 01_collection_eda.ipynb
|   |-- 02_preprocessing.ipynb
|   |-- 03_sparse_retrieval.ipynb
|   |-- 04_dense_hybrid_reranking.ipynb
|   |-- 05_rag_pipeline.ipynb
|   `-- 06_evaluation_error_analysis.ipynb
|-- src/
|   |-- __init__.py
|   |-- preprocessing.py
|   |-- inverted_index.py
|   |-- sparse_retrieval.py
|   |-- dense_retrieval.py
|   |-- hybrid_reranking.py
|   |-- rag.py
|   `-- evaluation.py
|-- results/
|   |-- retrieval_metrics.csv
|   |-- rag_metrics.csv
|   |-- latency.csv
|   |-- failure_analysis.csv
|   `-- figures/
|-- report/
|   |-- final_report.pdf
|   `-- report_sources/
|-- slides/
|   `-- presentation.pptx
`-- tests/
    `-- test_retrieval.py
```

## Notebook sequence

### 1. Collection, EDA, and preprocessing

Use `notebooks/01_collection_eda.ipynb` to:

- Load `khopilot/khmer-medical-qa`.
- Report row count, columns, missing values, and duplicate rows.
- Calculate document/token counts, vocabulary size, and document-length statistics.
- Plot document-length and tag distributions.
- Record dataset license and source information.

Use `notebooks/02_preprocessing.ipynb` to:

- Define passage/document units.
- Compare tokenization, case folding, stop-word handling, and stemming/lemmatization.
- Show before-and-after examples for several queries.
- Save processed passages to `data/processed/passages.parquet`.

### 2. Sparse retrieval

Use `notebooks/03_sparse_retrieval.ipynb` to:

- Build an inverted index from your own code.
- Implement TF-IDF with cosine similarity.
- Implement BM25.
- Study BM25 `k1` and `b`.
- Evaluate P@10, MAP, nDCG@10, MRR, and mean latency.

### 3. Neural, hybrid, and re-ranking retrieval

Use `notebooks/04_dense_hybrid_reranking.ipynb` to:

- Build dense embeddings with a sentence-transformer.
- Build exact nearest-neighbor search.
- Build FAISS IVF or HNSW search.
- Compare recall@10 and latency with exact search.
- Tune `nprobe` or `efSearch`.
- Combine BM25 and dense results with reciprocal rank fusion.
- Re-rank candidates with a cross-encoder.
- Save the stage-by-stage metrics and latency table.

### 4. RAG

Use `notebooks/05_rag_pipeline.ipynb` to:

- Compare at least two chunking settings.
- Compare retrieval values of `k`.
- Compare answers without retrieval and with RAG.
- Use a small open-weight instruction-tuned model or an approved API.
- Record model name, size, temperature, maximum output length, and prompt.
- Require every answer to cite source passage IDs.

### 5. Evaluation and error analysis

Use `notebooks/06_evaluation_error_analysis.ipynb` to:

- Evaluate retrieval metrics for every system.
- Evaluate context recall and context precision.
- Evaluate faithfulness and correctness for at least 30 RAG questions.
- Label at least 20 failed answers.
- Separate retrieval failures from generation failures.
- Run and report one research question.
- Produce final tables and figures for the report.

## Required test data

Create these files under `data/qrels/`:

- `search_queries.csv`: at least 15-20 own search queries.
- `relevance_judgments.csv`: pooled, graded judgments with relevance 0, 1, or 2.
- `rag_questions.csv`: at least 30 questions with reference answers.

The relevance judgment file should contain:

```text
query_id, passage_id, relevance, judge, notes
```

The RAG question file should contain:

```text
question_id, question, reference_answer, required_passage_ids
```

## Required experiment records

For reproducibility, record:

- Dataset version and download date.
- Model names and model revisions.
- Preprocessing settings.
- BM25 `k1` and `b`.
- Dense embedding model.
- FAISS parameters.
- Hybrid fusion weights or RRF constant.
- Cross-encoder model.
- Chunk size and overlap.
- Retrieval `k`.
- LLM settings.
- Random seed.

## Current status

The existing `data/khmer_medi.ipynb` successfully loads:

- Dataset: `khopilot/khmer-medical-qa`
- Split: `train`
- Rows: 18,756
- Features: English/Khmer questions and responses, reasoning summaries, and tags

## What to do next

Complete the following tasks in order.

### 1. Get approval for the dataset

- Ask the teacher whether `khopilot/khmer-medical-qa` is acceptable.
- Confirm whether it can be used as a proposed own dataset without official queries,
  relevance judgments, or a published baseline.
- Record the dataset license, source URL, download date, and dataset version.
- If the teacher rejects this dataset, switch to an approved assignment dataset such
  as SciFact or NFCorpus.

### 2. Define the project scope

- Define the target users, their medical information needs, and the intended use of
  the search system.
- Define what counts as a relevant passage.
- Define safety limits: the system must not diagnose, prescribe, or replace a
  doctor.
- Decide whether each searchable passage will contain:
  - `response_km` only, or
  - `question_km + response_km`, or
  - `question_km + response_km + reasoning_summary_km`.

### 3. Create the test collection

Create the files under `data/qrels/`:

- `search_queries.csv`: write at least 15-20 original search queries.
- `rag_questions.csv`: write at least 30 RAG questions and reference answers.
- `relevance_judgments.csv`: store pooled graded judgments.

For search queries, record:

```text
query_id, query_km, query_en, intent, difficulty, notes
```

For RAG questions, record:

```text
question_id, question_km, reference_answer_km, required_passage_ids, notes
```

Do not reuse another team's queries or relevance judgments.

### 4. Build the processed collection

- Create `notebooks/01_collection_eda.ipynb`.
- Create `notebooks/02_preprocessing.ipynb`.
- Create `src/preprocessing.py`.
- Report document count, token count, vocabulary size, and document-length
  distribution.
- Compare tokenization, case folding, stop words, and stemming/lemmatization.
- Save the final processed collection to `data/processed/passages.parquet`.

### 5. Build sparse retrieval

- Create `src/inverted_index.py`.
- Create `src/sparse_retrieval.py`.
- Create `notebooks/03_sparse_retrieval.ipynb`.
- Implement an inverted index from your own code.
- Implement TF-IDF with cosine similarity.
- Implement BM25.
- Test several values of BM25 `k1` and `b`.
- Save the BM25 parameter study and sparse retrieval results.

### 6. Build pooled relevance judgments

- Run at least three retrieval systems for every search query:
  - TF-IDF
  - BM25
  - Dense retrieval
- Take the top 10 results from each system.
- Merge the results and remove duplicates.
- Judge every passage in the pool with:
  - `0` = not relevant
  - `1` = partly relevant
  - `2` = highly relevant
- Record the judge, judgment date, and disagreement-resolution notes.
- Record how many passages were judged.

### 7. Evaluate the sparse baselines

For TF-IDF and BM25, report:

- P@10
- MAP
- nDCG@10
- MRR
- Mean query latency in milliseconds

Save the final table to `results/retrieval_metrics.csv`.

### 8. Build neural, hybrid, and re-ranked retrieval

- Create `src/dense_retrieval.py`.
- Create `src/hybrid_reranking.py`.
- Create `notebooks/04_dense_hybrid_reranking.ipynb`.
- Build dense retrieval with a sentence-transformer.
- Build exact nearest-neighbor search.
- Build FAISS IVF or HNSW search.
- Compare FAISS recall@10 and latency with exact search.
- Tune `nprobe` or `efSearch`.
- Combine BM25 and dense results with reciprocal rank fusion.
- Re-rank the top candidates with a cross-encoder.

### 9. Build and evaluate RAG

- Create `src/rag.py`.
- Create `notebooks/05_rag_pipeline.ipynb`.
- Compare at least two chunking settings and multiple retrieval values of `k`.
- Compare answers without retrieval and answers from the RAG system.
- Require every answer to cite source passage IDs.
- Evaluate context recall, context precision, faithfulness, and correctness for at
  least 30 questions.
- Save RAG results to `results/rag_metrics.csv`.

### 10. Complete error analysis and the research question

- Create `notebooks/06_evaluation_error_analysis.ipynb`.
- Label at least 20 failed RAG answers.
- Separate retrieval failures from generation failures.
- Include examples of each failure type.
- Choose one research question, run an experiment, and answer it with evidence.
- Save failure labels to `results/failure_analysis.csv`.

### 11. Prepare the final deliverables

- Create the final report in `report/` with a maximum of 20 pages.
- Create the presentation in `slides/`.
- Export the report as `report/final_report.pdf`.
- Export the presentation as `slides/presentation.pptx`.
- Include all dataset, model, library, paper, code-source, and license references.
- Declare any AI coding assistant used and which project parts it helped with.
