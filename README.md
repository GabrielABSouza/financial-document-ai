# Financial Document AI — Engineering Case Study

> An intelligent document processing pipeline that reads, reconciles, and classifies a company's financial documents (bank statements, invoices, card bills, tax receipts) and routes them for accounting — with a human reviewing only the uncertain cases. Built as a consulting engagement for a fintech client.
>
> Write-up of the architecture and results. The production code is private.

## The problem

Finance teams burn hours manually reading documents, matching payments against invoices and contracts, and classifying everything into accounting categories. The goal: automate the bulk of it at high precision, with full auditability, and a human reviewing only what the system is unsure about.

## The pipeline (three engines)

**1. Extraction (OCR).** Azure Document Intelligence reads heterogeneous Brazilian financial documents — bank statements (XLSX/PDF), NF-e/NFS-e invoices, card bills, and DARF/GPS tax receipts — extracting structured fields (date, amount, supplier CNPJ, invoice number). ~95% field confidence, 100% field coverage on tax invoices.

**2. Reconciliation (matching).** A cascading matcher (exact CNPJ → fuzzy supplier → contract → invoice) with LLM re-ranking on ambiguous candidates. **F1 0.936** (96.1% precision, 91.2% recall), **zero false positives** on auto-matched payments, plus duplicate detection. Confidence gates: auto-match at ≥0.85, human review in between, no-match below.

**3. Classification.** A rule-plus-LLM classifier across 11 accounting categories, deriving cost center and ledger account. 100% accuracy on matched suppliers; ~49% of payments auto-approved at high confidence, the rest flagged for review.

## Design decisions

- **Determinism first, LLM second.** Rules handle the bulk; the LLM only re-ranks ambiguous candidates. Cheaper, auditable, and the model fires for ~half the volume — operational payments are processed locally at zero LLM cost.
- **Human-in-the-loop by confidence.** Every output carries a confidence score; only uncertain cases reach a person. Full audit trail in Postgres.
- **Cost-modeled for scale.** ~R$0.01 per document, designed to scale to 150k documents/month.

## Stack

Python 3.12 · FastAPI · PostgreSQL · Azure Document Intelligence · Google Gemini · rapidfuzz · Next.js (review UI) · Docker.

## Outcome

Validated on real client data: F1 0.936 on reconciliation, zero false positives on auto-matches, and 11-category classification with a full audit trail — at a per-document cost modeled for enterprise scale.

---

*Written up by [Gabriel Bastos](https://www.linkedin.com/in/gabrielbastosdesouza). Client details anonymized.*
