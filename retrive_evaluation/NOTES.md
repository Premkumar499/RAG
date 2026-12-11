# Phase 4 Notes: Retrieval Evaluation & RBAC Security Testing

## 1. Why Evaluate Retrieval Before Generation?
If Pinecone retrieves the wrong chunks, even the best LLM will hallucinate or give wrong answers. Evaluating retrieval separately lets you isolate and measure:
- **Search quality** (Are we finding the right policy?)
- **Ranking quality** (Is the right policy at the top?)
- **Security** (Are unauthorized roles strictly blocked?)

---

## 2. Core Retrieval Metrics

| Metric | Formula / Meaning | Target |
| :--- | :--- | :--- |
| **Hit Rate@K** | % of questions where the expected `source_file` appears in the top $K$ results | $\ge 85\%$ |
| **MRR@K** | Average of $\frac{1}{\text{rank}}$ for the first matching document ($1.0$ if #1, $0.5$ if #2) | Close to `1.0` |
| **RBAC Leakage** | Number of restricted chunks (`HR`, `Legal`, `Security`) returned to `all_employees` | **0** |

---

## 3. How We Tested It
Using the 180 `single_hop` questions in `AcmeTech_RAG_TestSet.json`:
1. **Quality Test**: Embedded each question with `BAAI/bge-small-en-v1.5` and queried Pinecone (`top_k=5`) as `admin`.
2. **RBAC Security Test**: Ran 20 restricted (`HR`, `Legal`, `Security`) questions as `all_employees` with `filter={"allowed_roles": {"$in": ["all_employees"]}}` to verify **0% leakage**.
3. **Output**: Results are saved to `evaluation/output/eval_results.json`.
