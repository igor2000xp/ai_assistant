# AI Support Assistant

A FastAPI-based AI support assistant for a SaaS service, built with LangChain, LangGraph, Google Gemini, and PostgreSQL (`pgvector`). It provides retrieval-augmented generation (RAG) over Markdown documentation, streaming responses, a tool-calling support agent with ticket creation, and a LangGraph routing workflow.

It is a compact Python RAG service for learning and demo purposes. 

**Purpose:** A Python AI support assistant for a demo SaaS service, using Gemini models and a PostgreSQL vector knowledge base.

**Architecture**
- **FastAPI app:** Exposes normal, streaming, agent, and LangGraph workflow endpoints.
- **RAG flow:** Markdown documents are split and embedded, stored as 768-dimensional vectors in pgvector, then retrieved using cosine distance.
- **Agent tools:** Knowledge search, subscription lookup, payment history, and support-ticket creation.
- **Workflow:** Classifies queries as `knowledge` or `billing` before routing to the appropriate context and answer generator.
- **Observability:** Langfuse integration for agent callbacks.
- **Database:** SQLAlchemy + Alembic; includes chunk and support-ticket tables plus an HNSW cosine index.

The root `main.py` provides an additional interactive CLI for indexing, search, direct answers, and agent mode. Docker Compose starts PostgreSQL/pgvector on port `55432`.

The repository is primarily a small course/demo project.

## Tech Stack

- **API:** FastAPI, Uvicorn, Pydantic Settings
- **AI / Orchestration:** LangChain, LangGraph, Google Gemini (`gemini-3.6-flash` chat, `gemini-embedding-001` embeddings)
- **Database:** PostgreSQL 17 with `pgvector` (HNSW cosine similarity index), SQLAlchemy 2.0, Alembic
- **Observability:** Langfuse

## Project Structure

```text
├── alembic/                  # Database migrations
├── app/
│   ├── ai/
│   │   ├── agent.py          # Tool-calling agent with InMemorySaver checkpointer
│   │   ├── embeddings.py     # Embedding client & Langfuse @observe wrapper
│   │   ├── llm.py            # Chat model initialization
│   │   ├── prompts.py        # System prompts
│   │   └── workflow.py       # LangGraph StateGraph (classifier -> knowledge/billing -> answer)
│   ├── api/
│   │   └── ask.py            # FastAPI routes (/ask, /ask/stream, /agent, /workflow)
│   ├── db/
│   │   ├── models.py         # SQLAlchemy models (Chunk, SupportTicket)
│   │   └── session.py        # Database engine & session factory
│   ├── repositories/         # DB queries for chunks and support tickets
│   ├── schemas/              # Pydantic request/response schemas
│   ├── services/             # Business logic (chat, knowledge, demo billing)
│   ├── config.py             # Application settings loaded from .env
│   └── main.py               # FastAPI application entrypoint
├── data/docs/                # Markdown knowledge base documents
├── scripts/
│   └── index_documents.py    # Splits and indexes data/docs/*.md into pgvector
├── docker-compose.yml        # PostgreSQL 17 + pgvector container
├── main.py                   # Standalone CLI prototype
└── requirements.txt
```

## Prerequisites

- Python 3.11+
- Docker & Docker Compose
- Google Gemini API key

## Setup

1. **Start the database:**

   ```bash
   docker compose up -d
   ```

   This starts `pgvector/pgvector:pg17` on `127.0.0.1:55432` with database `ai_course` and credentials `course` / `course`.

2. **Install dependencies:**

   ```bash
   python -m venv .venv
   source .venv/bin/activate
   pip install -r requirements.txt
   ```

3. **Configure environment variables:**

   Create a `.env` file in the project root:

   ```env
   CHAT_MODEL_API_KEY=your_gemini_api_key
   DATABASE_URL=postgresql+psycopg://course:course@127.0.0.1:55432/ai_course

   # Optional overrides (defaults shown)
   CHAT_MODEL=gemini-3.6-flash
   CHAT_MODEL_PROVIDER=google_genai
   EMBEDDING_MODEL=gemini-embedding-001
   EMBEDDING_DIMENSIONS=768
   MAX_DISTANCE=0.25

   # Optional Langfuse tracing
   # LANGFUSE_PUBLIC_KEY=...
   # LANGFUSE_SECRET_KEY=...
   # LANGFUSE_HOST=...
   ```

4. **Run database migrations:**

   ```bash
   alembic upgrade head
   ```

5. **Index the knowledge base:**

   ```bash
   python -m scripts.index_documents
   ```

   This reads `data/docs/*.md`, splits documents into chunks (`chunk_size=1000`, `chunk_overlap=100`), generates embeddings, and stores them in the `chunks` table.

6. **Start the API server:**

   ```bash
   uvicorn app.main:app --reload
   ```

   Interactive API docs will be available at `http://127.0.0.1:8000/docs`.

## API Endpoints

- **`POST /ask`** — RAG Q&A over indexed docs.
  - Request: `{"question": "..."}`
  - Response: `{"answer": "...", "source_ids": [1, 2], "needs_human_support": false}`
- **`POST /ask/stream`** — Streaming RAG Q&A via Server-Sent Events (`EventSourceResponse`).
  - Request: `{"question": "..."}`
- **`POST /agent`** — Stateful tool-calling agent (`thread_id` for conversation memory). Can search the knowledge base, inspect demo subscription/payment history, and create rows in `support_tickets`.
  - Request: `{"question": "...", "thread_id": "user-1"}`
  - Response: `{"answer": "...", "ticket_id": null}`
- **`POST /workflow`** — LangGraph workflow that classifies the query as `knowledge` or `billing`, fetches relevant context, and returns an answer.
  - Request: `{"question": "..."}`
  - Response: `{"category": "knowledge", "answer": "..."}`

## Standalone CLI (`main.py`)

The root `main.py` provides a standalone CLI prototype (uses `GEMINI_API_KEY` and `DATABASE_URL`):

```bash
python main.py index   # Index data/docs/* directly
python main.py         # Interactive Q&A loop
python main.py search  # Print vector search results with distances
python main.py agent   # Interactive agent mode
```
