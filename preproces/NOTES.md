# Phase 1 Notes: Preprocessing — OCR Parsing & Text Cleaning

## 1. Why Preprocessing Matters in RAG
In a Retrieval-Augmented Generation (RAG) system, **garbage in = garbage out**.
If raw documents contain broken words, weird Unicode symbols, stray page numbers, or missing text (e.g., from scanned PDFs), then:
- **Chunking** splits sentences in the wrong places.
- **Embeddings** capture noise instead of meaning.
- **Retrieval** misses relevant passages or returns messy context to the LLM.

Phase 1 solves this by **parsing** raw files into plain text and **cleaning** that text into a consistent, metadata-rich format.

---

## 2. Parsing: Native PDF Extraction vs. OCR

| Approach | How it works | Pros | Cons |
| :--- | :--- | :--- | :--- |
| **Native PDF** (`pypdf`, `pdfplumber`) | Reads embedded text streams stored inside the PDF | Very fast, exact characters | Fails on scanned PDFs, images, or complex layouts |
| **OCR** (`pdftoppm` + `Tesseract`) | Converts each page to an image, then visually recognizes characters | Works on scanned docs, images, and digital PDFs alike | Slower; can introduce minor character/spacing artifacts |

### How Our OCR Pipeline Works
1. **Rasterization (`pdf2image.convert_from_path`)**: Uses `pdftoppm` under the hood to render each PDF page as a PIL Image at `dpi=200`.
   - *Why `dpi=200`?* Higher DPI (e.g., 300) improves tiny-font accuracy but slows down processing and uses more memory. 200 DPI is a practical balance for standard enterprise documents.
2. **Optical Character Recognition (`pytesseract.image_to_string`)**: Calls the Tesseract OCR engine (`lang="eng"`) on each page image to extract raw text.

---

## 3. Text Cleaning & Normalization
Raw OCR output almost always needs post-processing before chunking. In `clean_ocr_text()`, we apply 6 targeted steps:

1. **Unicode Normalization (`unicodedata.normalize("NFKC", text)`)**
   - Converts compatibility characters (like ligatures `ﬁ` → `fi`, curly quotes, full-width characters) into standard ASCII/Unicode forms.
2. **Control Character Removal**
   - Strips invisible non-printable characters (`\x00`–`\x1f`, `\x7f`) while preserving newlines (`\n`) and tabs (`\t`).
3. **Hyphenated Line-Break Rejoining**
   - OCR often splits words across lines: `docu-\nment`. Regex `r"(\w)-\s*\n\s*(\w)"` rejoins them into `document`.
4. **Standalone Page Number Removal**
   - Lines like `Page 3` or `3` alone on a line add noise to embeddings, so we strip them with `r"(?m)^\s*(?:Page\s+)?\d+\s*$"`.
5. **Horizontal Whitespace Collapsing**
   - Multiple spaces/tabs (`[ \t]+`) are collapsed into a single space.
6. **Paragraph Preservation**
   - 3+ consecutive newlines (`\n{3,}`) are collapsed to `\n\n` so paragraph boundaries remain intact for Phase 2 (Chunking).

---

## 4. Output Format & Metadata (`cleaned_documents.jsonl`)
We save each non-empty page as a JSON line in `preproces/output/cleaned_documents.jsonl`:

```json
{
  "source_file": "FAQ.pdf",
  "department": "Product",
  "page_number": 1,
  "char_count": 1420,
  "text": "..."
}
```

### Why JSONL + Metadata?
- **JSONL (JSON Lines)** is streamable—you can read one document at a time without loading the entire dataset into RAM.
- **Metadata** (`source_file`, `department`, `page_number`) enables **metadata filtering** (e.g., *"search only HR policies"*) and **accurate citations** in the final RAG answer.

---

## 5. Key Takeaways for Phase 2 (Chunking & Embeddings)
- Clean text + preserved paragraph breaks (`\n\n`) make **Recursive Character** or **Semantic Chunking** much cleaner.
- Never discard metadata during preprocessing—carry it forward into your vector database!
