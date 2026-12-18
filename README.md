# Pharmaceutical Document Intelligence & Hybrid RAG Pipeline

An end-to-end, document-aware **Hybrid Retrieval-Augmented Generation (RAG)** system for querying multi-document pharmaceutical **Supplier Documentation Files (SDFs)** across both digital and scanned PDFs.

Built by **Mithun Venkatesh Gowda** (`mgowda23/Pfizer_PharmaDoc_Q-A`).

---

## Overview

Pharmaceutical quality and procurement teams often receive bundled SDF PDFs combining digital pages and scanned pages across multiple document types—such as Certificates of Quality / Inspection Certificates, Packaging Specifications, Material Descriptions / Safety Data Sheets (SDS), BSE/TSE Declarations, Supplier Qualifications, and Chain of Custody records.

This project segments multi-document PDFs into logical documents, indexes content with both dense semantic embeddings and sparse lexical matching via Reciprocal Rank Fusion (RRF), and answers questions with 1-indexed page citations inside an interactive 2-column Gradio interface.

---

## Key Architecture & Features

* **Ingestion & OCR Fallback:** Uses **PyMuPDF (`fitz`)** for text extraction and automatically falls back to high-DPI grayscale rendering with **Tesseract OCR** (`--oem 3 --psm 6`) on image-only/scanned pages.
* **Logical Document Segmentation & Classification:** Combines continuation heuristics (such as `"Page X of Y"`, `"continued"`, and matching specification/product identifiers) with LLM boundary checks and 8-class document type routing.
* **Metadata-Preserving Chunking:** Splits each logical document independently using LlamaIndex's `SentenceSplitter` (`chunk_size=500`, `chunk_overlap=100`) while retaining document type, document ID, and 1-indexed page numbers.
* **Hybrid Retrieval (Dense + Lexical + RRF):** Fuses `sentence-transformers/all-MiniLM-L6-v2` embeddings (`VectorStoreIndex`) with a custom regex-tokenized `BM25Okapi` index via **Reciprocal Rank Fusion (RRF)**, paired with optional manual or automatic document-type metadata filtering.
* **Grounded Q&A & Gradio UI:** Uses a retry-wrapped Groq LLM client (`qwen/qwen3.8-27b` at `temperature=0.2`) with context-grounded prompting, 1-indexed page citations, confidence/chunk telemetry, and a 2-column Gradio interface (**Document Info**, **Document Structure**, and **Retrieval Settings** on the left; **Ask Questions** on the right).

---

## Evaluation Summary

Evaluated across a **13-item benchmark** (`pharma_eval_ground_truth.json`) spanning **4 pharmaceutical PDFs (62 total pages across digital and scanned documents)** with auto-routing enabled (`k=5`):

| Metric | Digital Docs | Scanned Docs | Overall |
| :--- | :---: | :---: | :---: |
| **Exact Match %** | 96.7% | 100.0% | **97.4%** |
| **Mean Relative Error %** | 0.0% | 33.33% | **5.56%** |
| **Retrieval Recall@5** | 100.0% | 100.0% | **100.0%** |
| **Avg Response Time (incl. ingest)** | 17.87 sec | 119.3 sec | **41.27 sec** |
| **Error Rate %** | 0.0% | 0.0% | **0.0%** |

> *Note:* Initial ingestion on long scanned PDFs (such as 39-page scanned bundles) and Groq API rate limits (`429`) account for most of the scanned run latency; queries against an already-indexed store are substantially faster.

---
## Status

This is a working prototype built to validate the retrieval approach. It runs in a Colab notebook with a Gradio UI. I plan to turn it into a deployed full-stack application (see Roadmap).

## Limitations

- **Small evaluation set.** 13 questions (10 digital, 3 scanned) over 4 PDFs, 62 pages. It shows the approach works on this data; it does not show it generalizes. There is no larger or adversarial benchmark yet.
- **Lenient retrieval metric.** Recall@5 counts a hit when a retrieved chunk's page range overlaps the expected page.
- **Citations are page ranges.** Each chunk carries the page span of the logical document it came from, not the exact page the text is on.
- **Numeric check is regex-based.** The scanned mean relative error of 33.33% comes from one Safety Data Sheet question, where 1 of 3 numeric values did not match its pattern. A miss is scored as 100% error, and I have not yet confirmed whether the cause is OCR, generation, or formatting.
- **Rate limits can degrade segmentation silently.** If the LLM call fails, classification falls back to "Other" and the boundary check falls back to "same document". Groq 429 errors occurred during the 39-page scanned run.
- **Slow ingestion of long scanned PDFs.** About 288 s for 39 pages, from OCR plus per-page LLM calls and rate limits. A 10-page digital PDF takes about 5 s.
- **Confidence is not calibrated.** The displayed confidence is the average normalized fusion score, not a probability of correctness.
- **Per-query overhead.** An extra LLM call routes each query, and the BM25 index is rebuilt on every query.
- **One PDF per session, in memory.** Nothing persists between sessions.
- **Notebook only.** No API service, container, authentication, tenant separation, or automated tests.
- **No human-review step.** Answers are returned directly.
- **Depends on a hosted LLM API** (Groq), so cost, latency, and data privacy depend on that provider.

---

## Roadmap

1. Store the exact page on each chunk so citations point to the right page.
2. Wrap the pipeline in a FastAPI service with Docker; run ingestion as a background job.
3. Make LLM calls rate-limit aware (honor Retry-After, batch or cache boundary checks) and stop silent fallbacks.
4. Build a larger held-out benchmark and a retrieval-regression check in CI; use unit-aware numeric checks.
5. Move storage to PostgreSQL with pgvector, with tenant-scoped retrieval and authentication.
6. Build a React and TypeScript frontend with a page viewer that jumps to the cited page.
7. Add a human-review step with confidence signals, and evaluate a self-hosted model.

---

## Repository Structure

```text
Pfizer_PharmaDoc_Q-A/
├── Data/Sample/  
│   ├── Test documents (PDFs)
├── notebooks/
│   └── Mithun_Final_Q&A_PharmaDoc.ipynb   # Main Colab notebook (pipeline, eval, Gradio UI)
├── Docs/
│   └── Final_Presentation_Mithun_Gowda.pptx   # Project presentation deck
├── pharma_eval_ground_truth.json          # Evaluation test cases & ground truth
├── requirements.txt                       # Python dependencies
├── .env.example                           # Environment variable template
├── .gitignore                             # Ignored files/directories
└── README.md                              # Project documentation
