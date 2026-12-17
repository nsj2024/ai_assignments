# Retrieval-Augmented Generation (RAG) for a Machine Learning Textbook

This notebook implements an end-to-end Retrieval-Augmented Generation (RAG) pipeline over a PDF textbook. It extracts and cleans the textbook text, splits it into overlapping chunks, creates semantic embeddings, stores those embeddings in a FAISS vector index, retrieves relevant passages for a question, and uses the Gemini API to generate an answer grounded in the retrieved passages.

## Project overview

The notebook is organized into the following stages:

1. **Document upload and exploration** – Uploads a PDF in Google Colab, extracts text page by page, and reports the total number of pages, empty pages, and pages containing very little text.
2. **Text cleaning and chunking** – Repairs common PDF line-break hyphenation issues, reduces excessive blank lines, and splits each non-empty page into overlapping chunks.
3. **Embedding generation and vector indexing** – Encodes each chunk with the `all-MiniLM-L6-v2` Sentence Transformers model and stores the normalized vectors in a FAISS inner-product index.
4. **Similarity search** – Embeds a question and retrieves the top-*k* most similar chunks, retaining their page numbers and similarity scores.
5. **Grounded answer generation** – Builds a prompt containing the retrieved textbook excerpts and asks Gemini to answer using only those excerpts, with page citations.
6. **Demonstration and interactive Q&A** – Runs sample questions, includes an out-of-domain question as a grounding check, and then starts an interactive question-and-answer loop.

## Technologies and libraries

- **Python** – Main implementation language.
- **PyMuPDF (`fitz`)** – Extracts text from PDF pages.
- **LangChain Text Splitters** – Splits extracted text into chunks.
- **tiktoken** – Counts tokens using the `cl100k_base` encoding.
- **Sentence Transformers** – Generates semantic embeddings using `all-MiniLM-L6-v2`.
- **FAISS (`faiss-cpu`)** – Stores vectors and performs similarity search.
- **NumPy** – Converts embeddings to the `float32` format required by the FAISS index.
- **Google Gen AI SDK (`google-genai`)** – Sends retrieved context to the Gemini model.

## Pipeline configuration

| Component | Configuration in the notebook |
|---|---|
| Source document | `intro-to-ml-book.pdf` |
| Text extraction | Page-by-page extraction with PyMuPDF |
| Text cleanup | Joins words split by hyphenation across lines and collapses runs of three or more newlines |
| Tokenizer | `cl100k_base` |
| Chunk size | 750 tokens |
| Chunk overlap | 100 tokens |
| Embedding model | `all-MiniLM-L6-v2` |
| Vector index | FAISS `IndexFlatIP` |
| Vector similarity | Inner product over normalized embeddings (cosine similarity) |
| Default retrieval count | `k=5` |
| Gemini model | `gemini-3.5-flash-lite` |
| Generation temperature | `0.1` |

The chunking and model settings above describe the notebook as written. They can be adjusted when experimenting with different documents or retrieval quality.

## Requirements

The first notebook cell installs the required packages:

```bash
pip install -q pymupdf langchain-text-splitters tiktoken sentence-transformers faiss-cpu google-genai
```

The notebook uses `google.colab.files.upload()`, so its upload workflow is designed for **Google Colab**. A local Jupyter environment will need a different file-upload method.

## How to run

1. Open `RAG_assignment3.ipynb` in Google Colab.
2. Run the dependency-installation cell.
3. Run the upload cell and select the PDF file. The notebook expects the uploaded file to be named **`intro-to-ml-book.pdf`**, as specified by `pdf_path` in the document-processing cell.
4. Run the document exploration and chunking cell. Review the page statistics, number of chunks, and average chunk token count.
5. Run the embedding and FAISS cell. This downloads/loads the embedding model, creates embeddings for the chunks, and builds the in-memory vector index.
6. Run the retrieval experiment. It compares retrieval with `k=3`, `k=5`, and `k=7` for the sample overfitting/underfitting question.
7. Configure your Gemini API key as described below, then run the answer-generation cell.
8. Review the sample Q&A results. The notebook then prompts for questions; type `exit` to stop the interactive loop.

> **Execution order matters:** Run the notebook cells from top to bottom. The later cells depend on variables and functions created earlier, including `pages_data`, `chunks`, `embedder`, `vector_index`, and `retrieve_chunks`.

## Gemini API key setup

The notebook currently contains this placeholder:

```python
os.environ["GEMINI_API_KEY"] = "YOUR_GEMINI_API_KEY_HERE"
client = genai.Client()
```

Replace the placeholder with your own Gemini API key before running the generation cell. Do not commit a real API key to Git or publish it in the notebook.

For a safer setup in Google Colab, store the key in Colab Secrets and retrieve it at runtime, or set it as an environment variable outside the notebook. For example, if the environment variable is already configured:

```python
import os
from google import genai

client = genai.Client(api_key=os.environ["GEMINI_API_KEY"])
```

Keep credentials private and rotate the key if it is accidentally exposed.

## How retrieval works

Each non-empty PDF page is cleaned and split independently. Every chunk stores:

- A unique chunk identifier, such as `p3_c2`
- Its original PDF page number
- Its token count
- Its extracted text

The embedding model converts each chunk into a 384-dimensional vector. The notebook normalizes these vectors and adds them to a FAISS `IndexFlatIP` index. At query time, the question is embedded and normalized in the same way. FAISS then returns the top-*k* chunks by inner product, which corresponds to cosine similarity for normalized vectors.

The retrieved page numbers and similarity scores are retained so the generated answer can identify its supporting textbook pages.

## Grounding and out-of-domain test

The prompt instructs Gemini to:

- Answer using only the retrieved textbook excerpts.
- Cite page numbers in the form `(Page X)` for claims.
- Explicitly say when the answer cannot be found in the supplied excerpts.
- Avoid outside knowledge and fabricated facts.

The demonstration includes questions about k-Nearest Neighbors and cross-validation, plus an unrelated chocolate-cake question. The unrelated question is intended to test whether the system follows its instruction when the retrieved textbook context does not support an answer.

## Important notes and limitations

- **PDF quality:** Text extraction quality depends on the PDF. Image-only or scanned pages may require OCR; OCR is not implemented in this notebook.
- **Page-level chunking:** Each page is split separately, so a passage spanning two pages may be represented in separate chunks.
- **In-memory index:** The FAISS index and embeddings are created during notebook execution and are not saved to persistent storage by the current code. Re-running the embedding cell rebuilds them.
- **Retrieval is approximate to meaning, not a guarantee of relevance:** Similarity scores rank candidate passages; they do not prove that a passage fully answers a question.
- **Grounding is prompt-based:** The prompt encourages source-grounded responses, but generated answers should still be checked against the cited pages.
- **API and model availability:** Gemini access requires a valid API key and availability of the model name configured in the notebook.
- **Interactive loop:** The final cell waits for user input. In notebook environments, use `exit` to end the loop.

## Repository contents

```text
.
├── RAG_assignment3.ipynb
└── README.md
```

Place the source PDF (`intro-to-ml-book.pdf`) in the Colab session when prompted. It is an input to the notebook and is not included in the repository structure above unless you add it yourself.

## Possible future improvements

- Add OCR support for scanned PDF pages.
- Persist the FAISS index and chunk metadata so embeddings do not need to be regenerated for every session.
- Add configurable chunk size, overlap, and retrieval count.
- Evaluate retrieval quality with a set of representative questions and expected source pages.
- Add answer-level evaluation for citation correctness and faithfulness to retrieved context.
- Handle missing or invalid API credentials with a clear validation message.
- Add a local Jupyter execution path in addition to the Google Colab upload flow.

## License

No license is specified in the notebook. Add a license file and update this section if you intend to distribute the project.
