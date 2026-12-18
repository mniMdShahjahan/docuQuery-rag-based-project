<h1 align="center">DocuQuery</h1>

<p align="center">
  <strong>Intelligent Document Question Answering Using Retrieval-Augmented Generation (RAG)</strong>
</p>

<p align="center">
  A full-stack AI-powered document assistant that lets users upload documents and chat with their content using natural language, with grounded answers, source citations and page numbers.
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Java-21-orange?logo=openjdk" alt="Java 21" />
  <img src="https://img.shields.io/badge/Spring%20Boot-4.1.0-brightgreen?logo=springboot" alt="Spring Boot" />
  <img src="https://img.shields.io/badge/Spring%20AI-2.0.0-blue" alt="Spring AI" />
  <img src="https://img.shields.io/badge/React.js-Frontend-61DAFB?logo=react" alt="React" />
  <img src="https://img.shields.io/badge/PostgreSQL-Database-4169E1?logo=postgresql" alt="PostgreSQL" />
  <img src="https://img.shields.io/badge/PGVector-Vector%20Search-336791" alt="PGVector" />
  <img src="https://img.shields.io/badge/Redis-Caching-DC382D?logo=redis&logoColor=white" alt="Redis" />
  <img src="https://img.shields.io/badge/Docker-Compose-2496ED?logo=docker&logoColor=white" alt="Docker" />
  <img src="https://img.shields.io/badge/License-MIT-yellow.svg" alt="MIT License" />
</p>

---

## Table of Contents

- [Overview](#overview)
- [Screenshots](#screenshots)
- [Key Features](#key-features)
- [Architecture](#architecture)
- [How RAG Works](#how-rag-works)
- [Technology Stack](#technology-stack)
- [Project Structure](#project-structure)
- [Getting Started](#getting-started)
- [Configuration Reference](#configuration-reference)
- [Run Everything with Docker Compose](#run-everything-with-docker-compose)
- [Application Workflow](#application-workflow)
- [Supported Document Formats](#supported-document-formats)
- [Authentication and Security](#authentication-and-security)
- [Performance Optimization](#performance-optimization)
- [API Documentation](#api-documentation)
- [Database and Vector Storage](#database-and-vector-storage)
- [Testing](#testing)
- [Troubleshooting](#troubleshooting)
- [FAQ](#faq)
- [Roadmap](#roadmap)
- [Contributing](#contributing)
- [License](#license)
- [Author](#author)

---

## Overview

**DocuQuery** is a full-stack AI-powered document assistant designed to make information retrieval from documents faster, smarter, and more intuitive.

Traditional document management systems force users to search manually through large files. DocuQuery solves this with **Retrieval-Augmented Generation (RAG)**: you ask a question in natural language and receive a context-aware answer based only on your uploaded documents.

The application combines **Spring Boot**, **Spring AI**, **OpenAI embeddings**, **PostgreSQL with PGVector**, **Redis** and a **React.js** frontend.

The pipeline in one paragraph: uploaded documents are parsed, split into chunks, converted into vector embeddings and stored in PostgreSQL. When a user asks a question, the most relevant chunks are retrieved by similarity search and passed to the language model, which writes a grounded answer.

## Screenshots

Save your UI screenshot to `docs/screenshots/dashboard.png` and it will appear here.

![DocuQuery dashboard](docs/screenshots/dashboard.png)

The interface includes:

- A **Knowledge Base** sidebar with drag-and-drop upload, file filter, chunk counts and indexing status.
- A **Scope** selector to query all documents or a single document.
- **Search Chunks** (`Cmd/Ctrl + K`) for direct semantic search over indexed chunks.
- A **Stream Tokens** toggle for live, token-by-token answers.
- Quick-start prompt cards: Summarize Key Points, Interview / Q&A Insights, Action Items & Deadlines, Technical Concepts.
- Light and dark themes and a direct link to the **Swagger API** docs.

## Key Features

### Document Intelligence

- **Document Upload:** Drag-and-drop or browse to upload files (up to 25 MB each).
- **Multi-Format Support:** PDF, Word, Markdown, TXT and CSV.
- **Intelligent Text Chunking:** Splits content into manageable chunks for better retrieval relevance.
- **Indexing Status:** Each file shows its size, page count, chunk count and an `Indexed` status.

### AI and Retrieval

- **RAG-Based Question Answering:** Ask natural language questions about your documents.
- **AI-Powered Embeddings:** OpenAI embeddings turn chunks into vectors.
- **Semantic Search:** PGVector similarity search finds content by meaning, not just keywords.
- **Grounded Answers with Citations:** Responses include source references and page numbers.
- **Scoped Querying:** Search across the complete corpus or restrict to one document.
- **Streaming Responses:** Optional token streaming for faster perceived response time.
- **Chunk Search:** Inspect the raw retrieved chunks directly.

### Platform

- **Redis Caching:** Caches embeddings and repeated queries to cut redundant API calls.
- **JWT Authentication:** Secure access with JSON Web Tokens.
- **User Data Isolation:** Each user can only access their own documents.
- **RESTful Backend:** Clean Spring Boot REST APIs with Swagger/OpenAPI docs.
- **Responsive React UI:** Modern interface with dark and light modes.
- **Docker Support:** One-command database and cache setup.

## Architecture

```mermaid
flowchart TB
    U[User]
    FE[React.js Frontend]
    API[Spring Boot REST APIs]
    SEC[Spring Security and JWT]
    DOC[Document Processing]
    CH[Text Chunking]
    EMB[OpenAI Embeddings]
    VS[(PostgreSQL + PGVector)]
    CACHE[(Redis Cache)]
    RET[Semantic Retrieval]
    LLM[OpenAI LLM]
    RESP[Context-Aware Response]

    U --> FE
    FE --> API
    API --> SEC
    SEC --> DOC
    DOC --> CH
    CH --> EMB
    EMB --> VS
    API --> CACHE
    API --> RET
    VS --> RET
    RET --> LLM
    LLM --> RESP
    RESP --> FE
    FE --> U
```

### Question Answering Sequence

```mermaid
sequenceDiagram
    actor User
    participant UI as React Frontend
    participant API as Spring Boot API
    participant Cache as Redis
    participant DB as PostgreSQL + PGVector
    participant AI as OpenAI

    User->>UI: Ask a question
    UI->>API: POST question (JWT)
    API->>Cache: Check cached answer or embedding
    alt Cache hit
        Cache-->>API: Cached result
    else Cache miss
        API->>AI: Create question embedding
        AI-->>API: Vector
        API->>DB: Similarity search (user scoped)
        DB-->>API: Top-K relevant chunks
        API->>AI: Prompt with question and context
        AI-->>API: Generated answer (streamed)
        API->>Cache: Store result
    end
    API-->>UI: Answer with sources and page numbers
    UI-->>User: Render response
```

## How RAG Works

### 1. Document Upload
Users upload documents through the React frontend. The backend receives and validates the files.

### 2. Text Extraction
Text is extracted from supported formats using document-reading components.

### 3. Text Chunking
Extracted content is divided into smaller chunks to improve retrieval relevance and fit within the model's context window.

### 4. Embedding Generation
Each chunk is converted into a numerical vector using an OpenAI embedding model.

### 5. Vector Storage
Embeddings and their content and metadata (document, page) are stored in PostgreSQL using PGVector.

### 6. Semantic Retrieval
When a user submits a question:

- The question is converted into an embedding.
- The vector store finds semantically similar chunks.
- The most relevant context is selected, filtered by user and scope.

### 7. Response Generation
The retrieved context and the original question are passed to the language model through Spring AI. The model produces an answer grounded in the retrieved content, with source citations.

## Technology Stack

| Category             | Technologies                         |
| -------------------- | ------------------------------------ |
| Programming Language | Java 21                              |
| Backend Framework    | Spring Boot                          |
| AI Integration       | Spring AI, OpenAI API                |
| AI Technique         | Retrieval-Augmented Generation (RAG) |
| Embeddings           | OpenAI Embeddings                    |
| Frontend             | React.js                             |
| Database             | PostgreSQL                           |
| Vector Database      | PGVector                             |
| Caching              | Redis                                |
| Authentication       | Spring Security, JWT                 |
| ORM                  | Spring Data JPA                      |
| API Architecture     | REST APIs                            |
| API Documentation    | Springdoc OpenAPI (Swagger UI)       |
| Build Tool           | Maven                                |
| Containerization     | Docker, Docker Compose               |
| Version Control      | Git, GitHub                          |

## Project Structure

```text
docuQuery-rag-based-project/
│
├── .mvn/
│   └── wrapper/
│
├── docs/
│   └── screenshots/
│       └── dashboard.png
│
├── frontend/
│   ├── public/
│   ├── src/
│   └── package.json
│
├── src/
│   ├── main/
│   │   ├── java/
│   │   │   └── com/substring/docuquery/
│   │   │       ├── Application entry point
│   │   │       ├── Controllers
│   │   │       ├── Services
│   │   │       ├── Repositories
│   │   │       ├── Entities
│   │   │       ├── DTOs
│   │   │       ├── Security
│   │   │       └── Configuration
│   │   │
│   │   └── resources/
│   │       └── application.properties
│   │
│   └── test/
│
├── docker-compose.yml
├── init.sql
├── mvnw
├── mvnw.cmd
├── pom.xml
├── .gitignore
├── LICENSE
└── README.md
```

> Package and class names describe the logical architecture. Adjust them to match your actual source files.

## Getting Started

### Prerequisites

| Software       | Requirement                   |
| -------------- | ----------------------------- |
| Java JDK       | 21 or later                   |
| Node.js        | LTS version                   |
| npm            | Included with Node.js         |
| Docker Desktop | Required for PostgreSQL/Redis |
| Git            | Latest stable version         |
| OpenAI API Key | Required for AI functionality |

Verify your installations:

```bash
java -version
node -v
npm -v
docker --version
git --version
```

### 1. Clone the Repository

```bash
git clone https://github.com/mniMdShahjahan/docuQuery-rag-based-project.git
cd docuQuery-rag-based-project
```

### 2. Configure Environment Variables

Set your OpenAI API key.

**Windows (PowerShell):**

```powershell
$env:OPENAI_API_KEY="your_openai_api_key"
```

**macOS / Linux:**

```bash
export OPENAI_API_KEY="your_openai_api_key"
```

Then review `src/main/resources/application.properties`:

```properties
# Application
spring.application.name=docuquery

# Database
spring.datasource.url=jdbc:postgresql://localhost:5434/docuquery
spring.datasource.username=postgres
spring.datasource.password=${DB_PASSWORD}

# OpenAI
spring.ai.openai.api-key=${OPENAI_API_KEY}

# Redis
spring.data.redis.host=localhost
spring.data.redis.port=6379

# Uploads (matches the 25MB limit in the UI)
spring.servlet.multipart.max-file-size=25MB
spring.servlet.multipart.max-request-size=25MB
```

> Property names must match your project's existing configuration.

**Security:** Never commit API keys, database passwords, JWT secrets or private `.env` files to GitHub.

### 3. Start PostgreSQL with PGVector

```bash
docker compose up -d
docker ps
```

Connection details:

```text
Host:     localhost
Port:     5434
Database: docuquery
Username: postgres
```

The initialization script (`init.sql`) enables the required extensions:

```sql
CREATE EXTENSION IF NOT EXISTS vector;
CREATE EXTENSION IF NOT EXISTS "uuid-ossp";
```

### 4. Start Redis

If Redis is not already part of your Compose file:

```bash
docker run -d --name docuquery-redis -p 6379:6379 redis:7-alpine
docker exec docuquery-redis redis-cli ping
```

Expected output:

```text
PONG
```

### 5. Run the Spring Boot Backend

**Windows:**

```powershell
.\mvnw.cmd clean install
.\mvnw.cmd spring-boot:run
```

**Linux / macOS:**

```bash
./mvnw clean install
./mvnw spring-boot:run
```

The backend starts on port `8080` unless configured otherwise.

### 6. Run the React Frontend

```bash
cd frontend
npm install
npm run dev
```

Open the local URL printed in the terminal (for Vite this is usually `http://localhost:5173`). If your project uses a different script, check `package.json`.

## Configuration Reference

| Variable / Property              | Description                          | Example                                       |
| -------------------------------- | ------------------------------------ | --------------------------------------------- |
| `OPENAI_API_KEY`                 | OpenAI API key                       | `sk-...`                                      |
| `DB_PASSWORD`                    | PostgreSQL password                  | `change_me`                                   |
| `spring.datasource.url`          | JDBC URL                             | `jdbc:postgresql://localhost:5434/docuquery`  |
| `spring.data.redis.host`         | Redis host                           | `localhost`                                   |
| `spring.data.redis.port`         | Redis port                           | `6379`                                        |
| `spring.servlet.multipart.max-file-size` | Max upload size              | `25MB`                                        |
| JWT secret (your property name)  | Secret used to sign tokens           | Long random string, stored outside Git        |

Generate a strong JWT secret:

```bash
openssl rand -base64 64
```

## Run Everything with Docker Compose

Example `docker-compose.yml` for PostgreSQL with PGVector and Redis:

```yaml
services:
  postgres:
    image: pgvector/pgvector:pg16
    container_name: docuquery-postgres
    environment:
      POSTGRES_DB: docuquery
      POSTGRES_USER: postgres
      POSTGRES_PASSWORD: ${DB_PASSWORD}
    ports:
      - "5434:5432"
    volumes:
      - pgdata:/var/lib/postgresql/data
      - ./init.sql:/docker-entrypoint-initdb.d/init.sql
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U postgres -d docuquery"]
      interval: 10s
      timeout: 5s
      retries: 5

  redis:
    image: redis:7-alpine
    container_name: docuquery-redis
    ports:
      - "6379:6379"
    volumes:
      - redisdata:/data

volumes:
  pgdata:
  redisdata:
```

Start and stop:

```bash
docker compose up -d      # start
docker compose logs -f    # follow logs
docker compose down       # stop
docker compose down -v    # stop and delete data volumes
```

> If you rename the database from an older name, delete the old volume (`docker compose down -v`) so `init.sql` runs again.

## Application Workflow

1. Open the DocuQuery web application.
2. Register or log in.
3. Upload a supported document (drag and drop or browse).
4. Wait for the status to change to **Indexed**.
5. Choose a scope: **All Documents** or a single document.
6. Ask a question, or start from a quick-prompt card.
7. The app retrieves relevant chunks via semantic search.
8. The AI streams a grounded answer with citations and page numbers.
9. Use **Search Chunks** (`Cmd/Ctrl + K`) to inspect raw matches.

## Supported Document Formats

| Format   | Extension      | Notes                          |
| -------- | -------------- | ------------------------------ |
| PDF      | `.pdf`         | Page numbers preserved         |
| Word     | `.doc`, `.docx`| Text content extracted         |
| Markdown | `.md`          | Ideal for notes and docs       |
| Text     | `.txt`         | Plain text                     |
| CSV      | `.csv`         | Tabular data as text           |

Maximum file size: **25 MB**.

## Authentication and Security

DocuQuery uses Spring Security and JWT to protect application resources.

- Token-based authentication.
- Protected REST endpoints.
- User-specific document access and vector search filtering.
- JWT validation on every authenticated request.
- Secrets loaded from environment variables, not source code.

### Security Checklist

- [ ] Store `OPENAI_API_KEY`, DB password and JWT secret outside Git.
- [ ] Use a long, random JWT secret and a short token expiry.
- [ ] Restrict CORS to your frontend origin.
- [ ] Validate file type and size on the server, not only in the UI.
- [ ] Use HTTPS in production.
- [ ] Rotate API keys immediately if they were ever committed.

## Performance Optimization

### Redis Caching

Redis caches frequently accessed embeddings and repeated query results.

- Fewer redundant OpenAI API requests.
- Lower token consumption on cache hits.
- Faster responses for repeated queries.

### Vector Search with PGVector

PGVector performs similarity search over embeddings, retrieving content by meaning rather than exact keywords.

### Reported Performance Results

| Metric                                        | Reported Result         |
| --------------------------------------------- | ----------------------- |
| Document retrieval time                       | Under 100 ms            |
| Reduction in OpenAI API calls and token usage | 35%                     |
| Cached response time                          | Under 50 ms             |
| Previously observed response time             | Approximately 2 seconds |

> These are project-reported figures. Results vary with hardware, dataset size, model, cache hit rate and network conditions.

### Tuning Tips

- Adjust chunk size and overlap to balance precision and context.
- Tune the number of retrieved chunks (top-K) and similarity threshold.
- Add an HNSW or IVFFlat index on the embedding column for large corpora.
- Set a sensible cache TTL for answers.

## API Documentation

Springdoc OpenAPI is included. With the backend running:

```text
Swagger UI:     http://localhost:8080/swagger-ui/index.html
OpenAPI spec:   http://localhost:8080/v3/api-docs
```

### Example Endpoint Overview

The table below is illustrative. Check Swagger UI for your exact routes.

| Area           | Method | Example Path               | Purpose                       |
| -------------- | ------ | -------------------------- | ----------------------------- |
| Auth           | POST   | `/api/auth/register`       | Create an account             |
| Auth           | POST   | `/api/auth/login`          | Obtain a JWT                  |
| Documents      | POST   | `/api/documents/upload`    | Upload and index a document   |
| Documents      | GET    | `/api/documents`           | List user documents           |
| Documents      | DELETE | `/api/documents/{id}`      | Delete a document and chunks  |
| Chat           | POST   | `/api/chat`                | Ask a question                |
| Chat           | POST   | `/api/chat/stream`         | Stream an answer              |
| Search         | GET    | `/api/search?q=...`        | Semantic chunk search         |

Example request:

```bash
curl -X POST http://localhost:8080/api/chat \
  -H "Authorization: Bearer YOUR_JWT" \
  -H "Content-Type: application/json" \
  -d '{"question": "Summarize the key points of this document."}'
```

## Database and Vector Storage

PostgreSQL stores persistent application data, while PGVector stores and searches embeddings.

Enabled extensions:

- `vector`: vector operations and similarity search.
- `uuid-ossp`: UUID generation.

Example index for faster similarity search (adjust table and column names):

```sql
CREATE INDEX IF NOT EXISTS idx_vector_store_embedding
ON vector_store USING hnsw (embedding vector_cosine_ops);
```

## Testing

Run backend tests:

```bash
./mvnw test
```

Run frontend tests (if configured):

```bash
cd frontend
npm test
```

Suggested areas to cover:

- Chunking logic and metadata (page numbers).
- User isolation in vector search.
- JWT validation and protected routes.
- Cache hit and miss behavior.

## Troubleshooting

### PostgreSQL Connection Error

```bash
docker ps
```

Verify the container is running and that the port (`5434`), database (`docuquery`) and credentials match your configuration.

### OpenAI API Authentication Error

```bash
# macOS / Linux
echo $OPENAI_API_KEY
```

```powershell
# Windows
echo $env:OPENAI_API_KEY
```

Ensure the key is valid and has API access and available quota.

### Maven Build Failure

```bash
java -version
./mvnw clean install -U
```

The project requires Java 21.

### Redis Connection Error

```bash
docker ps
docker exec docuquery-redis redis-cli ping
```

### Frontend Dependency Error

```bash
cd frontend
rm -rf node_modules package-lock.json
npm install
```

### Documents Stuck Before "Indexed"

- Check backend logs for embedding or parsing errors.
- Confirm the OpenAI key and network access.
- Confirm the `vector` extension exists in the database.

### README Shows Raw HTML

- Do not put backslashes before `<` tags.
- Do not wrap the whole file in triple backticks.
- Keep the file named `README.md` in the repository root.

## FAQ

**Does DocuQuery answer from outside my documents?**
It is designed to ground answers in retrieved document content and to cite sources.

**Can other users see my documents?**
No. Retrieval is scoped to the authenticated user.

**Why are some answers instant?**
Repeated queries can be served from the Redis cache.

**Can I use a different LLM?**
Spring AI supports multiple providers, so switching is possible with configuration and dependency changes.

## Roadmap

- [x] Document upload and indexing
- [x] RAG question answering with citations
- [x] Streaming responses
- [x] Redis caching
- [x] JWT authentication and user isolation
- [ ] Persistent conversation history
- [ ] Per-document and metadata filters
- [ ] OCR for scanned PDFs
- [ ] Hybrid search (keyword plus vector) and re-ranking
- [ ] Document sharing and role-based access
- [ ] Support for PPTX, HTML and image files
- [ ] Alternative model providers (Anthropic, Ollama, Azure OpenAI)
- [ ] Retrieval quality evaluation dashboard
- [ ] CI/CD with GitHub Actions
- [ ] Cloud deployment and monitoring

## Contributing

Contributions are welcome.

1. Fork the repository.
2. Create a branch: `git checkout -b feature/your-feature`
3. Commit your changes: `git commit -m "Add your feature"`
4. Push the branch: `git push origin feature/your-feature`
5. Open a Pull Request.

Please keep changes focused, add tests where possible and never commit secrets.

## License

This project is licensed under the MIT License. See the [LICENSE](LICENSE) file for details.

## Author

**Md Shahjahan**

- GitHub: [@mniMdShahjahan](https://github.com/mniMdShahjahan)
- LinkedIn: [Md Shahjahan](https://www.linkedin.com/in/md-shahjahan-a1a0481b9/)

---

<p align="center">
  If you find this project useful, consider giving it a ⭐ on GitHub!
</p>

<p align="center">
  Built with Java, Spring Boot, Spring AI, React.js and PostgreSQL.
</p>
