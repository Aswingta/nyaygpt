# NyayGPT / VidhiAI

NyayGPT (also known as VidhiAI) is a local-host, RAG-powered AI legal assistant for Indian law.
It answers legal questions using a curated knowledge base and Google Gemini, and provides a simple
React-based chat UI and upload workflow suitable for a buildathon demo.

> **Disclaimer:** I am not a lawyer. This system is for informational purposes only and is not a
> substitute for legal advice from a qualified advocate.

## Folder structure

```text
nyaygpt/
  backend/
    main.py
    retriever.py
    ingest.py
    utils.py
    templates/
      system_prompt.txt
      rag_prompt.txt
    requirements.txt
  frontend/
    index.html
    package.json
    vite.config.mts
    public/
    src/
      main.jsx
      App.jsx
      api.js
      styles.css
      components/
        ChatBox.jsx
        UploadBox.jsx
        SourceList.jsx
  data/
    legal_db.json
    vectors.faiss          # built at runtime
  uploads/
  .env
  README.md
```

## Prerequisites

- Python 3.11+
- Node.js 18+ (for the React frontend)
- Tesseract OCR installed and on PATH (for scanned PDF OCR)
- A Google Gemini API key with access to text generation and embeddings

On Windows, you can install Tesseract using the official installer from
<https://github.com/UB-Mannheim/tesseract/wiki> and ensure `tesseract.exe` is available in your PATH.

## Backend setup

1. Create and activate a virtual environment (recommended):

   ```bash
   python -m venv .venv
   source .venv/bin/activate  # PowerShell: .venv\Scripts\Activate.ps1
   ```

2. Install backend dependencies:

   ```bash
   pip install -r backend/requirements.txt
   ```

3. Configure environment variables in `.env` (already created):

   ```bash
   GEMINI_API_KEY=your_real_key_here
   GEMINI_CHAT_MODEL=gemini-1.5-flash
   GEMINI_EMBED_MODEL=text-embedding-004
   NYAYGPT_INDEX_METADATA=data/vectors.faiss.meta.json
   ```

4. Run the backend (from the project root):

   ```bash
   uvicorn backend.main:app --reload --port 8000
   ```

   The API will be available at `http://localhost:8000`.

### RAG and FAISS index

- The initial knowledge base is in `data/legal_db.json` (IPC sections, Constitution articles,
  and key Acts like Consumer Protection, Domestic Violence, and Motor Vehicles).
- On first startup, the backend will build a FAISS index from `legal_db.json`, write it to
  `data/vectors.faiss`, and persist metadata to `data/vectors.faiss.meta.json`.
- Ensure `.env` points `NYAYGPT_INDEX_METADATA` to `data/vectors.faiss.meta.json` so the retriever
  can load chunk-level metadata.

Rebuilding the index manually:

```bash
python -m backend.rebuild_index  # optional helper script if you add one later
```

(For now, you can simply restart the backend after changing `legal_db.json`.)

### Ingestion endpoint

The `/ingest` endpoint lets you upload additional PDFs or text files and append them to
`data/legal_db.json` and the FAISS index.

Example (using `curl`):

```bash
curl -X POST "http://localhost:8000/ingest" \
  -F "file=@path/to/document.pdf" \
  -F "act=Custom Act" \
  -F "section=Custom Section"
```

After ingestion, the backend automatically rebuilds the FAISS index.

## Frontend setup

1. Install dependencies (from `frontend/`):

   ```bash
   cd frontend
   npm install
   ```

2. Run the dev server:

   ```bash
   npm run dev
   ```

3. Open the app in your browser at the URL shown in the terminal (usually `http://localhost:3000`).

By default, the frontend talks to the backend at `http://localhost:8000`. You can override this by
setting `VITE_API_BASE` in a `.env` file under `frontend/`.

## Deployment

You can host the frontend as static files on GitHub Pages and run the backend on a free service like Render or Railway.

### Frontend on GitHub Pages

This repository includes a workflow at `.github/workflows/deploy-frontend.yml` that builds and deploys `frontend/dist` to GitHub Pages on pushes to `main`.

1. Set the backend URL for builds via a repository secret:

   - GitHub → Settings → Secrets and variables → Actions → New repository secret
   - Name: `VITE_API_BASE`
   - Value: your backend public URL, e.g. `https://your-service.onrender.com`

2. Push to `main` to trigger the workflow.

3. Enable Pages:

   - Repo Settings → Pages → Source: GitHub Actions

The workflow builds with a base path matching your repository name so assets resolve at `https://<user>.github.io/<repo>/`.

### Backend on Render (free)

1. Create a new Web Service from your GitHub repo.

2. Environment variables:

   ```bash
   GEMINI_API_KEY=your_real_key
   GEMINI_CHAT_MODEL=gemini-1.5-flash
   GEMINI_EMBED_MODEL=text-embedding-004
   NYAYGPT_INDEX_METADATA=data/vectors.faiss.meta.json
   ```

3. Start command:

   ```bash
   uvicorn backend.main:app --host 0.0.0.0 --port $PORT
   ```

4. Copy the public URL after deploy and use it as `VITE_API_BASE` for the frontend.

Notes: if you need OCR for scanned PDFs, Render’s default runtime may not include Tesseract. Use a Docker deploy with Tesseract installed or choose a host where you can install it.

### Backend on Railway (free)

1. Create a new service → connect your repo.

2. Set the same environment variables as above.

3. Start command:

   ```bash
   uvicorn backend.main:app --host 0.0.0.0 --port $PORT
   ```

4. Use the Railway public URL as `VITE_API_BASE`.

### Connecting frontend and backend

The frontend reads the backend base URL at build time from `VITE_API_BASE` (`frontend/src/api.js`). When deploying the frontend, ensure the secret or environment variable points to your backend.

### Troubleshooting

- Backend fails to start: ensure `GEMINI_API_KEY` is set; the app requires it.
- CORS errors: by default, CORS allows all origins in development. You can restrict `allow_origins` in `backend/main.py` to your Pages domain after deployment.
- 404 assets on Pages: ensure you deploy with the repository base path; the provided workflow handles this automatically.

## How NyayGPT works (high level)

1. **/ask (Q&A)**
   - The frontend sends `{ question, lang, explain_simply }` to `POST /ask`.
   - Backend computes an embedding for the question via Gemini embeddings.
   - FAISS retrieves the top-k relevant chunks from the local knowledge base.
   - A strict RAG prompt is built using `templates/system_prompt.txt` and `templates/rag_prompt.txt`.
   - Gemini generates an answer, which is returned with:
     - `answer`: the full answer text
     - `sources`: metadata for each retrieved passage (Act, Section, title, source_url, etc.)
     - `steps`: heuristic suggested next steps
     - `disclaimer`: standard non-legal-advice disclaimer
     - `confidence`: coarse confidence label
   - The frontend shows a chat-style conversation and allows viewing the sources in a side pane.

2. **/upload (document upload)**
   - Accepts PDF or text via multipart upload.
   - Tries text extraction using `pdfminer`; if necessary, falls back to OCR via Tesseract.
   - Chunks the extracted text and calls Gemini to produce:
     - a summary,
     - a list of possible relevant laws/sections (using a light RAG hop),
     - a truncated copy of the extracted text.

3. **/ingest (admin RAG ingestion)**
   - Accepts a document upload and optional `act` and `section` labels.
   - Extracts and chunks text.
   - Appends a new entry with chunk metadata to `data/legal_db.json`.
   - Rebuilds and persists the FAISS index.

4. **/sources and /feedback**
   - `/sources` returns the full current knowledge base (`legal_db.json`).
   - `/feedback` accepts simple feedback about Q&A interactions (demo only; currently logs to stdout).

## Safety and constraints

- The backend runs a deterministic keyword filter in `/ask` to block clearly illegal or harmful
  queries (e.g., serious crime assistance, forgery, hacking).
- Every response is expected to include the disclaimer: "I am not a lawyer. This is informational only.".
- The system is designed for a local demo; all data storage (legal DB, FAISS index, uploads) is local.
- Only the Gemini API is called externally (for embeddings and generation).

## Demo script (Buildathon)

Suggested demo flow:

1. Briefly show the architecture diagram (backend + FAISS + Gemini + React UI).
2. Ask a simple question, e.g.:
   - "What is the punishment for cheating under IPC Section 420?"
   - Highlight the answer, citations, and the disclaimer.
3. Ask a constitutional question, e.g.:
   - "Explain Article 21 in simple Hindi." (toggle **Explain simply** and set language to `hi`).
4. Upload a sample consumer complaint PDF and show:
   - The summary,
   - The suggested possible laws (e.g., Consumer Protection Act, 2019).
5. Show how sources can be expanded in the side pane to inspect the exact legal text the model used.
6. Conclude by reiterating that this is a local, RAG-first assistant and **not** a substitute
   for professional legal advice.
