# Fundamental Equity Research RAG

A retrieval-augmented Q&A app for equity research documents such as broker notes, annual and interim reports, and financial statements. You upload documents into a personal knowledge base, ask questions in a chat UI, and get streamed answers with numbered citations back to the source chunks.

The stack is a **FastAPI** backend, **Elasticsearch** for hybrid (keyword + vector) search, **PostgreSQL** for users, sessions and chat history, **Redis** for per-session quick-parse documents, and a **React + Vite** frontend. LLM, embedding and rerank calls go to **Alibaba Cloud DashScope** through its OpenAI-compatible API.

The document parsing, tokenization and search code under `backend/app/service/core/` (`deepdoc`, `rag/`) is adapted from [RAGFlow](https://github.com/infiniflow/ragflow) (Apache 2.0).

---

## How it works

```mermaid
graph TD
    U["Upload file<br>/upload_files"] --> P["Parse + chunk<br>DeepDoc parsers, ~128-token chunks"]
    P --> E["Embed chunks<br>DashScope text-embedding-v3 (1024-d)"]
    E --> ES[("Elasticsearch<br>one index per user")]

    Q["Question<br>/chat_on_docs"] --> H["Hybrid search in ES<br>full-text match + kNN, weighted fusion"]
    ES --> H
    H --> R["Rerank<br>DashScope rerank blended with term similarity, top 5"]
    R --> G["Answer generation<br>deepseek-r1, streamed over SSE"]
    QP[("Redis<br>quick-parse doc for this session")] --> G
    G --> A["Answer with ##n$$ citations<br>+ 3 suggested follow-up questions"]
    A --> PG[("PostgreSQL<br>messages, sessions")]
```

### Ingestion (knowledge base)

- `POST /upload_files` saves files under `storage/file/<session_id or user_id>/` and runs `execute_insert_process` (`backend/app/service/core/file_parse.py`).
- Parsing is done by `rag/app/naive.py`, which routes by extension: PDF (DeepDOC layout + OCR models), DOCX, DOC, XLS/XLSX, TXT and source files, Markdown, HTML and JSON. Text is split into chunks of about 128 tokens on sentence delimiters.
- Tokenization uses the bundled `huqie` dictionary (`rag/res/huqie.txt`), which supports Chinese and English text.
- Each chunk is embedded with DashScope `text-embedding-v3` (1024 dimensions) and bulk-inserted into an Elasticsearch index named after the user, using the mapping in `service/core/conf/mapping.json`. The file name is also recorded in the Postgres `knowledgebase` table.
- The DeepDOC vision models are downloaded from Hugging Face (`InfiniFlow/deepdoc`) on first use. The Docker setup points `HF_ENDPOINT` at `hf-mirror.com`.

### Retrieval

`service/core/retrieval.py` calls `Dealer.retrieval` in `rag/nlp/search_v2.py`:

1. **Hybrid search in Elasticsearch.** The question is turned into a weighted full-text query (term weights and synonyms) and a kNN query on the chunk vectors. ES fuses them with a weighted sum (0.05 text, 0.95 vector). If nothing comes back, it retries with looser thresholds.
2. **Rerank.** Candidates are rescored with the DashScope rerank API (via `llama-index-postprocessor-dashscope-rerank-custom`), blended with token similarity (0.4 term, 0.6 rerank).
3. The top 5 chunks are returned with document name and ID.

### Answering

`service/core/chat.py` (`get_chat_completion`):

- Builds a prompt from the retrieved chunks plus, if present, the session's quick-parse document from Redis (truncated to 4,000 characters).
- Streams the answer from `deepseek-r1` as Server-Sent Events. Reasoning tokens are sent with `thinking: true` so the UI can show them separately. The model is asked to cite sources as `##1$$`, which the frontend renders as citations.
- After the answer finishes, it generates three follow-up questions (`qwen2.5-7b-instruct`), saves the turn to Postgres, and names new sessions (`qwen2.5-72b-instruct`).

### Quick parse (per-chat attachment)

`POST /quick_parse` lets you attach a single small document to one chat session without indexing it. PDF (up to 4 pages), DOCX and TXT (up to 4,000 characters) are supported. The extracted text is stored in Redis under the session ID for 2 hours and added to the prompt.

---

## API

All endpoints except `/login`, `/register` and `/sts-token` need a JWT bearer token (or cookie) from `/login`. Interactive docs are at `http://localhost:8000/docs`.

| Method | Path | Purpose |
|---|---|---|
| POST | `/register` | Create a user |
| POST | `/login` | Log in and get a JWT (valid for 2 days) |
| POST | `/sts-token` | Get a ByteDance (Volcengine) speech STS token for voice input |
| POST | `/create_session` | Create a chat session ID |
| POST | `/chat_on_docs?session_id=…` | Ask a question, streamed as SSE. Body: `{"message": "..."}` |
| POST | `/upload_files` | Upload files into the knowledge base |
| POST | `/quick_parse?session_id=…` | Attach one small document to a session |
| GET | `/get_parsed_content` | Read a session's quick-parse content |
| GET | `/get_files` | List knowledge-base files |
| DELETE | `/delete_file/{file_name}` | Delete a knowledge-base file |
| GET | `/get_sessions` | List chat sessions |
| GET | `/get_messages` | Get the messages of a session |
| GET | `/sessions/{session_id}/documents` | List documents uploaded in a session |
| GET | `/sessions/{session_id}/documents/summary` | Summary of a session's documents |

---

## Project structure

```
.
├── backend/
│   ├── docker-compose.yml       # API + Elasticsearch + Postgres + Redis
│   ├── .env.example             # Copy to backend/.env
│   ├── init.sql                 # Postgres schema, run on first DB start
│   └── app/
│       ├── app_main.py          # FastAPI entrypoint
│       ├── start.sh             # Container entrypoint: waits for DB, runs Alembic
│       ├── Dockerfile
│       ├── requirements.txt
│       ├── alembic/             # DB migrations
│       ├── router/              # chat_rt, user_rt, history_rt
│       ├── service/
│       │   ├── auth.py, quick_parse_service.py, ...
│       │   └── core/
│       │       ├── file_parse.py    # parse -> embed -> insert into ES
│       │       ├── retrieval.py     # hybrid search + rerank
│       │       ├── chat.py          # prompt, streaming answer, history
│       │       ├── deepdoc/         # document parsers + OCR/layout models
│       │       └── rag/             # chunking, tokenizer, search, ES connector
│       ├── models/, schemas/, database/, utils/
│       └── test_simple_questions.py # manual check for follow-up question generation
└── frontend/                    # React 18 + Vite + Ant Design
    └── src/
        ├── pages/               # login, index, chat, repository (knowledge base)
        ├── api/                 # axios client for the backend
        └── components/          # markdown renderer, message sender, voice recorder
```

---

## Quick start

### Prerequisites

- Docker and Docker Compose, with at least 4 GB of free memory (Elasticsearch alone takes about 1 GB)
- Node.js 18+ and npm for the frontend
- A DashScope API key (Alibaba Cloud Model Studio)
- An `nltk_data` folder on your machine (for example, from `python -m nltk.downloader -d ~/nltk_data punkt wordnet`)

### 1. Configure the backend

```bash
git clone https://github.com/ruijiayan7/Fundamental-Equity-Research-RAG.git
cd Fundamental-Equity-Research-RAG/backend
cp .env.example .env
```

Edit `backend/.env` and set at least:

```dotenv
DASHSCOPE_API_KEY=your_api_key_here
DASHSCOPE_BASE_URL="https://dashscope.aliyuncs.com/compatible-mode/v1"
ELASTIC_PASSWORD=infini_rag_flow   # must stay this value, see Known issues
MEM_LIMIT=8073741824               # memory limit for the ES container, in bytes
TIMEZONE='Asia/Shanghai'
JWT_SECRET_KEY=change-me           # optional, falls back to a default
```

`DATABASE_URL`, `ES_HOST` and `REDIS_*` in `.env` are only used when you run the API outside Docker. Inside Docker, `docker-compose.yml` sets them to the container hostnames.

Then edit the NLTK volume in `backend/docker-compose.yml` so it points at your own folder:

```yaml
    volumes:
      - ./app:/app/app
      - /path/to/your/nltk_data:/usr/share/nltk_data
```

### 2. Start the backend

```bash
# from backend/
docker compose up -d --build
docker compose ps
docker compose logs -f swxy_api
```

This starts four containers: `swxy_api` (FastAPI on port 8000), `gsk-es-01` (Elasticsearch), `gsk_pg` (Postgres, schema from `init.sql`) and `gsk_redis` (Redis). The first build and the first PDF upload are slow because of image and model downloads.

Check that it is up at http://localhost:8000/docs.

### 3. Start the frontend

Create `frontend/.env.local`:

```dotenv
VITE_API_BASE=http://localhost:8000
VITE_TITLE=Equity Research RAG
# Optional, only for voice input:
VITE_VOLC_APPID=
VITE_VOLC_ACCESS_KEY=
```

Then:

```bash
cd ../frontend
npm install
npm run dev
```

Open http://localhost:5181, register an account on the login page, upload documents on the knowledge base page, and start a chat.

### Stopping

```bash
# from backend/
docker compose down        # stop
docker compose down -v     # stop and delete all ES, Postgres and Redis data
```

---

## Known issues

- **Elasticsearch password is hardcoded.** `rag/utils/es_conn.py` always connects as `elastic` / `infini_rag_flow`, so `ELASTIC_PASSWORD` in `.env` has to be that value.
- **NLTK path is machine-specific.** The compose file mounts a path from one developer's machine. Change it before starting (step 1).
- **Elasticsearch has no host port.** The ES port is not published in `docker-compose.yml`, so running the API outside Docker against the containerized ES needs a `ports:` entry (for example `1200:9200`, matching `ES_HOST` in `.env.example`).
- **Upload index vs. search index.** `/upload_files` writes to an index named after `session_id` when one is passed, while `/chat_on_docs` searches the index named after the user ID. Documents uploaded with a session ID are not found by chat.
- **No automated tests.** `test_simple_questions.py` is a manual script that calls the live LLM.
- **No license file.** The repository has no LICENSE yet. Code adapted from RAGFlow remains under Apache 2.0.

---

## Roadmap ideas

These are not implemented yet:

- An evaluation set and harness for retrieval quality (MRR, Recall@K)
- Larger, structure-aware chunks with section and page metadata for citations
- Multi-turn query rewriting using chat history
- A configurable model choice instead of hardcoded model names
