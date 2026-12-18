# DocuMind AI – AI-Powered Document Assistant

\<p align="center">
&#x20; \<strong>Intelligent Document Question Answering Using Retrieval-Augmented Generation (RAG)\</strong>
\</p>

\<p align="center">
&#x20; A full-stack AI-powered document assistant that allows users to upload documents and interact with their content through natural language questions.
\</p>

\<p align="center">
&#x20; \<img src="[https://img.shields.io/badge/Java-21-orange?logo=openjdk](https://img.shields.io/badge/Java-21-orange?logo=openjdk)" alt="Java 21" />
&#x20; \<img src="[https://img.shields.io/badge/Spring%20Boot-4.1.0-brightgreen?logo=springboot](https://img.shields.io/badge/Spring%20Boot-4.1.0-brightgreen?logo=springboot)" alt="Spring Boot" />
&#x20; \<img src="[https://img.shields.io/badge/Spring%20AI-2.0.0-blue](https://img.shields.io/badge/Spring%20AI-2.0.0-blue)" alt="Spring AI" />
&#x20; \<img src="[https://img.shields.io/badge/React.js-Frontend-61DAFB?logo=react](https://img.shields.io/badge/React.js-Frontend-61DAFB?logo=react)" alt="React" />
&#x20; \<img src="[https://img.shields.io/badge/PostgreSQL-Database-4169E1?logo=postgresql](https://img.shields.io/badge/PostgreSQL-Database-4169E1?logo=postgresql)" alt="PostgreSQL" />
&#x20; \<img src="[https://img.shields.io/badge/PGVector-Vector%20Search-336791](https://img.shields.io/badge/PGVector-Vector%20Search-336791)" alt="PGVector" />
&#x20; \<img src="[https://img.shields.io/badge/License-MIT-yellow.svg](https://img.shields.io/badge/License-MIT-yellow.svg)" alt="MIT License" />
\</p>

---

## Overview

**DocuMind AI** is a full-stack AI-powered document assistant designed to make information retrieval from documents faster, smarter, and more intuitive.

Traditional document management systems require users to manually search through large documents to find relevant information. DocuMind AI addresses this problem using **Retrieval-Augmented Generation (RAG)**, enabling users to ask questions in natural language and receive context-aware responses based on their uploaded documents.

The application combines Spring Boot, Spring AI, OpenAI embeddings, PostgreSQL with PGVector, and a React.js frontend to deliver an intelligent document interaction experience.

The system processes uploaded documents, extracts their content, divides the text into smaller chunks, generates vector embeddings, and stores them for semantic retrieval.

When a user asks a question, the system retrieves relevant document context and uses an AI model to generate a meaningful response.

## Key Features

- **Document Upload:** Upload documents and make their content searchable.
- **RAG-Based Question Answering:** Ask natural language questions about uploaded documents.
- **Intelligent Text Chunking:** Split document content into smaller, manageable chunks for retrieval.
- **AI-Powered Embeddings:** Generate vector representations of document content using OpenAI embeddings.
- **Semantic Search:** Retrieve relevant document information using PGVector similarity search.
- **AI-Generated Responses:** Generate context-aware answers using Spring AI and OpenAI.
- **Redis Caching:** Cache frequently accessed embeddings and repeated queries to reduce redundant API calls.
- **JWT Authentication:** Secure application access using JSON Web Tokens.
- **User Data Isolation:** Maintain user-specific document access and prevent cross-user data exposure.
- **RESTful Backend:** Expose backend functionality through Spring Boot REST APIs.
- **React Interface:** Provide an interactive frontend for document management and AI-powered conversations.

## Architecture

The application follows a full-stack architecture with a React frontend, Spring Boot backend, relational database, vector storage, and AI services.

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

## How RAG Works

DocuMind AI uses Retrieval-Augmented Generation to provide answers grounded in uploaded document content.

### 1. Document Upload

Users upload documents through the React frontend. The backend receives and processes the uploaded files.

### 2. Text Extraction

The application extracts textual content from supported documents using document-reading components.

### 3. Text Chunking

Extracted content is divided into smaller text chunks to improve retrieval relevance and provide manageable context to the language model.

### 4. Embedding Generation

Each text chunk is converted into a numerical vector representation using an OpenAI embedding model.

### 5. Vector Storage

Generated embeddings and their associated document content are stored in PostgreSQL using the PGVector extension.

### 6. Semantic Retrieval

When a user submits a question:

- The question is converted into an embedding.
- The vector store searches for semantically similar document chunks.
- Relevant context is retrieved for the user's question.

### 7. Response Generation

The retrieved context and original question are passed to the language model through Spring AI.

The AI model generates a context-aware response based on the retrieved document information.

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
| API Documentation    | Springdoc OpenAPI                    |
| Build Tool           | Maven                                |
| Database Setup       | Docker, Docker Compose               |
| Version Control      | Git, GitHub                          |

## Project Structure

```text
docuQuery-rag-based-project/
│
├── .mvn/
│   └── wrapper/
│
├── docs/
│   └── Project documentation
│
├── frontend/
│   └── React application
│
├── src/
│   ├── main/
│   │   ├── java/
│   │   │   └── com/substring/docmind/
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
├── target/
│
├── docker-compose.yml
├── init.sql
├── mvnw
├── mvnw.cmd
├── pom.xml
├── .gitignore
└── README.md
```

*The package names and individual Java class names above describe the logical architecture; adjust them to match the actual source files.*

## Getting Started

Follow these instructions to run the project locally.

### Prerequisites

Install the following tools before running the application.

| Software       | Requirement                   |
| -------------- | ----------------------------- |
| Java JDK       | 21 or later                   |
| Node.js        | LTS version                   |
| npm            | Included with Node.js         |
| Docker Desktop | Required for PostgreSQL setup |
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
```

Navigate to the project directory:

```bash
cd docuQuery-rag-based-project
```

### 2. Configure Environment Variables

Configure the database credentials and OpenAI API key in the backend application configuration.

Create or update your local environment configuration.

Example configuration values:

```properties
# Database Configuration
spring.datasource.url=jdbc:postgresql://localhost:5434/docmind
spring.datasource.username=postgres
spring.datasource.password=YOUR_DB_PASSWORD

# OpenAI API Configuration
spring.ai.openai.api-key=${OPENAI_API_KEY}

# Redis Configuration
spring.data.redis.host=localhost
spring.data.redis.port=6379
```

The exact property names must match your application's existing configuration.

Set your OpenAI API key in PowerShell:

```powershell
$env:OPENAI_API_KEY="your_openai_api_key"
```

**Security:** Never commit API keys, database passwords, JWT secrets, or private environment files to GitHub.

### 3. Start PostgreSQL with PGVector

The project includes Docker Compose configuration for PostgreSQL with the PGVector extension.

Start the database:

```bash
docker compose up -d
```

Check the running container:

```bash
docker ps
```

The configured database connection is:

```text
Host: localhost
Port: 5434
Database: docmind
Username: postgres
```

The initialization script enables the required PostgreSQL extensions:

```sql
CREATE EXTENSION IF NOT EXISTS vector;
CREATE EXTENSION IF NOT EXISTS "uuid-ossp";
```

### 4. Start Redis

If Redis caching is enabled in the application, start a local Redis instance:

```bash
docker run -d --name docmind-redis -p 6379:6379 redis:7-alpine
```

Verify Redis:

```bash
docker exec docmind-redis redis-cli ping
```

Expected output:

```text
PONG
```

### 5. Run the Spring Boot Backend

Open a terminal in the project root directory.

On Windows:

```powershell
.\mvnw.cmd clean install
```

Start the backend:

```powershell
.\mvnw.cmd spring-boot:run
```

On Linux or macOS:

```bash
./mvnw clean install
./mvnw spring-boot:run
```

The backend will start on the configured Spring Boot server port (commonly 8080).

### 6. Run the React Frontend

Open another terminal:

```bash
cd frontend
```

Install frontend dependencies:

```bash
npm install
```

Start the frontend using the development script defined in `package.json`:

```bash
npm run dev
```

If your project uses a different start script, use the script specified in its `package.json`.

Open the local frontend URL printed in your terminal.

## Application Workflow

1. Open the DocuMind AI web application.
2. Register or log in using your credentials.
3. Upload a supported document.
4. Allow the backend to process the document and generate embeddings.
5. Open the document assistant interface.
6. Ask questions related to the uploaded content.
7. The application retrieves relevant document chunks using semantic search.
8. The AI model generates a context-aware response.

## Authentication and Security

DocuMind AI uses Spring Security and JWT-based authentication to protect application resources.

Security features include:

- Token-based authentication.
- Protected REST API endpoints.
- User-specific document access.
- Authentication and authorization through Spring Security.
- JWT validation for authenticated requests.

The application is designed to ensure that users can access only their authorized document data.

## Performance Optimization

The application incorporates caching and vector retrieval to improve response efficiency.

### Redis Caching

Redis is used for caching frequently accessed embeddings and repeated query results.

Benefits include:

- Reduced redundant OpenAI API requests.
- Lower token consumption for cache hits.
- Faster responses for repeated queries.
- Reduced unnecessary processing.

### Vector Search with PGVector

PGVector enables semantic similarity search over document embeddings, helping retrieve relevant information based on meaning rather than only exact keyword matches.

### Reported Performance Results

| Metric                                        | Reported Result         |
| --------------------------------------------- | ----------------------- |
| Document retrieval time                       | Under 100 ms            |
| Reduction in OpenAI API calls and token usage | 35%                     |
| Cached response time                          | Under 50 ms             |
| Previously observed response time             | Approximately 2 seconds |

*These are project-reported performance figures. Results can vary depending on hardware, dataset size, model configuration, cache hit rate, and network conditions.*

## API Documentation

The backend exposes REST APIs for document processing, authentication, and AI-powered question answering.

Springdoc OpenAPI is included in the backend dependencies.

When the backend is running, check the Swagger UI at:

```text
http://localhost:8080/swagger-ui/index.html
```

OpenAPI specification:

```text
http://localhost:8080/v3/api-docs
```

The actual available endpoints depend on the implemented controllers and application configuration.

## Database and Vector Storage

PostgreSQL is used for persistent application data, while PGVector provides vector storage and similarity-search capabilities.

The database initialization script enables:

- `vector` – PostgreSQL vector operations.
- `uuid-ossp` – UUID generation support.

This enables document-related data and vector embeddings to be managed within PostgreSQL.

## Troubleshooting

### PostgreSQL Connection Error

Check whether the Docker container is running:

```bash
docker ps
```

Verify the database port and credentials.

### OpenAI API Authentication Error

Verify that the API key is configured correctly:

```powershell
echo $env:OPENAI_API_KEY
```

Ensure the API key is valid and has the necessary API access.

### Maven Build Failure

Check your Java version:

```bash
java -version
```

The project requires Java 21.

Try:

```bash
.\mvnw.cmd clean install -U
```

### Redis Connection Error

Check whether Redis is running:

```bash
docker ps
```

Verify the configured Redis host and port.

### Frontend Dependency Error

Navigate to the frontend directory:

```bash
cd frontend
npm install
```

Check the Node.js and npm versions if installation fails.

## Future Enhancements

Potential improvements include:

- Support for additional document formats.
- Streaming AI responses.
- Conversation history and chat management.
- Advanced document filtering and metadata search.
- Improved document-processing pipelines.
- More advanced caching strategies.
- Document-level access control and sharing.
- Automated testing and CI/CD integration.
- Cloud deployment and monitoring.
- Enhanced evaluation of retrieval accuracy and response quality.

## License

This project is licensed under the MIT License.

See the [LICENSE](LICENSE) file for details.

## Author

**Md Shahjahan**

- GitHub: [@mniMdShahjahan](https://github.com/mniMdShahjahan)
- LinkedIn: [Md Shahjahan](https://www.linkedin.com/in/md-shahjahan-a1a0481b9/)

---

\<p align="center">   If you find this project interesting, consider giving it a ⭐ on GitHub! \</p>

\<p align="center">   Built with Java, Spring Boot, Spring AI, React.js and PostgreSQL. \</p>
