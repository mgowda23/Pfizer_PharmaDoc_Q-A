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