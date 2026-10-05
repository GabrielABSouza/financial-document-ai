# Financial Document AI — Engineering Case Study

I developed an OCR and receipt-to-transaction matching solution used in an expense-management fintech's customer-facing product to process **more than 200,000 documents per month at low processing cost**.

I also built a financial-document platform that brings document ingestion, structured extraction, payment reconciliation, accounting classification, supplier contracts and human review into one application, plus a separate policy-audit module.

This is an anonymized engineering write-up. The application code and client data are private.

## The problem

Financial records arrive in different formats and carry different kinds of evidence. A bank transaction, invoice, card bill, tax receipt and supplier contract cannot be handled as interchangeable text. The application needs to connect their extracted fields to payment records, explain suggested associations and let a reviewer correct the result.

## What I built

I built the Python/FastAPI backend, PostgreSQL-backed workflows and Next.js review interface, including document uploads, payment records, supplier and contract management, reconciliation and accounting classification.

**Document extraction.** Azure Document Intelligence reads text and table structure from PDFs. Format-specific parsers handle financial documents, and Gemini extracts structured fields from OCR text. The workflow processes bank statements, invoices, card bills, tax receipts and supplier contracts. Contract upload exposes extracted fields for review before the user confirms the supplier and contract records.

**Payment reconciliation.** Supplier identity, amount, date and document references narrow and rank candidate payments. Deterministic checks handle duplicates and straightforward associations; LLM-assisted ranking handles ambiguous candidates. The interface presents extracted evidence and suggested matches so a person can confirm, choose another candidate or skip the association.

**Accounting classification and review.** Supplier defaults and business rules assign categories, cost centers and ledger accounts. Reviewers can inspect and correct suggested classifications in the dashboard. The application stores the financial records and review state in PostgreSQL.

**A separate policy-audit module.** I also built an audit API for classified transactions. It combines deterministic flags, retrieval from versioned policies through pgvector, structured LLM assessments with policy citations, and routing to approval, review or rejection. Critical flags override model approval. Reviewer corrections and their reasons are stored and retrieved as relevant examples for later assessments.

The audit module has its own entry point. It is not automatically invoked by every document upload.

## Engineering decisions

- **Keep financial checks in code.** Supplier, amount, date and duplicate checks remain explicit. The model helps interpret documents and assess ambiguous evidence.
- **Separate evidence from decisions.** Extracted fields, candidate matches, policy clauses and reviewer decisions serve different purposes and remain inspectable.
- **Make review part of the product.** Document fields and proposed matches can be corrected before confirmation; policy assessments carry their supporting citations.
- **Preserve policy authority.** Retrieval is scoped to the tenant and policy version. General rules remain in context, and critical deterministic flags can block an approval suggested by the model.
- **Reuse explicit reviewer feedback.** Corrections are stored with their reasons and retrieved by relevant supplier/category context.

## Stack

Python · FastAPI · PostgreSQL · pgvector · Azure Document Intelligence · Gemini · Next.js · TypeScript · Docker.

## Delivery and evidence

The deliverable is an integrated application and a separate policy-audit module, with implementation evidence across the API, database workflows and review interface. It demonstrates ownership of the full document-to-decision workflow, including the controls needed when financial data reaches an LLM.

The monthly volume and low processing cost refer to the OCR and receipt-matching solution used in the client's product, confirmed by the project lead in October 2026. The client integrated the delivered solution into its own production implementation.

The broader financial-document platform and separate policy-audit module are available as an internal demo. The production volume above does not establish adoption of those components. This write-up makes no claim about measured staff-time savings, exact production processing costs or benchmark accuracy.

---

Written by [Gabriel Bastos](https://www.linkedin.com/in/gabrielbastosdesouza). Client identity and data are withheld.
