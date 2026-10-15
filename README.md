# Angular + Spring Boot RAG Demo

Local Docker Compose starter for the architecture in the supplied diagram.

## Stack

- Angular 19 frontend, served by Nginx
- Spring Boot 4.1.1 backend on Java 21
- PostgreSQL 16 with pgvector
- Ollama for local chat and embedding models

The current vertical slice supports PDF, TXT, and Markdown uploads, chunks extracted text, embeds chunks with local Ollama models, stores vectors in PostgreSQL, retrieves the nearest chunks, and asks a local Ollama chat model to answer with source labels.

## Start the containers

From this directory, start Ollama and PostgreSQL:

```powershell
docker compose up -d ollama postgres
docker compose exec ollama ollama pull qwen3:1.7b
docker compose exec ollama ollama pull qwen3-embedding:0.6b
docker compose up -d --build backend frontend
docker compose ps
```
## To check the installed Ollama chat model:

```powershell
docker compose exec ollama ollama list
```
## To check the database data and vector index:

```powershellpowershell
docker compose exec postgres psql -U postgres -d ragdb -c "SELECT * FROM pgvector_extensions;"
```

Open `http://localhost:4200` for Angular and `http://localhost:8080/api/health` for the backend health endpoint. The backend connects to PostgreSQL at `postgres:5432` over the Compose network. From the host, PostgreSQL is at `localhost:5432`.

PostgreSQL runs `database/init.sql` when it creates a new data volume. Ollama model files persist in the `ollama_data` volume. The backend reaches Ollama through the Compose service name `ollama` and does not need an OpenAI API key. If the database volume already existed, apply the current schema and vector index to that database with:

```powershell
Get-Content .\database\init.sql | docker compose exec -T postgres psql -U postgres -d ragdb
```

The current configuration requests 1536-dimensional embeddings from `qwen3-embedding:0.6b`, matching the `vector(1536)` database column. Keep those dimensions aligned. Chat and embedding models are configurable with `OLLAMA_CHAT_MODEL` and `OLLAMA_EMBEDDING_MODEL`.

When switching from a different embedding model, re-embed all existing documents before querying them. Vectors from different embedding models are not interchangeable, even when they have the same number of dimensions. Keep copies of the original documents so they can be uploaded again.

## Development sequence

1. Extend ingestion to Word and HTML, add page-level source locations, and make re-indexing idempotent.
2. Add JWT authentication and document-level access control before making the service available to other users.
3. Add conversation history, streaming responses, and operational monitoring.

## Notes

- Local inference uses your computer's CPU/GPU and memory. The first model pulls download several gigabytes.
- Angular 19 is no longer in Angular's supported release lines. It is kept here because it was specifically requested.
- Spring Boot 4 uses `spring-boot-starter-webmvc` for Spring MVC.
- Ollama's local `/api/chat` endpoint generates answers; `/api/embed` creates vectors for document chunks and questions.
