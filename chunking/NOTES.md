# Phase 2 Notes: Chunking — Paragraph Chunking

## 1. Why Chunking Matters in RAG
An embedding model converts text into a fixed-size vector.
- If a chunk is **too large** (e.g., an entire PDF), its vector averages too many unrelated topics, hurting retrieval precision.
- If a chunk is **too small** (e.g., a single heading), it lacks enough context for the LLM to answer accurately.

**Goal:** Split documents into self-contained, semantically coherent pieces that fit comfortably inside your embedding model's token limit.

---

## 2. Why Paragraph Chunking?
| Strategy | How it splits | Pros | Cons |
| :--- | :--- | :--- | :--- |
| **Fixed-size** | Every $N$ characters/tokens | Simple, uniform size | Cuts mid-sentence or mid-idea |
| **Paragraph** | On `\n\n` boundaries | Respects author's natural topic breaks | Paragraphs vary in length |
| **Semantic** | Using embedding similarity between sentences | Very coherent | Slower, requires extra model calls |

Paragraph chunking is a great default when your cleaned text preserves `\n\n` breaks (which we did in Phase 1!).

---

## 3. Handling Edge Cases (`MIN_CHARS` & `MAX_CHARS`)
Pure `\n\n` splitting can produce tiny 1-line headings or huge walls of text. In `02_paragraph_chunking.ipynb`, we bound every chunk with `MIN_CHARS = 200` and `MAX_CHARS = 1200`:
1. **Merging short paragraphs**: Consecutive short paragraphs are buffered together until they reach `MIN_CHARS` (without exceeding `MAX_CHARS`).
2. **Splitting oversized paragraphs**: Any single paragraph longer than `MAX_CHARS` is split on sentence boundaries (`(?<=[.!?])\s+`) so no sentence is cut in half.

---

## 4. Output Format & Metadata (`chunks.jsonl`)
Each chunk is saved in `chunking/output/chunks.jsonl` with:
```json
{
  "chunk_id": "Customer_Support_Escalation_Guide.pdf_p1_c0",
  "source_file": "Escalation_Guide.pdf",
  "department": "Customer_Support",
  "page_number": 1,
  "chunk_index": 0,
  "char_count": 485,
  "text": "..."
}
```
- `chunk_id`: Unique identifier for deduplication and vector DB upserts.
- `department`, `source_file`, `page_number`: Carried forward from Phase 1 for **metadata filtering** and **citations**.

---

## 5. Key Takeaways for Phase 3 (Embeddings & Vector Store)
- Your chunks are now ready to be embedded (e.g., `sentence-transformers` or OpenAI/Gemini embeddings) and stored in a vector database (e.g., Chroma, Qdrant, FAISS, or pgvector).
