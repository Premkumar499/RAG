# Enterprise RBAC RAG Pipeline — Comparative Analysis & Architecture Notes

This document summarizes **what we chose** at each phase of the RAG pipeline, **why we chose it**, and **how it compares** to alternative approaches.

---

## Phase 1: Preprocessing (Parsing & Cleaning)
- **Notebook:** [01_ocr_parsing_and_cleaning.ipynb](file:///home/premkumar/Downloads/vscode/RAG/preproces/01_ocr_parsing_and_cleaning.ipynb)
- **Notes:** [preproces/NOTES.md](file:///home/premkumar/Downloads/vscode/RAG/preproces/NOTES.md)
- **Output:** 239 cleaned pages in [cleaned_documents.jsonl](file:///home/premkumar/Downloads/vscode/RAG/preproces/output/cleaned_documents.jsonl)

| Option | How It Works | Pros | Cons | Verdict |
| :--- | :--- | :--- | :--- | :--- |
| **OCR (`pdftoppm` + `Tesseract`)** | Renders PDF pages to images (`dpi=200`) and reads text visually | Works on **both scanned and digital PDFs**; handles complex layouts | Slower than native extraction; needs regex/Unicode cleaning | **Chosen** (universal, handles any PDF) |
| **Native PDF (`pypdf` / `pdfplumber`)** | Reads embedded text streams directly | Very fast; exact characters | Fails on scanned PDFs or image-based pages | Good only if 100% digital PDFs |

---

## Phase 2: Chunking
- **Notebook:** [02_paragraph_chunking.ipynb](file:///home/premkumar/Downloads/vscode/RAG/chunking/02_paragraph_chunking.ipynb)
- **Notes:** [chunking/NOTES.md](file:///home/premkumar/Downloads/vscode/RAG/chunking/NOTES.md)
- **Output:** 990 chunks in [chunks.jsonl](file:///home/premkumar/Downloads/vscode/RAG/chunking/output/chunks.jsonl)

| Option | How It Splits | Pros | Cons | Verdict |
| :--- | :--- | :--- | :--- | :--- |
| **Paragraph Chunking (`MIN=200`, `MAX=1200`)** | Splits on `\n\n`, merges short paragraphs, splits oversized ones on sentences | Respects natural policy clauses; never cuts sentences in half | Slight variance in chunk lengths | **Chosen** (ideal for HR/Legal/Security policies) |
| **Fixed-Size Chunking** | Splits every $N$ characters/tokens | Uniform size; simple | Cuts mid-sentence and mid-rule | Too noisy for policy Q&A |
| **Semantic Chunking** | Uses embedding similarity between adjacent sentences | High topic coherence | Slow; requires extra model calls during chunking | Overkill for structured policy docs |

---

## Phase 3: Embedding & Vector Store
- **Notebook:** [03_contextual_embedding_and_pinecone.ipynb](file:///home/premkumar/Downloads/vscode/RAG/embedding/03_contextual_embedding_and_pinecone.ipynb)
- **Notes:** [embedding/NOTES.md](file:///home/premkumar/Downloads/vscode/RAG/embedding/NOTES.md)
- **Output:** 990 embedded vectors (384-dim) in [embedded_chunks.jsonl](file:///home/premkumar/Downloads/vscode/RAG/embedding/output/embedded_chunks.jsonl)

### Embedding Strategy
| Option | What It Encodes | Pros | Cons | Verdict |
| :--- | :--- | :--- | :--- | :--- |
| **Contextual Text Embedding** | Prepends `[Department \| File \| Page]` to chunk text | Preserves document context; works natively with Pinecone metadata filters | Slightly longer input text | **Chosen** (best for policy Q&A + RBAC) |
| **Graph Embedding** | Encodes entity-relationship edges (e.g., Node2Vec) | Great for multi-hop org/dependency graphs | Doesn't encode full policy text; needs a graph DB (Neo4j) | Not suitable for PDF policy RAG |

### Embedding Model Comparison
| Model | Params | Dims | Speed / Compute | Verdict |
| :--- | :--- | :--- | :--- | :--- |
| **`BAAI/bge-small-en-v1.5`** | ~33M | 384 | Fast on CPU; 100% local & private; zero API cost | **Chosen** (best balance of accuracy & size) |
| **`TaylorAI/bge-micro-v2`** | ~17M | 384 | ~2× faster on CPU; very close accuracy | Best ultra-low-compute drop-in |
| **`Snowflake/snowflake-arctic-embed-xs`** | ~22M | 384 | Built for low-compute enterprise RAG | Strong lightweight alternative |
| **`minishlab/potion-base-8M`** | ~8M | 256 | 10×–50× faster on CPU (static embeddings) | Best for tiny servers; slight accuracy trade-off |

### Vector Database
- **Pinecone (Serverless, `cosine` metric, `dimension=384`)**: Chosen for managed scaling, fast similarity search, and native **RBAC pre-filtering** (`filter={"allowed_roles": {"$in": [user_role]}}`).




1. User Query
       │
  2. Authentication          ──▶ Identify user & role (e.g., "hr_team", "all_employees")
       │
  3. Input Validation        ──▶ Check length, empty input, block prompt injection
       │
  4. Intent Classification   ──▶ Policy Q&A vs. Greeting vs. Out-of-scope
       │
  5. Query Transformation    ──▶ Rewrite vague query ("leave?" ──▶ "AcmeTech leave policy")
       │
  6. Query Routing           ──▶ Route to Pinecone (or SQL / Direct refusal)
       │
  7. Permission Filters      ──▶ Build RBAC filter: {"allowed_roles": {"$in": [user_role]}}
       │
  8. Query Embedding         ──▶ Encode query with BAAI/bge-small-en-v1.5 (384-dim)
       │
  9. Hybrid Retrieval        ──▶ Pinecone dense + keyword search (top_k = 15)
       │
 10. Reranking               ──▶ Cross-Encoder scores & picks best top_k = 5
       │
 11. Context Engineering     ──▶ Format: [Source: file | Page: X] + chunk text
       │
 12. LLM Gateway + Guardrails──▶ Grounded prompt + check for hallucinations/leaks
       │
 13. Final Answer            ──▶ Cited response returned to user





 Retrieval + Context Engineering (Foundation)

Embed the user query → query Pinecone with filter={"allowed_roles": {"$in": [user_role]}} (top_k=15).
Format the chunks cleanly with citations: [Source: Leave_Policy.pdf | Page: 2]\n<text>.

LLM Gateway + Generation (End-to-End Working)

Send the formatted context + user query to your LLM (e.g., Gemini, OpenAI, or Ollama) with a strict grounding prompt ("Answer only from context and cite sources").

Reranking (Accuracy Boost)

Insert a Cross-Encoder reranker (e.g., cross-encoder/ms-marco-MiniLM-L-6-v2) between Retrieval (top_k=15) and Context Engineering (top_k=5).
Re-run your evaluation to measure the Hit@5 jump!

Guardrails (Input + Output) (Security)

Input: Block empty queries, length abuse, and prompt-injection attempts before retrieval.
Output: Check that the LLM's answer stays grounded in the retrieved context and doesn't leak restricted info.

Query Processing (Polish)

Add query rewriting/expansion for short or vague queries (e.g., "leave?" → "What is the employee leave policy?").

Routing (Scale Later)

Add intent routing only when you introduce multiple sources (e.g., Pinecone vs. SQL database vs. out-of-scope refusal).
