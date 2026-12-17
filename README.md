# Simple RAG with LangChain and Gemini

A step-by-step notebook that answers questions using **only** the content of a PDF. If the answer isn't in the document, it says so instead of guessing.

Every step explains what it does and why, so the notebook also works as an introduction to retrieval-augmented generation (RAG).

## How it works

```mermaid
flowchart LR
    A[PDF] --> B[Split into chunks]
    B --> C[Gemini embeddings]
    C --> D[(FAISS index)]
    Q[Question] --> R[Retriever<br/>score threshold]
    D --> R
    R --> P[Prompt with rules]
    P --> L[Gemini]
    L --> O[Answer or refusal]
```

| Step | Component | Choice |
|---|---|---|
| Load | `PyPDFLoader` | One document per page, keeping page numbers |
| Split | `RecursiveCharacterTextSplitter` | 1,400 characters with 150 overlap |
| Embed | `GoogleGenerativeAIEmbeddings` | `gemini-embedding-001` |
| Store | FAISS | In memory |
| Retrieve | Score threshold retriever | Up to 3 chunks scoring at least 0.5 |
| Generate | `ChatGoogleGenerativeAI` | `gemini-2.5-flash-lite` |

## Keeping answers grounded

Two layers stop the model from answering beyond the PDF:

1. **Retriever threshold:** if no chunk is relevant enough, the model receives no context.
2. **Prompt rules:** the model must use only the context, and reply with a fixed refusal sentence when the answer isn't there.

## Results

Tested on an 82-page set of Python notes, split into 97 chunks:

| Question | Expected | Result |
|---|---|---|
| Who created Python? | Answer | ✅ Answered correctly |
| What is the capital of France? | Refuse | ✅ Refused |
| What is a Python decorator? (not in the notes) | Refuse | ✅ Refused |

In a retrieval-only check, all 5 in-scope questions returned 3 chunks, and both unrelated questions returned none.

## Run it

```bash
git clone https://github.com/Sam5796/Simple-RAG-LangChain-Gemini.git
cd Simple-RAG-LangChain-Gemini
pip install -r requirements.txt
jupyter notebook simple_rag.ipynb
```

1. Put a text-based PDF in the folder and set `PDF_PATH` in the notebook. The PDF used for testing isn't included.
2. Run the cells in order and enter your Gemini API key when asked. The key is never saved in the notebook.
3. Change the test questions to suit your own PDF.

## Limitations

- Scanned PDFs aren't supported, because they contain images instead of text.
- The index is rebuilt on every run.
- The threshold was checked on one document and may need adjusting for others.

## Next version

[PDF RAG Q&A Assistant](https://github.com/Sam5796/PDF-RAG-QA-Assistant) builds on this idea with a Streamlit app, PDF uploads, a Qdrant vector database and page citations.

## Author

**Samarth Naik** · [GitHub](https://github.com/Sam5796)
