# Phase 3 Notes: Contextual Embeddings & Pinecone Vector Store

## 1. What Is Contextual Embedding?
A standard embedding encodes only the raw chunk text. If a chunk says *"Requests must be submitted 14 days in advance"*, the embedding doesn't know whether that rule is about **Leave**, **Travel**, or **Procurement**.

**Contextual Embedding** solves this by prepending structural context before embedding:
```text
[Department: HR | File: Leave_Policy.pdf | Page: 2]
Requests must be submitted 14 days in advance...
```
This gives the embedding model (`BAAI/bge-small-en-v1.5`, 384 dimensions) the exact document and department context, improving retrieval precision.

---

## 2. Adding RBAC / ACL Metadata
Before storing vectors in Pinecone, we attach `allowed_roles` and `sensitivity` to every chunk:
- `HR` → `["hr_team", "manager", "admin"]` (`confidential`)
- `Finance` → `["finance_team", "manager", "admin"]` (`confidential`)
- `Security` → `["security_team", "engineering", "admin"]` (`restricted`)
- `Legal` → `["legal_team", "admin"]` (`restricted`)
- `Engineering` → `["engineering", "admin"]` (`internal`)
- `Product` / `Customer_Support` → `["all_employees"]` (`public_internal`)

---

## 3. How Pinecone Works in Your RAG Pipeline
1. **Create an Index**:
   - `dimension=384` (must match your embedding model's output size).
   - `metric="cosine"` (paired with `normalize_embeddings=True`).
2. **Upsert in Batches**:
   - Upload `{id, values, metadata}` in batches of 100.
3. **Query with RBAC Pre-Filtering**:
   ```python
   index.query(
       vector=query_vector,
       top_k=3,
       include_metadata=True,
       filter={"allowed_roles": {"$in": [user_role]}},
   )
   ```
   Pinecone filters out unauthorized chunks **before** returning results—so restricted policies never reach the LLM for unauthorized roles.
