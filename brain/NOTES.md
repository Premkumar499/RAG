# Phase 5 Notes: Retrieval & Context Engineering (`brain/`)

## 1. What Happens in `brain/`?
This is the bridge between **Pinecone** (vector search) and your **LLM** (answer generation):
1. **RBAC-Filtered Retrieval (`retrieve_chunks`)**:
   - Embeds the user's question with `BAAI/bge-small-en-v1.5`.
   - Queries Pinecone with `top_k=15` and `filter={"allowed_roles": {"$in": [user_role]}}`.
   - Filters out weak matches (`score < 0.40`) so low-relevance chunks don't confuse the LLM.
2. **Context Engineering (`build_context`)**:
   - Takes the top `max_chunks=5` matches and formats each with a clear header:
     ```text
     [1] Source: Leave_Policy.pdf | Dept: HR | Page: 1 | Score: 0.782
     <chunk text>
     ```
   - Returns both the formatted `context_str` (for the LLM prompt) and structured `sources` (for UI citations & audit logs).

---

## 2. Why Context Engineering Matters
- **Reduces Hallucination**: Numbered `[1]`, `[2]` blocks with explicit `Source` and `Page` headers make it easy for the LLM to cite exact facts.
- **Saves Tokens**: Capping at `max_chunks=5` and filtering by `min_score=0.40` keeps the prompt focused and fast.
- **Zero-Leakage RBAC**: Because `allowed_roles` is enforced inside `retrieve_chunks()`, unauthorized roles never even see restricted text in the context window.
