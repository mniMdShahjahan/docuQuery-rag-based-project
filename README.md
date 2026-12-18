
# DocuQuery: AI-Powered Document Assistant

<p align="center">
  <strong>Intelligent Document Question Answering Using Retrieval-Augmented Generation (RAG)</strong>
</p>

<p align="center">
  A full-stack AI-powered document assistant that allows users to upload documents and interact with their content through natural language questions.
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Java-21-orange?logo=openjdk" alt="Java 21" />
  <img src="https://img.shields.io/badge/Spring%20Boot-4.1.0-brightgreen?logo=springboot" alt="Spring Boot" />
  <img src="https://img.shields.io/badge/Spring%20AI-2.0.0-blue" alt="Spring AI" />
  <img src="https://img.shields.io/badge/React.js-Frontend-61DAFB?logo=react" alt="React" />
  <img src="https://img.shields.io/badge/PostgreSQL-Database-4169E1?logo=postgresql" alt="PostgreSQL" />
  <img src="https://img.shields.io/badge/PGVector-Vector%20Search-336791" alt="PGVector" />
  <img src="https://img.shields.io/badge/License-MIT-yellow.svg" alt="MIT License" />
</p>

---

## Overview

**DocuQuery** is a full-stack AI-powered document assistant designed to make information retrieval from documents faster, smarter, and more intuitive.

Traditional document management systems require users to manually search through large documents to find relevant information. DocuQuery addresses this problem using **Retrieval-Augmented Generation (RAG)**, enabling users to ask questions in natural language and receive context-aware responses based on their uploaded documents.

The application combines Spring Boot, Spring AI, OpenAI Embeddings, PostgreSQL with PGVector, and a React.js frontend to deliver an intelligent document interaction experience.

The system processes uploaded documents, extracts their content, divides the text into smaller chunks, generates vector embeddings, and stores them for semantic retrieval.

## Key Features

- Document upload and processing
- Automatic text extraction
- Intelligent text chunking
- OpenAI-powered vector embeddings
- Semantic similarity search
- Vector storage using PostgreSQL and PGVector
- Natural language question answering
- Context-aware AI-generated responses
- Retrieval-Augmented Generation (RAG)

## Technology Stack

**Backend:** Java 21, Spring Boot, Spring AI

**Frontend:** React.js, JavaScript, HTML, CSS

**AI Integration:** OpenAI API, OpenAI Embeddings, Large Language Models (LLMs)

**Database:** PostgreSQL, PGVector

**AI Architecture:** Retrieval-Augmented Generation (RAG), Semantic Search, Vector Embeddings

## How It Works

1. Users upload documents to DocuQuery.
2. The backend extracts text from uploaded documents.
3. Extracted text is divided into smaller chunks.
4. OpenAI Embeddings converts text chunks into vector representations.
5. Vectors are stored in PostgreSQL using PGVector.
6. Users ask questions in natural language.
7. The system converts the question into a vector embedding.
8. PGVector retrieves the most relevant document chunks through similarity search.
9. Retrieved context is passed to the AI model.
10. The AI generates a context-aware response based on the uploaded documents.

## Project Architecture

React.js Frontend → Spring Boot Backend → Spring AI → OpenAI Embeddings → PostgreSQL + PGVector → Semantic Search → LLM Response

## License

This project is licensed under the MIT License.
