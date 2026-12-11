# AcmeTech Enterprise Knowledge Assistant (EKA) — Dataset

This is a synthetic enterprise knowledge base for **AcmeTech Solutions Inc.**, a fictional cloud
software company, built for developing and evaluating a RAG (Retrieval-Augmented Generation)
based Enterprise Knowledge Assistant.

## Contents

- **26 PDF documents** across 7 departments (`HR`, `Engineering`, `Security`, `Product`,
  `Finance`, `Customer_Support`, `Legal`) — see folder structure below.
- **`AcmeTech_RAG_TestSet.json`** — 52 grounded question–answer pairs for evaluating your
  retrieval + generation pipeline, including:
  - 44 single-hop factual questions (answerable from one document/section)
  - 5 multi-hop questions (require combining facts across two documents)
  - 3 negative/unanswerable questions (test hallucination — nothing in the KB answers these;
    a good RAG system should say so instead of making something up)
- **`AcmeTech_Manifest.json`** — metadata index of every document (title, doc ID, version,
  effective date, section headings) useful for building your ingestion/chunking pipeline and
  for citation validation.

## Folder Structure

```
AcmeTech/
├── HR/                    (4 docs)  HR_Policy, Employee_Handbook, Benefits_Guide, Leave_Policy
├── Engineering/            (5 docs)  Engineering_Handbook, Architecture_Guide, API_Documentation,
│                                     Coding_Standards, Deployment_Guide
├── Security/               (4 docs)  Security_Policy, Incident_Response, Access_Control,
│                                     Disaster_Recovery
├── Product/                (4 docs)  Product_Overview, User_Guide, Release_Notes, FAQ
├── Finance/                (3 docs)  Expense_Policy, Procurement, Travel_Policy
├── Customer_Support/       (3 docs)  Support_SOP, Escalation_Guide, SLA
└── Legal/                  (3 docs)  NDA, Privacy_Policy, Compliance
```

## Using this for a RAG project

1. **Ingestion**: Load each PDF (e.g., with `pypdf`, `pdfplumber`, or `unstructured`), chunk by
   section heading (they're consistent and numbered, e.g. "3. Working Hours and Attendance") —
   chunk sizes of 300–600 tokens with heading-aware splitting work well here.
2. **Metadata**: Attach `doc_id`, `category`, `title`, and `version` from
   `AcmeTech_Manifest.json` to each chunk for filtering and citation.
3. **Embedding + Vector store**: Embed chunks (e.g., OpenAI/Cohere/sentence-transformers) into
   a vector DB (Chroma, FAISS, Pinecone, Weaviate).
4. **Evaluation**: Run each question in `AcmeTech_RAG_TestSet.json` through your pipeline and
   compare generated answers to `ground_truth_answer`. Use metrics like:
   - Retrieval: Recall@k / MRR (does the correct `source_document` get retrieved?)
   - Generation: exact-match on key facts, or LLM-as-judge scoring against ground truth
   - Faithfulness: check the negative (`NEG00x`) questions aren't answered with fabricated info

## Notes

- All company names, people, policies, and figures are fictional, generated for this project.
- Documents include realistic internal structure (doc IDs, version numbers, effective dates)
  so you can also test metadata-filtered retrieval (e.g., "only search Security docs").
