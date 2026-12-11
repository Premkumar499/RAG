# Enterprise Knowledge Assistant (EKA) — RAG Project Dataset

A synthetic enterprise knowledge base and evaluation suite for building and testing a
**Retrieval-Augmented Generation (RAG)**-based Enterprise Knowledge Assistant, built around a
fictional company, **AcmeTech Solutions Inc.**

---

## 📦 What's in this package

```
.
├── AcmeTech/                        # Knowledge base source documents (26 PDFs)
│   ├── HR/                          # 4 docs
│   ├── Engineering/                 # 5 docs
│   ├── Security/                    # 4 docs
│   ├── Product/                     # 4 docs
│   ├── Finance/                     # 3 docs
│   ├── Customer_Support/            # 3 docs
│   ├── Legal/                       # 3 docs
│   └── README.md                    # Notes specific to the document set
├── AcmeTech_Manifest.json           # Metadata index of all 26 documents
├── AcmeTech_RAG_TestSet.json        # 200-question evaluation set
└── README.md                        # This file
```

---

## 1. The Knowledge Base (`AcmeTech/`)

26 realistic internal PDF documents across 7 departments, each running **9–12 pages**
(24 of the 26 are exactly 9 pages; Employee_Handbook is 11 and HR_Policy is 12) with a
cover page, table of contents, 14–20 structured sections (policy content, roles &
responsibilities, detailed procedures, worked examples, FAQs, a glossary of terms, and a
closing document-control page), and concrete, specific facts (numbers, dates, thresholds,
SLAs) — the kind of detail and length a real RAG system needs to exercise proper chunking
and retrieval, not just single-page lookup.

| Department | Documents |
|---|---|
| **HR** | HR_Policy, Employee_Handbook, Benefits_Guide, Leave_Policy |
| **Engineering** | Engineering_Handbook, Architecture_Guide, API_Documentation, Coding_Standards, Deployment_Guide |
| **Security** | Security_Policy, Incident_Response, Access_Control, Disaster_Recovery |
| **Product** | Product_Overview, User_Guide, Release_Notes, FAQ |
| **Finance** | Expense_Policy, Procurement, Travel_Policy |
| **Customer_Support** | Support_SOP, Escalation_Guide, SLA |
| **Legal** | NDA, Privacy_Policy, Compliance |

All company names, people, and figures are **fictional**, created specifically for this project.

## 2. The Manifest (`AcmeTech_Manifest.json`)

A metadata index of every document — filename, path, category, title, `doc_id`, version,
effective date, and section headings. Use this to:

- Drive your ingestion/chunking pipeline (chunk by section heading — they're numbered and
  consistent, e.g. `"3. Working Hours and Attendance"`).
- Attach metadata to each chunk for filtered retrieval (e.g., "search only Security docs").
- Validate that generated citations point to real source documents.

## 3. The Evaluation Set (`AcmeTech_RAG_TestSet.json`)

**200 grounded question–answer pairs** for evaluating both retrieval and generation quality.

| Question type | Count | Purpose |
|---|---|---|
| `single_hop` | 180 | Answerable from one document/section — tests basic retrieval + generation accuracy |
| `multi_hop` | 12 | Requires combining facts from two documents — tests multi-document reasoning |
| `negative` | 8 | Nothing in the KB answers these — tests whether your system hallucinates instead of saying "not covered" |

Each question object contains:

```json
{
  "id": "Q001",
  "question": "How long is the probationary period for new hires at AcmeTech?",
  "ground_truth_answer": "90 days, with a possible 30-day extension at manager discretion.",
  "source_document": "HR/HR_Policy.pdf",
  "category": "HR",
  "question_type": "single_hop",
  "difficulty": "easy"
}
```

Category breakdown: HR 37 · Engineering 34 · Security 29 · Product 24 · Finance 25 ·
Customer_Support 23 · Legal 20 · General (negative) 8.

---

## 🚀 Suggested RAG pipeline

1. **Ingest & chunk**: Parse each PDF (`pypdf`, `pdfplumber`, or `unstructured`) and split by
   section heading. 300–600 token chunks with heading-aware splitting work well given the
   document structure here.
2. **Tag metadata**: Attach `doc_id`, `category`, `title`, `version` from the manifest to each
   chunk.
3. **Embed & index**: Embed chunks (OpenAI, Cohere, or sentence-transformers) into a vector
   store (Chroma, FAISS, Pinecone, Weaviate, etc.).
4. **Retrieve & generate**: For each question in the test set, retrieve top-k chunks and
   generate an answer grounded in them.
5. **Evaluate**: Compare against `ground_truth_answer`:
   - **Retrieval quality** — Recall@k / MRR: did the correct `source_document` get retrieved?
   - **Generation quality** — exact-match on key facts, or LLM-as-judge scoring against the
     ground truth.
   - **Faithfulness / hallucination** — check that the 8 `negative` questions are correctly
     answered as "not covered" rather than fabricated.
   - **Multi-hop reasoning** — check whether the system retrieves and synthesizes chunks from
     *both* relevant documents for `multi_hop` questions.

---

## Notes

- This is a **synthetic** dataset built for prototyping and evaluation — not real company data.
- Facts are internally consistent across documents (e.g., the same escalation SLAs referenced
  in both `SLA.pdf` and `Escalation_Guide.pdf`), which supports realistic multi-hop testing.
- Feel free to extend the test set with your own questions following the same JSON schema.
