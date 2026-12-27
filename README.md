# Agentic RAG and SQL for Contract Question Answering at L'Oréal

**Case study of a hybrid architecture that routes natural-language legal questions to clause-level retrieval or to validated SQL, and answers with identifiable sources.**

I designed the hybrid architecture for this project as an AI Engineer at L'Oréal. This repository is a written case study of that work. The implementation, contract documents, and application code live in L'Oréal's environment and are not published here. Everything below is drawn from the project's final report.

`RAG` `Text-to-SQL` `Agentic routing` `DuckDB` `LLM evaluation` `Legal NLP`

---

## Overview

L'Oréal's legal team needs to answer questions across the contracts the company holds with many vendors. Finding information across these documents requires manual review, even for routine questions such as how many contracts are currently active with one vendor, or which agreements expire next month. Questions about contractual obligations require close reading, especially when the relevant passages are spread across several documents.

The goal was a system that lets the legal team query its contract collection in natural language, reduces the need for manual review, and returns accurate answers supported by identifiable sources. The technical challenge was range: some questions require interpreting individual contractual clauses, and others require aggregating information across many agreements.

The project investigated three standalone architectures, **Quality RAG**, **Graph-assisted RAG**, and **Text-to-SQL**, and then built a **hybrid architecture** that combines Quality RAG with validated SQL. An agent routes each question to the appropriate method: SQL for supported counts and aggregations, and Quality RAG for questions that need contractual context.

On a 143-question evaluation, the hybrid system scored **88.1 / 100**, compared with **83.2** for Quality RAG alone, a gain of **4.9 points**.

| | |
|---|---|
| **My role** | Designed the hybrid architecture |
| **Corpus** | 546 PDFs, 4,287 pages, 9 vendors; 533 Markdown files after conversion |
| **Evaluation** | 143 source-checked questions, graded blind by an LLM judge against frozen reference answers |
| **Result** | Hybrid 88.1 vs. Quality RAG 83.2 vs. expanded Text-to-SQL 7.7 (mean answer score / 100) |

---

## Why one approach is not enough

Contract questions call for different kinds of analysis.

- **Precise factual queries**, such as extracting dates or figures. Identifying upcoming expiration dates requires extracting dates consistently and filtering contracts against a specified period.
- **Questions that depend on legal language and context.** Determining which vendors have data privacy clauses requires locating and interpreting relevant passages, whose wording may differ between agreements.

**Retrieval-augmented generation (RAG)** retrieves passages containing contractual terms and uses them to generate an answer. But plain RAG retrieves a limited set of passages by relevance, which does not guarantee complete coverage of the collection. A question such as "How many contracts does L'Oréal have with a particular supplier?" requires identifying and counting every qualifying agreement. Counting only the retrieved passages can miss contracts or count the same agreement more than once.

**Text-to-SQL** can support such queries over structured contract records, but translating ambiguous human language into deterministic table queries is difficult, including mapping human intentions onto the available data structures.

**Graph-based retrieval** can help locate connected agreements, including amendments and extensions.

These trade-offs motivated a hybrid: use retrieval where the answer lives in contract language, and use structured queries where the answer depends on counting every qualifying record.

---

## Data

L'Oréal provided digital PDF contracts covering nine vendors, organized into 9 vendor folders with agreements grouped by type. Before sharing, the company's legal team anonymized the documents by redacting vendor company names and data.

| Dataset characteristic | Count |
|---|---|
| Vendors | 9 |
| PDF files | 546 |
| Total pages | 4,287 |

All 546 PDFs were readable. These counts describe files and pages, not distinct contracts, because some PDFs are updates and corrections to earlier contracts.

The documents were converted to Markdown using local OCR tools (for example, RapidOCR running on-machine via ONNX Runtime) and L'Oréal GPT, the company's internal platform for accessing generative AI models. Its model gateway provides an API through which Python scripts submit prompts and receive model responses; the project used this gateway for document conversion and for the pipeline's answer-generation and judging stages.

13 contracts were completely redacted (248 pages total). The final dataset was **533 Markdown files**, totaling 150,939 lines and 11,934,010 characters.

| Metric | Average | Q1 (25%) | Median | Q3 (75%) |
|---|---|---|---|---|
| PDF pages | 7.58 | 2 | 3 | 7 |
| Markdown lines | 282.04 | 75 | 88 | 236 |
| Markdown characters | 22,384.40 | 6,737 | 12,387 | 19,787 |

Non-redacted contract files per vendor: 01: 8, 02: 22, 03: 208, 04: 26, 05: 36, 06: 45, 07: 31, 08: 9, 09: 148 (total 533).

---

## Architectures evaluated

Three architectures were developed and evaluated independently on a golden test set of source-checked questions, before the hybrid was built.

### 1. Quality RAG

A customized version of traditional RAG focused on chunk retrieval and context assembly, with no graph building.

- **Chunking.** Markdown documents were cleaned and divided into chunks of **256 tokens** with a **64-token overlap** to preserve context across chunk boundaries. Each chunk carried metadata identifying its source document, vendor, and contract identifiers.
- **Embeddings.** Chunks were embedded with the pretrained **BGE-small-en-v1.5** model.
- **Query-time checks.** Programmatic checks determined the retrieval strategy. File-count and certain date-related questions were handled through dedicated routines. For other questions, explicit references to vendors or documents narrowed the search scope.
- **Hybrid retrieval.** Retrieval combined **semantic similarity search with BM25 keyword matching**, accounting for both contextual meaning and exact contractual terminology.
- **Two-stage retrieval.** The system first identified the most relevant documents, then located the relevant passages within them. Short documents (up to 4,000 tokens) were included in full; longer documents were represented by approximately 1,024-token passages surrounding the most relevant chunks. Overlapping passages were merged, and the assembled evidence was capped at 16,000 BGE tokens.
- **Generation.** Evidence was passed to **Gemini 2.5 Flash through L'Oréal GPT** for answer generation.

The design balances retrieval precision with enough surrounding context to interpret contractual clauses, while limiting irrelevant information supplied to the LLM.

### 2. Graph-assisted RAG

Aimed at questions that need information from multiple related documents. For example, a search for a contract's expiration date might return the date in the original agreement while overlooking a later amendment that extends it.

During preprocessing, Gemini 2.5 Flash through L'Oréal GPT extracted document types, contract identifiers, effective dates, and explicit references to other agreements. These were used to build a graph connecting documents through relationships such as amendments, extensions, and shared projects. Document chunks were embedded with the same BGE model as Quality RAG.

At query time, documents were ranked by semantic similarity between the question and their most relevant chunk. Starting from the two highest-ranked documents, predefined graph traversal rules retrieved additional documents; for instance, retrieving a work order could bring in its governing agreement. The LLM received the full text of the selected documents and generated an answer with source references.

### 3. Text-to-SQL

Built on the previous capstone cohort's implementation, this approach answers questions about contract dates, amounts, renewals, and other specific facts from a database.

- L'Oréal GPT read the contract Markdown files, extracted these facts, and stored them in **DuckDB**, along with document types, contract numbers, links between amendments and their original agreements, and whether each party was a customer or supplier.
- Each fact was saved with a quote from the contract and a review status, so it could be traced back to the original wording. A separate list of the original PDFs allowed files to be counted even when their contract details had not yet been extracted.
- L'Oréal GPT translated each question into SQL. The application checked that the query could only read from approved parts of the database, then ran it, and L'Oréal GPT turned the results into a plain-English answer. If the database covered only some of the relevant contracts, the system could explain that limitation before giving a count or total.

This worked best for questions matching stored information, such as "How many PDFs are in this folder?" or "What is the stated end date of this agreement?" A question about what a vendor was required to deliver could only be answered if those details had been extracted.

---

## The hybrid architecture

The hybrid uses **Quality RAG for most questions** and adds **SQL for certain counts and calculations**.

- If a question asks what a contract clause means, or what services a vendor agreed to provide, **Quality RAG** retrieves the relevant passages and answers from them.
- If the question looks like a count or calculation, **L'Oréal GPT checks whether it matches one of the supported operations** and identifies details such as the folder, party role, or dollar threshold.
- The application then **checks whether it has enough data** to answer for the requested group of files. If it does, it runs a **prewritten SQL query** and returns the result directly. This covered tasks such as counting PDFs by folder, counting contracts that named L'Oréal as a customer, and totaling stated costs for a documented set of change orders.
- If some files were unreadable or missing the necessary information, the answer **explained which files the result covered**.

In the demonstrated interface, rules identify candidate aggregate questions, a model selects a supported operation, and code checks its arguments and data coverage. Other questions use Quality RAG. Users receive an answer with source references and can inspect the selected route.

The reasoning: different questions need different kinds of evidence. Explaining a termination clause requires the relevant contract text. Counting every PDF in a folder requires the complete file list. The hybrid uses Quality RAG to find and explain contract language, and SQL when it can verify the records needed for a count or calculation.

### Architecture diagram

![Hybrid architecture: a question is routed to Quality RAG for clause questions, or to validated SQL over DuckDB for supported counts, with argument and coverage checks](assets/architecture.png)

Two routing details are worth noting. The hybrid used the same fact store as the standalone Text-to-SQL system, but with a **fixed set of parameterized operations and code-based answer formatting**, rather than free-form generated SQL. And because routing depends on recognizing the question's wording, a supported operation can still be missed (see [Limitations](#limitations)).

---

## Evaluation

The final evaluation compared **Quality RAG**, **expanded Text-to-SQL**, and the **hybrid** of Quality RAG with validated SQL operations.

- **Suite.** 143 questions: 125 retained from the original golden dataset and 18 additional questions covering file inventories, party roles, and aggregates. Five questions excluded by the earlier dataset conversion remained outside this evaluation.
- **Frozen references.** Questions and reference answers were frozen before the paired Quality RAG and hybrid comparison. Reference answers were excluded from retrieval, extraction, routing, and answer generation.
- **Models.** New answer generation and SQL planning used Gemini 2.5 Flash through L'Oréal GPT. **Sonnet 5 graded answers** against the question and reference answer, with system names hidden.
- **Scoring.** Answers received one point for correct, half a point for partial, and zero for wrong, unanswered, or failed cases, with equal weight per question:

  `Mean answer score = 100 × (correct + 0.5 × partial) / total questions`

  The score includes partial credit, so it differs from the percentage of fully correct answers. Identical Quality RAG and hybrid answers shared the same grade. Failures stayed in the results, with no manual grade overrides.

### Results on the full 143-question suite

| System | Correct | Partial | Wrong, unanswered, or failed | Mean score / 100 |
|---|---|---|---|---|
| **Hybrid: Quality RAG + validated SQL** | **119** | **14** | **10** | **88.1** |
| Quality RAG | 112 | 14 | 17 | 83.2 |
| Expanded Text-to-SQL | 10 | 2 | 131 | 7.7 |

The hybrid **improved seven answers** over Quality RAG and **matched it on the remaining 136**, increasing the mean score by 4.9 points. Quality RAG was the strongest standalone system. Expanded Text-to-SQL answered a narrower range of questions because its extracted fields and permitted queries covered only part of the information requested.

### Comparison on the shared 125-question subset

The recorded Graph-assisted RAG result was available for 125 questions.

| System | Mean score / 100 |
|---|---|
| Hybrid | 87.2 |
| Quality RAG | 87.2 |
| Graph-assisted RAG | 60.4 |
| Expanded Text-to-SQL | 1.6 |

Quality RAG and the hybrid exceeded Graph-assisted RAG by 26.8 points on this subset. All 125 questions followed the RAG route in the hybrid, preserving the Quality RAG answers and grades; the SQL path contributed its improvements on questions from the extended suite. Graph-assisted RAG was not rerun on all 143 questions, so no full-suite score is reported for it.

### Where the hybrid gained

- The seven improvements consisted of **four file-inventory questions, two party-role questions, and one cost-threshold question**.
- Across the full suite, the hybrid used **SQL for 16 questions and RAG for 127**.
- **Every executed hybrid SQL operation passed a separate source-based numeric check.**
- Quality RAG performed well on questions requiring contract passages, including named-document lookups and explanations of contract terms. On the 125-question subset it received 102 correct and 14 partial grades, and it answered all four bounded cost-sum questions correctly. Those cases involved a small, explicitly named set of documents, showing that RAG can perform useful calculations when it retrieves the complete relevant set.

**Example, folder 05.** The hybrid identified **36 customer-role files and five unreadable files**, while Quality RAG returned **15 and zero**. The structured records preserved both party roles and unknown states, so the answer could distinguish known matches from files whose contents could not support a conclusion.

### Why standalone SQL scored low

Expanded Text-to-SQL produced 12 substantive answers, 101 clarification or needs-source responses, 27 query or coverage failures, and three answer-formatting failures. Of the 27 query or coverage failures, 19 returned no matching rows, five violated SQL grammar restrictions, two exceeded the result-size limit, and one was blocked by incomplete whole-corpus coverage.

The stored fields did not represent most clause explanations or detailed staffing calculations, and new content extraction covered only the pilot documents. Some generated queries also used identifiers that did not match the normalized database values. Because the hybrid used fixed parameterized operations and code-based answer formatting on the same fact store, its comparison with standalone SQL reflects differences in query generation and formatting as well as routing.

### Earlier studies

- **Midterm pilot.** A 20-document pilot evaluated with 12 development questions. Graph expansion increased the pilot's mean answer score from 0.62 to 0.92, while increasing prompt size. Under a fixed ten-chunk budget, vector-only retrieval performed better, which motivated further work on document selection and passage retrieval.
- **Held-out Quality RAG study.** 90 questions were reserved for development and 40 for held-out evaluation. On those 40 questions, Quality RAG produced **35 fully correct answers with supporting citations**, compared with **23 for plain retrieval** and **17 for the pilot whole-document approach**. One Quality RAG retrieval failed because the required date catalogue exceeded its evidence budget.

The midterm pilot, the held-out study, and the final 143-question comparison used different evaluation settings, so their scores should be read within each study.

---

## Application and validation

The project produced two front ends. The interface demonstrated at L'Oréal uses the hybrid workflow described above. An alternative Harness interface connects the native retrievers to a persistent chat system, where the model can select tools during a conversation and users can inspect tool results and manage approvals; its checks covered conversation persistence, approval handling, and repeated tool requests.

The packaged hybrid application passed **15 application tests** and **seven live build/query checks** on a small fresh corpus, and **29 earlier experiment checks** also passed. Setup requires a Python environment, company-gateway authentication, and prepared retrieval artifacts. New corpora can be built from Markdown files, with a separate PDF inventory required for original-file counts.

The 143-question benchmark has not been rerun on the packaged application, and the benchmark scores do not establish a separate answer-quality score for either front end.

---

## Discussion

The results support combining Quality RAG with validated SQL operations for document questions and supported inventory queries. SQL contributed where the underlying records covered the requested set: file inventories and available party-role fields let supported counts include records that might rank poorly in passage retrieval. Part of the hybrid's improvement therefore came from access to complete inventory information, and its fixed SQL operations avoided several query-generation and formatting failures seen in the expanded Text-to-SQL baseline. A more complete structured database could change the standalone SQL results.

Graph links remained useful when an agreement pointed to another document the question needed, but their value depended on supplying relevant evidence within the available context budget. Quality RAG addressed problems with similar document names and passages that omitted related clauses, showing that selecting the right contract and retaining sufficient clause context could improve answers without graph expansion.

### Limitations

- **Routing depends on wording.** A question asking for the "number of PDF files" bypassed the initial count filter and followed the RAG path, which returned **zero instead of 41**. This error remained in the final score. A supported database operation can still be missed when the router does not recognize the question's wording.
- **Files are not agreements.** Extracted fields require review, and individual files have not been consolidated into a registry of current agreements and amendments, so a file count can differ from a count of distinct legal agreements.
- **Combined conditions.** Combined conditions remain limited by field coverage and the available operations. Six additional, unscored probes of broader business questions exposed gaps in counting distinct legal agreements across versions, determining actual payments, and combining party-role filters with dates or costs. Questions about actual payments would require transaction records in addition to the stated fees in contracts.
- **Evaluation scope.** The final hybrid comparison used a development suite, and its LLM grades depend on the reference answers. The earlier held-out study provides separate evidence for Quality RAG; performance on new hybrid requests still needs testing. The system's effect on the legal team's review time remains to be measured with intended users.

### Further work

Extend structured extraction with legal review, test routing on more varied questions, build an agreement and version registry to support counts and queries across amendments, and run a new held-out evaluation with answers reviewed by legal staff.

---

## Tech stack

| Area | Tools |
|---|---|
| Language and runtime | Python |
| Retrieval | BGE-small-en-v1.5 embeddings, semantic similarity search, BM25 keyword matching, two-stage retrieval |
| Structured queries | DuckDB, prewritten parameterized SQL, read-only checks on approved parts of the database |
| Models and gateway | Gemini 2.5 Flash through L'Oréal GPT; Sonnet 5 as the evaluation judge |
| Document conversion | Local OCR (RapidOCR via ONNX Runtime), L'Oréal GPT |
| Evaluation | Golden dataset of source-checked questions, frozen reference answers, blind LLM grading with partial credit |

---

## About this repository

This is a case study written from the capstone project's final report, *Agentic RAG and SQL for Contract Question Answering at L'Oréal*. The implementation was developed in L'Oréal's environment, and the source code, contract documents, and application are not published here.
