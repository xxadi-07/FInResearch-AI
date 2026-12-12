# FinResearch AI – Financial Research Assistant

FinResearch AI is a Retrieval-Augmented Generation (RAG) app for financial analysts. You upload annual reports, quarterly results and investor presentations as PDFs. You can then ask questions about them, compare companies, and generate structured summaries. Every answer is grounded in the uploaded documents and cites the document name and page number.

![Dashboard](screenshots/dashboard.png)

## Problem statement

Analysts spend hours searching long PDF reports for revenue figures, risk factors and management commentary. General-purpose chatbots answer quickly but can invent numbers, which is unacceptable in finance. FinResearch AI answers **only from the documents you upload**, shows the exact passages it used, and says clearly when the information is not in the reports.

## Features

| Area | What it does |
|---|---|
| **Document upload** | Upload multiple PDFs and tag them with company, financial year and document type (Annual Report, Quarterly Results or Investor Presentation). **Process Documents** extracts the text with PyMuPDF and splits it into chunks of about 1,000 characters with 200 characters of overlap. Each chunk keeps its page number. The chunks are embedded and stored in ChromaDB. If the same document is uploaded again, it is detected and skipped. |
| **AI Research Assistant** | A chat interface that uses the top 5 similar chunks, filtered by company, year and document type. Gemini answers with `[Source N]` citations. Source cards show the document, page, similarity and excerpt. Conversation history supports follow-up questions. If nothing relevant is found, the app says so and does not call the LLM. |
| **Automatic grounding checks** | Each answer gets badges. The app checks that every citation points to a passage that was actually retrieved. It also flags any number in the answer that does not appear in those passages. |
| **Company Comparison** | Compares revenue, net profit, operating profit, debt, revenue growth, net margin and operating margin. **Reported figures** come from a CSV or from document extraction. **Calculated ratios** are computed in Pandas. Missing inputs show **"Data unavailable"**. Business segments and risks are compared separately and labelled **AI-generated interpretation**. |
| **Verified figure extraction** | Gemini looks up figures in the documents. A figure is accepted only if the quoted sentence appears word for word on the cited page and contains the number. Every other figure is rejected and listed in an audit table. |
| **Report Summarizer** | Writes a 7-section structured summary with citations: overview, revenue and profitability, segments, developments, risks, opportunities and outlook. You can download it as Markdown. |
| **Document Library** | Shows each document's name, company, year, type, processing status, pages and chunks. Deleting a document removes it together with all its vectors. |
| **Dashboard** | Shows the number of indexed documents, companies and financial years, plus recent uploads and quick question buttons. |

## Technology stack

| Layer | Technology |
|---|---|
| Frontend | Streamlit |
| Language | Python 3.12+ |
| LLM | Google Gemini via the Google GenAI Python SDK (`google-genai`). Default model: `gemini-3.8-flash` |
| Embeddings | Sentence Transformers `all-MiniLM-L6-v2` (384-dimensional, normalised) |
| Vector database | ChromaDB (persistent, cosine distance) |
| PDF processing | PyMuPDF |
| Data analysis | Pandas |
| Configuration | python-dotenv locally, Streamlit secrets in production |
| Deployment | Streamlit Community Cloud + GitHub |

There is no LangChain. The RAG pipeline is about 150 lines of plain Python in `rag.py`, so each step is easy to follow.

## Architecture

```mermaid
flowchart LR
    U[User / Streamlit UI<br/>app.py] -->|PDFs + metadata| I[ingest.py]
    I --> P[utils/pdf_processor.py<br/>PyMuPDF extract + chunk]
    P --> E[utils/embeddings.py<br/>all-MiniLM-L6-v2]
    E --> C[(ChromaDB<br/>chroma_db/)]
    I --> R[(document_manager.py<br/>data/documents.json)]
    U -->|question + filters| G[rag.py]
    G -->|embed query| E
    G -->|top-5 similarity search<br/>+ metadata filter| C
    G -->|context + rules| L[Gemini API]
    L -->|answer + Source N| G
    G -->|answer, sources, checks| U
    U -->|CSV / verified figures| F[financial_analysis.py<br/>Pandas ratios]
```

### RAG workflow

```
PDF Upload → Text Extraction (PyMuPDF) → Chunking (1000 / 200 overlap, per page)
→ Embedding (MiniLM) → ChromaDB storage (with metadata)
→ User Query → Query embedding → Similarity search (top 5, company/year/type filter, similarity ≥ 0.25)
→ Context with numbered sources → Gemini (temperature 0.1, strict grounding rules)
→ Answer with [Source N] citations → citation + number checks → Source cards
```

Guardrails against invented numbers:
1. The system prompt says to answer only from the excerpts, copy figures exactly, and label any calculation.
2. If no passage is relevant enough, the app returns "The uploaded reports do not contain sufficient information…" **without calling the LLM**.
3. `check_answer()` flags any number in the answer that is not present in the retrieved text.
4. Financial ratios are computed in Python, never by the LLM. Extracted figures must match the source text word for word.

## Project structure

```
finresearch-ai/
├── app.py                  # Streamlit UI (5 pages)
├── ingest.py               # PDF → chunks → embeddings → ChromaDB, duplicate detection
├── rag.py                  # Retrieval, Gemini client, grounded answers, summaries, checks
├── financial_analysis.py   # CSV loading, ratio formulas, comparison table, verified extraction
├── document_manager.py     # Document registry (status) and deletion
├── utils/
│   ├── pdf_processor.py    # PyMuPDF text extraction and chunking
│   └── embeddings.py       # Sentence Transformers embeddings
├── tests/
│   ├── test_rag.py         # 34 automated tests (offline, fake LLM)
│   ├── eval_dataset.json   # 18 evaluation questions (14 answerable, 4 unanswerable)
│   ├── run_eval.py         # Live evaluation against Gemini
│   └── sample_docs.py      # Generates fictional sample reports
├── data/
│   └── sample_financials.csv  # Figures for the fictional sample companies
├── chroma_db/              # Vector store (created at runtime, git-ignored)
├── screenshots/
├── .streamlit/config.toml  # Dark theme
├── .streamlit/secrets.toml.example
├── requirements.txt
├── .env.example
└── .gitignore
```

## Installation

```bash
git clone https://github.com/<your-username>/finresearch-ai.git
cd finresearch-ai
python -m venv venv
source venv/bin/activate          # Windows: venv\Scripts\activate
pip install -r requirements.txt
```

On the first run the embedding model (about 90 MB) is downloaded from Hugging Face.

## Environment variable setup

1. Get a free API key from [Google AI Studio](https://aistudio.google.com/apikey).
2. Copy the example file and add your key:

```bash
cp .env.example .env
# edit .env:  GEMINI_API_KEY=your-key
```

Optionally set `GEMINI_MODEL` to use a different Gemini model.

The app looks for the key in **Streamlit secrets** first (production) and then in the **environment / `.env`** (local). `.env` and `.streamlit/secrets.toml` are git-ignored.

## Run locally

```bash
streamlit run app.py
```

Then open http://localhost:8501.

To try the app with demo data, generate the fictional sample reports and upload them in **Document Library**:

```bash
python -m tests.sample_docs        # writes samples/*.pdf
```

Tag `apex_renewables_annual_report_fy2025.pdf` as *Apex Renewables Ltd, FY2025, Annual Report* and the Meridian file as *Meridian Retail Corp, FY2025*. On the Company Comparison page, click **Load sample data** to load the matching figures.

### Tests and evaluation

```bash
pytest -q                 # 34 offline tests, no API key needed
python -m tests.run_eval  # live evaluation with Gemini (needs GEMINI_API_KEY)
```

`run_eval` reports five measures over the 18-question dataset:
- retrieval relevance (hit@5)
- faithfulness: every number in the answer appears in the retrieved context
- citation correctness
- answer correctness: the expected key facts are present
- handling of unanswerable questions

## Deploy online (Streamlit Community Cloud)

1. **Push to GitHub.** Create a repository and push the project. `.gitignore` already keeps `.env`, secrets, uploaded documents and the vector store out of git.
   ```bash
   git init && git add . && git commit -m "FinResearch AI"
   git branch -M main
   git remote add origin https://github.com/<your-username>/finresearch-ai.git
   git push -u origin main
   ```
2. Go to [share.streamlit.io](https://share.streamlit.io), sign in with GitHub and click **Create app**, then **Yup, I have an app**.
3. Choose your **repository**, the **branch** (`main`) and the **main file path** (`app.py`).
4. Open **Advanced settings**:
   - **Python version:** 3.12 (the default) or newer.
   - **Secrets:** paste
     ```toml
     GEMINI_API_KEY = "your-gemini-api-key"
     ```
   Then click **Save**.
5. Click **Deploy**. The first build installs PyTorch (CPU build) and the other dependencies, so it takes a few minutes.

To change the key later, open the app's **Settings → Secrets**.

> **Important: storage is temporary.** Streamlit Community Cloud has ephemeral local storage. Uploaded PDFs, the document registry and the ChromaDB index are **lost whenever the app restarts, sleeps or is redeployed**, and you will need to upload documents again. This keeps the project free and simple, with no paid database. The app shows this note on the dashboard and in the sidebar.

## Example questions

- What was the company's revenue in FY2025?
- What were the major risks identified in the annual report?
- Explain the company's revenue growth.
- What caused the decline in operating margins?
- What are the major business segments?
- Summarize the management discussion and analysis.
- What are the company's future growth opportunities?
- Explain the company's debt position.

## Screenshots

| Research assistant with source cards | Company comparison |
|---|---|
| ![Assistant](screenshots/assistant.png) | ![Comparison](screenshots/comparison.png) |

| Document library |
|---|
| ![Library](screenshots/library.png) |

*The screenshots were taken without a Gemini key, so the assistant shows the retrieved passages instead of a generated answer.*

## Limitations and future improvements

- **Scanned PDFs**: no OCR. Image-only pages are skipped, and a document with no text is marked *Failed*.
- **Tables**: financial tables are read as plain text. Automatic extraction only handles the figures that the verification step can confirm. A CSV upload is the reliable route for structured figures.
- **Ephemeral storage on Streamlit Cloud**: documents must be re-uploaded after a restart. A future version could use a hosted vector database.
- **Retrieval**: the app uses pure vector search with a small general-purpose embedding model. Hybrid keyword + vector search, re-ranking or a finance-tuned embedding model would improve recall for very specific facts.
- **Single user**: there are no accounts, and documents are shared by everyone using the same app instance. Do not upload confidential documents to a public deployment.
- **Evaluation**: the evaluation set is small and based on fictional reports. It should be extended with real filings before relying on the app's accuracy.

## Disclaimer

FinResearch AI is a research aid, not investment advice. Always verify figures against the original filings. The sample companies and all their figures are fictional.
