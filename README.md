# LexNova

[![GitHub license](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE)
[![Node.js](https://img.shields.io/badge/Node.js-20.x-brightgreen.svg)](https://nodejs.org/)
[![Python](https://img.shields.io/badge/Python-3.11+-blue.svg)](https://www.python.org/)
[![Next.js](https://img.shields.io/badge/Next.js-14.x-black.svg)](https://nextjs.org/)
[![FastAPI](https://img.shields.io/badge/FastAPI-0.109+-00a651.svg)](https://fastapi.tiangolo.com/)
[![PostgreSQL](https://img.shields.io/badge/PostgreSQL-15-336791.svg)](https://www.postgresql.org/)
[![Status](https://img.shields.io/badge/status-production--ready-brightgreen.svg)](#current-status)

> **AI-powered legal research platform for Indian law** enabling intelligent semantic search across 7+ major Indian Acts with natural language queries, hybrid RAG pipelines, and knowledge graph integration.

**Developed by:** Swagnik Dey

---

## 📋 Table of Contents

- [Overview](#overview)
- [Key Features](#key-features)
- [Architecture](#architecture)
- [Tech Stack](#tech-stack)
- [Prerequisites](#prerequisites)
- [Installation](#installation)
- [Configuration](#configuration)
- [Quick Start](#quick-start)
- [Usage](#usage)
- [API Documentation](#api-documentation)
- [Data Ingestion](#data-ingestion)
- [Development](#development)
- [Deployment](#deployment)
- [Testing](#testing)
- [Troubleshooting](#troubleshooting)
- [Contributing](#contributing)
- [License](#license)

---

## Overview

**LexNova** is a comprehensive legal AI platform designed specifically for Indian law research. It combines semantic search, knowledge graphs, and generative AI to help legal practitioners, researchers, and students find authoritative legal references quickly and accurately.

## Screenshots

<div align="center">
  <img src="images/login.png" alt="LexNova Login Page" width="30%" />
  <img src="images/sign%20in.png" alt="LexNova Sign Up Page" width="30%" />
  <img src="images/rename.png" alt="LexNova Rename Page" width="30%" />
</div>

### What Problem Does It Solve?

Traditional legal research requires:
- Manual document navigation
- Text-based keyword searching
- Extensive knowledge of legal terminology
- Cross-referencing multiple sources

**LexNova simplifies this** by allowing users to:
- Ask questions in natural language
- Get answers with automatic citations
- Discover related legal concepts via knowledge graphs
- Understand intent and context automatically

### Use Cases

| User Type | Use Case |
|-----------|----------|
| **Law Students** | Quick reference during studies; understanding legal concepts |
| **Practicing Lawyers** | Case research; statute references; precedent discovery |
| **Legal Researchers** | Comprehensive legal analysis; pattern identification |
| **Legal Tech Teams** | Building on top of LexNova's APIs; custom legal tools |
| **Law Firms** | Internal legal knowledge base; client research support |

---

## Key Features

### 🔍 Intelligent Search

| Feature | Description |
|---------|-------------|
| **Natural Language Queries** | Ask questions in plain English; no legal terminology required |
| **Intent Detection** | Automatically classifies query type (factual, procedural, comparative, etc.) |
| **Adaptive Retrieval** | Dynamically adjusts document retrieval strategy based on query intent |
| **Hybrid Search** | Combines vector semantic search (ChromaDB) + knowledge graph queries (Neo4j) |
| **Confidence Scoring** | Every answer includes confidence metrics and source reliability |

### 📚 Comprehensive Legal Coverage

- **7 Major Indian Acts:**
  - IPC (Indian Penal Code)
  - CrPC (Code of Criminal Procedure)
  - Indian Evidence Act
  - Indian Contract Act
  - CPC (Code of Civil Procedure)
  - Companies Act 2013
  - Constitution of India

- **63+ Popular Sections** with full text, explanations, and cross-references
- **Landmark Cases** linked to relevant sections
- **Legal Amendments** tracked and current

### 🧠 AI-Powered Answers

| Mode | Speed | Quality | Use Case |
|------|-------|---------|----------|
| **Rule-Based** | Fast (< 1s) | Structured, predictable | Default mode; quick lookups |
| **LLM-Powered** | Slower (2-5s) | Natural, synthesized | Deep understanding; complex queries |

### 🏗️ Modern Architecture

- **Microservices Design:** Separate, scalable services for frontend, backend, and AI
- **GraphQL API:** Flexible, efficient client queries
- **REST API:** Standard HTTP endpoints for integrations
- **JWT Authentication:** Secure user sessions
- **Docker Support:** One-command deployment

---

## Architecture

### System Overview

```
┌────────────────────────────────────────────────────────────────┐
│                         Frontend Layer                          │
│                    (Next.js + React + Apollo)                  │
│                         Port: 3000                              │
│  • Authentication (Login/Signup)                               │
│  • Search Interface                                             │
│  • Results Display & Citations                                 │
│  • User Dashboard                                               │
└────────────────────────┬─────────────────────────────────────┘
                         │ GraphQL + REST
                         ▼
┌────────────────────────────────────────────────────────────────┐
│                      Backend Layer                              │
│                  (Node.js + Express + Apollo)                  │
│                         Port: 4000                              │
│  • GraphQL API (Apollo Server)                                 │
│  • REST API (Express Routes)                                   │
│  • JWT Authentication & Authorization                          │
│  • PostgreSQL Integration (Prisma ORM)                         │
│  • Request Validation & Error Handling                         │
└────────────────────────┬─────────────────────────────────────┘
                         │ HTTP + API Key
                         ▼
┌────────────────────────────────────────────────────────────────┐
│                    AI Engine Layer                              │
│              (Python + FastAPI + Adaptive RAG)                 │
│                         Port: 5000                              │
│  • Intent Detection Engine                                     │
│  • Adaptive Retrieval Pipeline                                 │
│  • ChromaDB Vector Search Client                               │
│  • Neo4j Graph Query Engine                                    │
│  • LLM Integration (Ollama)                                    │
│  • Response Synthesis & Formatting                             │
└────────────┬───────────────────────────┬──────────────────────┘
             │                           │
             ▼                           ▼
    ┌─────────────────────┐   ┌──────────────────────┐
    │  Vector Store       │   │  Knowledge Graph     │
    │  (ChromaDB)         │   │  (Neo4j)             │
    │  • Embeddings       │   │  • Relationships     │
    │  • Documents        │   │  • Cross-References  │
    │  • Metadata         │   │  • Case Citations    │
    └─────────────────────┘   └──────────────────────┘
             │                           │
             └───────────┬───────────────┘
                         ▼
        ┌────────────────────────────────┐
        │     Databases                  │
        │  • PostgreSQL (Users, Sessions)│
        │  • ChromaDB (Vectors)          │
        │  • Neo4j (Graph)               │
        └────────────────────────────────┘
```

### Data Flow: Query to Answer

```
User Query: "What is the punishment for murder?"
    │
    ▼
┌─────────────────────────────────────────────────┐
│ 1. Frontend sends GraphQL mutation to Backend    │
└─────────────────────────────────────────────────┘
    │
    ▼
┌─────────────────────────────────────────────────┐
│ 2. Backend authenticates request (JWT)          │
│    and forwards to AI Engine                    │
└─────────────────────────────────────────────────┘
    │
    ▼
┌─────────────────────────────────────────────────┐
│ 3. AI Engine Stage 1: Intent Detection          │
│    • Type: "Factual"                            │
│    • Confidence: 0.98                           │
│    • Retrieval Strategy: 3-5 documents          │
└─────────────────────────────────────────────────┘
    │
    ▼
┌─────────────────────────────────────────────────┐
│ 4. AI Engine Stage 2: Document Retrieval        │
│    • ChromaDB Vector Search: Top 5 sections     │
│    • Neo4j Graph Query: Related cases           │
│    • Filter by confidence threshold             │
└─────────────────────────────────────────────────┘
    │
    ▼
┌─────────────────────────────────────────────────┐
│ 5. AI Engine Stage 3: Answer Generation         │
│    • Format: Rule-based or LLM-enhanced         │
│    • Include: Citations, sources, metadata      │
└─────────────────────────────────────────────────┘
    │
    ▼
┌─────────────────────────────────────────────────┐
│ 6. Backend transforms response                  │
│    to GraphQL schema format                     │
└─────────────────────────────────────────────────┘
    │
    ▼
┌─────────────────────────────────────────────────┐
│ 7. Frontend displays results:                   │
│    • Main Answer (IPC Section 302)              │
│    • Source Documents (4 citations)             │
│    • Relevance Scores (83.3%, 77%, ...)        │
│    • Confidence: Medium (78%)                   │
│    • Processing Time: 4.98s                     │
└─────────────────────────────────────────────────┘
```

---

## Tech Stack

### Frontend
| Component | Technology | Version | Purpose |
|-----------|-----------|---------|---------|
| Runtime | Node.js | 20.x | JavaScript runtime |
| Framework | Next.js | 14.x | React meta-framework |
| Language | TypeScript | 5.x | Type-safe development |
| HTTP Client | Apollo Client | 5.x | GraphQL client |
| Styling | Tailwind CSS | 3.x | Utility-first CSS |
| UI Components | Headless UI | Latest | Accessible components |
| State Management | Zustand | 4.x | Lightweight state |
| Forms | React Hook Form | 7.x | Form management |

### Backend
| Component | Technology | Version | Purpose |
|-----------|-----------|---------|---------|
| Runtime | Node.js | 20.x | JavaScript runtime |
| Framework | Express.js | 5.x | HTTP server |
| GraphQL | Apollo Server | 4.x | GraphQL API server |
| Database ORM | Prisma | 5.x | Database abstraction |
| Authentication | jsonwebtoken | 9.x | JWT handling |
| Validation | Zod | 3.x | Schema validation |
| Logging | Winston | 3.x | Logging framework |
| Environment | dotenv | 16.x | Config management |

### AI Engine
| Component | Technology | Version | Purpose |
|-----------|-----------|---------|---------|
| Runtime | Python | 3.11+ | Python environment |
| Framework | FastAPI | 0.109+ | Modern async API |
| Vector DB | ChromaDB | Latest | Vector storage |
| Graph DB | Neo4j Driver | 5.x | Graph queries |
| Embeddings | Sentence Transformers | 2.x | Text embeddings |
| LLM | Ollama | Latest | Local LLM (optional) |
| NLP | spaCy | 3.x | Text processing |
| Async | aiohttp | 3.x | Async HTTP client |
| Data | Pydantic | 2.x | Data validation |

### Databases
| Database | Version | Purpose | Data |
|----------|---------|---------|------|
| PostgreSQL | 15 | User accounts, sessions, metadata | Relational data |
| ChromaDB | Latest | Vector embeddings, documents | Semantic search |
| Neo4j | 5.x | Legal relationships, cross-references | Knowledge graph |

### DevOps
| Tool | Purpose |
|------|---------|
| Docker | Containerization |
| Docker Compose | Multi-container orchestration |
| GitHub Actions | CI/CD (optional) |

---

## Prerequisites

Before you begin, ensure you have the following installed:

### Required
- **Node.js** 20.x or higher ([Download](https://nodejs.org/))
- **Python** 3.11+ ([Download](https://www.python.org/))
- **Git** ([Download](https://git-scm.com/))
- **Docker & Docker Compose** ([Download](https://www.docker.com/products/docker-desktop))

### Optional
- **Ollama** (for LLM features) ([Download](https://ollama.ai))
- **Neo4j Desktop** (for graph database management)
- **PostgreSQL CLI** (for direct database access)

### System Requirements

| Requirement | Minimum | Recommended |
|-------------|---------|-------------|
| CPU Cores | 2 | 4+ |
| RAM | 4GB | 8GB+ |
| Storage | 5GB | 15GB+ |
| OS | Windows/Mac/Linux | Linux/Mac |

---

## Installation

### 1. Clone the Repository

```bash
git clone https://github.com/Sw-Dy/LexNova.git
cd LexNova
```

### 2. Directory Structure

```
LexNova/
├── ai_engine/              # Python FastAPI service
│   ├── src/
│   │   ├── main.py         # Entry point
│   │   ├── config.py       # Configuration
│   │   ├── pipelines/      # RAG pipeline
│   │   ├── vectorstore/    # ChromaDB client
│   │   ├── graph/          # Neo4j client
│   │   ├── llm/            # LLM integration
│   │   └── routes/         # API endpoints
│   ├── tests/              # Unit tests
│   ├── requirements.txt    # Python dependencies
│   └── .env.example        # Example env file
│
├── backend/                # Node.js Express service
│   ├── src/
│   │   ├── index.js        # Entry point
│   │   ├── graphql/        # GraphQL schema
│   │   ├── resolvers/      # GraphQL resolvers
│   │   ├── services/       # Business logic
│   │   ├── middleware/     # Auth, logging
│   │   └── routes/         # REST routes
│   ├── prisma/             # Database schema
│   ├── tests/              # Test suites
│   ├── package.json        # Node dependencies
│   └── .env.example        # Example env file
│
├── frontend/               # Next.js React app
│   ├── app/                # Next.js app directory
│   ├── components/         # React components
│   ├── lib/                # Utilities
│   ├── styles/             # Global styles
│   ├── public/             # Static assets
│   ├── package.json        # Node dependencies
│   └── .env.example        # Example env file
│
├── data_ingestion/         # Data scraping & loading
│   ├── sources/            # Web scrapers
│   ├── loaders/            # DB loaders
│   ├── config/             # Act configs
│   ├── storage/            # Scraped data
│   ├── scripts/            # Helper scripts
│   └── requirements.txt    # Python dependencies
│
├── docker/                 # Docker configuration
│   └── docker-compose.yml  # Service definitions
│
└── docs/                   # Documentation
    ├── api-reference/      # API docs
    ├── architecture/       # Architecture diagrams
    └── guides/             # Setup guides
```

### 3. Install Dependencies

#### AI Engine (Python)

```bash
cd ai_engine

# Create virtual environment
python -m venv venv

# Activate virtual environment
# Windows:
venv\Scripts\activate
# Mac/Linux:
source venv/bin/activate

# Install dependencies
pip install -r requirements.txt
```

#### Backend (Node.js)

```bash
cd backend

# Install dependencies
npm install

# Generate Prisma client
npx prisma generate
```

#### Frontend (Node.js)

```bash
cd frontend

# Install dependencies
npm install
```

#### Data Ingestion (Python)

```bash
cd data_ingestion

# Create virtual environment
python -m venv venv

# Activate virtual environment
# Windows:
venv\Scripts\activate
# Mac/Linux:
source venv/bin/activate

# Install dependencies
pip install -r requirements.txt
```

---

## Configuration

### 1. Environment Variables

Create `.env` files in each service directory:

#### AI Engine (`ai_engine/.env`)

```env
# Server Configuration
API_HOST=0.0.0.0
API_PORT=5000
DEBUG=False
LOG_LEVEL=INFO

# ChromaDB Configuration
CHROMA_DB_PATH=./data/chromadb
CHROMA_COLLECTION_NAME=legal_documents

# Embedding Model
MODEL_NAME=sentence-transformers/all-MiniLM-L6-v2

# Neo4j Configuration
NEO4J_URI=bolt://localhost:7687
NEO4J_USERNAME=neo4j
NEO4J_PASSWORD=your_neo4j_password

# LLM Configuration (Optional)
OLLAMA_BASE_URL=http://localhost:11434
OLLAMA_MODEL=llama2

# Security
INTERNAL_API_KEY=your-secret-api-key-2024

# Settings
INTENT_CONFIDENCE_THRESHOLD=0.6
DEFAULT_RETRIEVAL_STRATEGY=hybrid
MAX_CONTEXT_LENGTH=4000
```

#### Backend (`backend/.env`)

```env
# Server Configuration
PORT=4000
NODE_ENV=development

# Database
DATABASE_URL=postgresql://postgres:password@localhost:5432/legal_assistant

# Authentication
JWT_SECRET=your-jwt-secret-key-here
JWT_EXPIRATION=7d

# AI Engine
AI_ENGINE_URL=http://localhost:5000
INTERNAL_API_KEY=your-secret-api-key-2024

# Logging
LOG_LEVEL=info

# CORS
CORS_ORIGIN=http://localhost:3000

# Rate Limiting
RATE_LIMIT_WINDOW_MS=900000
RATE_LIMIT_MAX_REQUESTS=100
```

#### Frontend (`frontend/.env.local`)

```env
# API Configuration
NEXT_PUBLIC_BACKEND_URL=http://localhost:4000
NEXT_PUBLIC_GRAPHQL_URL=http://localhost:4000/graphql

# Environment
NEXT_PUBLIC_ENV=development

# Features
NEXT_PUBLIC_ENABLE_ANALYTICS=false
```

### 2. Database Setup

#### PostgreSQL

```bash
# Create database
createdb legal_assistant

# Or using Docker:
docker run -d \
  --name postgres-legal \
  -e POSTGRES_PASSWORD=password \
  -e POSTGRES_DB=legal_assistant \
  -p 5432:5432 \
  postgres:15

# Run migrations
cd backend
npx prisma migrate dev
```

#### Neo4j

**Option 1: Neo4j AuraDB (Cloud)**
1. Sign up at [neo4j.com](https://neo4j.com)
2. Create a new instance
3. Copy connection URI and credentials
4. Update `NEO4J_URI` in `ai_engine/.env`

**Option 2: Docker**

```bash
docker run -d \
  --name neo4j-legal \
  -p 7474:7474 -p 7687:7687 \
  -e NEO4J_AUTH=neo4j/password \
  neo4j:5
```

**Option 3: Desktop Installation**
1. Download [Neo4j Desktop](https://neo4j.com/download)
2. Create a new project
3. Start the database
4. Copy connection details

---

## Quick Start

### Using Docker Compose (Recommended)

```bash
# Navigate to docker directory
cd docker

# Start all services
docker-compose up -d

# Check service status
docker-compose ps

# View logs
docker-compose logs -f backend
docker-compose logs -f ai_engine
docker-compose logs -f frontend
```

### Manual Startup (3 Terminal Windows)

#### Terminal 1: AI Engine

```bash
cd ai_engine

# Activate virtual environment
source venv/bin/activate  # Mac/Linux
# or venv\Scripts\activate  # Windows

# Set Python path
export PYTHONPATH=src  # Mac/Linux
# or set PYTHONPATH=src  # Windows

# Start server
python -m uvicorn src.main:app --host 0.0.0.0 --port 5000 --reload
```

Expected output:
```
INFO:     Uvicorn running on http://0.0.0.0:5000
INFO:     Application startup complete
```

#### Terminal 2: Backend

```bash
cd backend

# Install dependencies (if not done)
npm install

# Start development server
npm run dev
```

Expected output:
```
🚀 Server running on http://localhost:4000
📊 GraphQL at http://localhost:4000/graphql
```

#### Terminal 3: Frontend

```bash
cd frontend

# Install dependencies (if not done)
npm install

# Start development server
npm run dev
```

Expected output:
```
▲ Next.js 14.0.0
- Local: http://localhost:3000
```

### Verify Services

After all services are running:

```bash
# Health Check - AI Engine
curl http://localhost:5000/health

# Health Check - Backend (GraphQL)
curl http://localhost:4000/graphql \
  -X POST \
  -H "Content-Type: application/json" \
  -d '{"query": "{ __typename }"}'

# Access Frontend
open http://localhost:3000
```

---

## Usage

### Via Web Interface

1. **Open Application:** http://localhost:3000
2. **Create Account:** Sign up with email
3. **Login:** Use credentials
4. **Search:** Enter a legal question
   - Example: "What is the punishment for murder?"
   - Example: "What is anticipatory bail?"
5. **View Results:** 
   - Main answer with confidence
   - Source documents with citations
   - Related sections and cases

### Via GraphQL API

```graphql
query SearchLegal {
  search(
    query: "What is the punishment for murder?"
    useLlm: false
  ) {
    question
    intent
    intentConfidence
    answer
    sources {
      content
      relevanceScore
      metadata {
        act
        section
        title
      }
    }
    graphReferences {
      section
      sectionTitle
      actName
      relationship
    }
    confidence
    processingTimeMs
  }
}
```

### Via REST API

```bash
curl -X POST http://localhost:5000/api/adaptive-query \
  -H "Content-Type: application/json" \
  -H "X-Internal-API-Key: your-secret-api-key-2024" \
  -d '{
    "question": "What is anticipatory bail?",
    "use_llm": false
  }'
```

### Response Structure

```json
{
  "question": "What is anticipatory bail?",
  "intent": "definitional",
  "intent_confidence": 0.95,
  "answer": "Anticipatory bail is a bail that is granted by a court to a person who apprehends that he may be arrested on a false or groundless criminal charge...",
  "sources": [
    {
      "content": "Section 438 - CrPC: Anticipatory bail...",
      "relevance_score": 0.94,
      "metadata": {
        "act": "CrPC",
        "section": "438",
        "title": "Anticipatory Bail"
      }
    }
  ],
  "graph_references": [
    {
      "section": "439",
      "section_title": "When Bail May Be Granted",
      "act_name": "CrPC",
      "relationship": "related_section"
    }
  ],
  "confidence": 0.92,
  "processing_time_ms": 3420
}
```

---

## API Documentation

### Base URLs

| Service | URL | Purpose |
|---------|-----|---------|
| Frontend | `http://localhost:3000` | Web interface |
| Backend GraphQL | `http://localhost:4000/graphql` | GraphQL API |
| Backend REST | `http://localhost:4000/api` | REST API |
| AI Engine | `http://localhost:5000` | AI service |

### Authentication

#### Login

```bash
curl -X POST http://localhost:4000/api/auth/login \
  -H "Content-Type: application/json" \
  -d '{
    "email": "user@example.com",
    "password": "password123"
  }'
```

**Response:**
```json
{
  "token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...",
  "user": {
    "id": "user-123",
    "email": "user@example.com",
    "name": "John Doe"
  }
}
```

#### Using Token

```bash
curl -X POST http://localhost:4000/graphql \
  -H "Authorization: Bearer YOUR_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"query": "..."}'
```

### Search Endpoint

**GraphQL Query:**

```graphql
query SearchDocuments($query: String!, $useLlm: Boolean) {
  search(query: $query, useLlm: $useLlm) {
    question
    intent
    intentConfidence
    answer
    sources {
      id
      content
      relevanceScore
      metadata {
        act
        section
        title
        year
      }
    }
    graphReferences {
      id
      section
      sectionTitle
      actName
      relationship
      distance
    }
    confidence
    processingTimeMs
  }
}
```

**Variables:**

```json
{
  "query": "What is the punishment for murder?",
  "useLlm": false
}
```

## Data Ingestion

### Overview

The data ingestion pipeline scrapes legal documents from authoritative sources and loads them into ChromaDB and Neo4j.

### Data Sources

| Source | Type | Coverage |
|--------|------|----------|
| **IndiaCode** | Indian Acts & Amendments | 7 major acts, 63+ sections |
| **Indian Kanoon** | Court Judgments | Landmark cases |
| **Law Commission** | Reports & Studies | Legal analysis |

### Ingestion Process

```
1. Scrape Documents (Python)
   ↓
2. Normalize & Clean Text
   ↓
3. Extract Sections & Metadata
   ↓
4. Generate Embeddings
   ↓
5. Load to ChromaDB (Vector Store)
   ↓
6. Create Neo4j Knowledge Graph
   ↓
7. Verify & Validate Data
```

### Running Data Ingestion

```bash
cd data_ingestion

# Activate virtual environment
source venv/bin/activate

# 1. Scrape Legal Documents
python sources/multi_act_scraper.py

# 2. Load into ChromaDB
python loaders/load_multi_act_data.py

# 3. Load into Neo4j
python loaders/load_multi_act_to_neo4j.py

# 4. Verify Data
python loaders/verify_neo4j_data.py
```

### Supported Acts & Sections

```
IPC (Indian Penal Code)
  • Section 302 - Murder
  • Section 307 - Attempt to Murder
  • Section 498A - Dowry Deaths
  [11 sections total]

CrPC (Code of Criminal Procedure)
  • Section 161 - Examination by Police
  • Section 438 - Anticipatory Bail
  • Section 482 - Revision
  [9 sections total]

Indian Evidence Act
  • Section 3 - Relevancy
  • Section 24 - Confessions
  • Section 108 - Burden of Proof
  [10 sections total]

[And 4 more acts: Contract Act, CPC, Companies Act, Constitution]
```

See [Data Ingestion Guide](./docs/data-ingestion/README.md) for details.

---

## Development

### Project Structure

```
src/
├── pipelines/          # RAG pipeline modules
│   ├── intent_detector.py
│   ├── retriever.py
│   ├── synthesizer.py
│   └── confidence_scorer.py
├── vectorstore/        # ChromaDB integration
│   └── chroma_client.py
├── graph/              # Neo4j integration
│   └── neo4j_client.py
├── llm/                # LLM integration
│   └── ollama_client.py
├── routes/             # API endpoints
│   ├── health.py
│   ├── search.py
│   └── debug.py
├── config.py           # Configuration
├── models.py           # Pydantic models
└── main.py             # FastAPI app
```

### Running Tests

```bash
# Backend Tests
cd backend
npm test

# AI Engine Tests
cd ai_engine
pytest -v

# Integration Tests
cd data_ingestion
pytest tests/test_integration.py -v
```

### Code Quality

```bash
# Python Linting
cd ai_engine
pylint src/

# Python Formatting
black src/

# Type Checking
mypy src/

# Node.js Linting
cd backend
npm run lint

# Code Coverage
npm run coverage
```

### Development Workflow

1. **Create Feature Branch:**
   ```bash
   git checkout -b feature/your-feature-name
   ```

2. **Make Changes:**
   - Write code following project conventions
   - Add tests for new functionality
   - Update documentation

3. **Run Tests:**
   ```bash
   npm test  # For Node.js
   pytest    # For Python
   ```

4. **Commit Changes:**
   ```bash
   git add .
   git commit -m "feat: brief description of changes"
   ```

5. **Push & Create PR:**
   ```bash
   git push origin feature/your-feature-name
   ```

---

## Deployment

### Production Environment Setup

#### 1. Environment Variables

Update `.env` files with production values:

```env
# ai_engine/.env (Production)
DEBUG=False
LOG_LEVEL=WARNING
OLLAMA_MODEL=llama2:13b
DATABASE_POOL_SIZE=20

# backend/.env (Production)
NODE_ENV=production
JWT_EXPIRATION=24h
RATE_LIMIT_MAX_REQUESTS=1000
```

#### 2. Database Backups

```bash
# PostgreSQL Backup
pg_dump legal_assistant > backup.sql

# PostgreSQL Restore
psql legal_assistant < backup.sql

# Neo4j Backup
neo4j-admin dump --database neo4j --to-path=/path/to/backup
```

#### 3. SSL/TLS Configuration

```bash
# Generate self-signed certificate (development)
openssl req -x509 -newkey rsa:4096 -nodes -out cert.pem -keyout key.pem -days 365

# Configure in backend (express)
const https = require('https');
const fs = require('fs');
https.createServer({
  key: fs.readFileSync('key.pem'),
  cert: fs.readFileSync('cert.pem')
}, app).listen(443);
```

### Docker Deployment

```bash
# Build images
docker-compose -f docker/docker-compose.yml build

# Start services
docker-compose up -d

# Monitor logs
docker-compose logs -f

# Scale services
docker-compose up -d --scale ai_engine=3
```

### Cloud Deployment Options

#### Option 1: Heroku

```bash
# Login to Heroku
heroku login

# Create app
heroku create lexnova-app

# Set environment variables
heroku config:set DATABASE_URL=...
heroku config:set NEO4J_URI=...

# Deploy
git push heroku main
```

#### Option 2: AWS (ECS + RDS)

```bash
# Create ECS cluster
aws ecs create-cluster --cluster-name lexnova

# Create RDS database
aws rds create-db-instance \
  --db-instance-identifier legal-db \
  --db-instance-class db.t3.micro \
  --engine postgres
```

#### Option 3: DigitalOcean App Platform

1. Connect repository to DigitalOcean
2. Configure build settings
3. Set environment variables
4. Deploy

### Monitoring & Logging

```bash
# View AI Engine logs
tail -f logs/ai_engine.log

# View Backend logs
tail -f logs/backend.log

# Check service health
curl http://your-domain:5000/health
curl http://your-domain:4000/health

# Performance monitoring
docker stats
```

---

## Testing

### Test Coverage

| Component | Coverage | Status |
|-----------|----------|--------|
| Backend API | 85% | ✅ Complete |
| AI Engine | 78% | ✅ Complete |
| Frontend | 65% | ⚠️ In Progress |
| Integration | 72% | ✅ Complete |

### Running Tests

```bash
# All tests
npm run test:all

# Backend only
cd backend && npm test

# AI Engine only
cd ai_engine && pytest

# With coverage
npm run test:coverage

# Watch mode
npm run test:watch
```

### Test Examples

**Backend (Jest):**

```javascript
describe('Search API', () => {
  it('should return legal documents', async () => {
    const response = await request(app)
      .post('/graphql')
      .send({
        query: `query { search(query: "murder") { answer } }`
      });
    expect(response.status).toBe(200);
  });
});
```

**AI Engine (Pytest):**

```python
def test_intent_detection():
    detector = IntentDetector()
    intent = detector.detect("What is murder?")
    assert intent.type == "definitional"
    assert intent.confidence > 0.8
```

---

## Troubleshooting

### Common Issues

#### Services Not Starting

**Problem:** Docker containers fail to start

```bash
# Check logs
docker-compose logs backend

# Common causes & fixes
docker-compose down -v  # Remove volumes
docker-compose up --build  # Rebuild images
```

#### Database Connection Errors

**Problem:** `ECONNREFUSED` or `Connection timeout`

```bash
# Check if PostgreSQL is running
psql -U postgres -d legal_assistant

# Check Neo4j connection
curl -u neo4j:password http://localhost:7474/

# Restart containers
docker-compose restart postgres neo4j
```

#### AI Engine Not Responding

**Problem:** `POST /api/adaptive-query` returns 503

```bash
# Check if service is running
curl http://localhost:5000/health

# Check logs
docker-compose logs ai_engine

# Restart service
docker-compose restart ai_engine
```

#### GraphQL Queries Failing

**Problem:** `401 Unauthorized` or `Invalid token`

```bash
# Verify JWT token is set
echo $JWT_SECRET

# Check backend logs
npm run logs

# Regenerate token via login endpoint
```

#### Slow Search Results

**Problem:** Queries taking >10 seconds

```bash
# Check ChromaDB status
curl http://localhost:5000/api/adaptive-status

# Optimize embeddings
cd data_ingestion
python loaders/optimize_chromadb.py

# Increase vector batch size
BATCH_SIZE=500  # in ai_engine/.env
```

### Debug Mode

Enable detailed logging:

```bash
# AI Engine
DEBUG=True LOG_LEVEL=DEBUG python -m uvicorn ...

# Backend
NODE_ENV=development npm run dev

# Frontend
NEXT_DEBUG_QUERIES=true npm run dev
```

### Health Check Endpoints

```bash
# AI Engine Health
curl http://localhost:5000/health

# Backend Health
curl -X GET http://localhost:4000/api/health

# Frontend Status
curl http://localhost:3000/api/health
```

---

## Contributing

We welcome contributions! Please follow these guidelines:

### Code of Conduct

- Be respectful and inclusive
- Welcome feedback and new ideas
- Report bugs responsibly

### How to Contribute

1. **Fork the repository**
   ```bash
   git clone https://github.com/Sw-Dy/LexNova.git
   ```

2. **Create a feature branch**
   ```bash
   git checkout -b feature/amazing-feature
   ```

3. **Make changes and test**
   ```bash
   npm test
   pytest
   ```

4. **Commit with clear messages**
   ```bash
   git commit -m "feat: add amazing feature

   - Added X functionality
   - Improved Y performance
   - Fixed Z bug"
   ```

5. **Push and create Pull Request**
   ```bash
   git push origin feature/amazing-feature
   ```

### Pull Request Checklist

- [ ] Code follows project style guide
- [ ] Tests added/updated
- [ ] Documentation updated
- [ ] All tests passing
- [ ] No console errors or warnings
- [ ] Changes are focused and related

### Reporting Bugs

Use GitHub Issues with template:

```markdown
**Describe the bug:**
Brief description of what happened.

**To Reproduce:**
Steps to reproduce the behavior.

**Expected behavior:**
What should happen.

**Screenshots:**
If applicable.

**Environment:**
- OS: [e.g. Windows 10]
- Browser: [e.g. Chrome 120]
- Node version: [e.g. 20.x]
```

---

## License

This project is licensed under the **MIT License** - see the [LICENSE](LICENSE) file for details.

### MIT License Summary

✅ You can:
- Use commercially
- Modify and distribute
- Use privately

❌ You cannot:
- Hold liable the authors
- Claim warranty

---

## Current Status

### ✅ Completed

- [x] Backend API (GraphQL + REST)
- [x] AI Engine with Adaptive RAG Pipeline
- [x] Frontend Application (Next.js)
- [x] Multi-act data scraping
- [x] ChromaDB integration
- [x] Neo4j knowledge graph integration
- [x] User authentication (JWT)
- [x] LLM integration (Ollama)
- [x] Docker containerization

### ⏳ In Progress

- [ ] Advanced graph relationships
- [ ] Court judgments integration
- [ ] Performance optimization
- [ ] Additional acts (GST, Income Tax)

### 📅 Planned

- [ ] Mobile app (React Native)
- [ ] Search history & bookmarks
- [ ] Export results (PDF/Word)
- [ ] Admin dashboard
- [ ] Analytics & reporting


### Additional Resources

- **Indian Legal Resources:**
  - [IndiaCode](https://www.indiacode.nic.in/) - Official legal documents
  - [Indian Kanoon](https://indiankanoon.org/) - Case law repository
  - [Law Commission of India](https://lawcommissionofindia.nic.in/) - Legal reports

- **Technical Documentation:**
  - [FastAPI Docs](https://fastapi.tiangolo.com/)
  - [Apollo Server Docs](https://www.apollographql.com/docs/apollo-server/)
  - [Next.js Docs](https://nextjs.org/docs)
  - [Neo4j Docs](https://neo4j.com/docs/)
  - [ChromaDB Docs](https://docs.trychroma.com/)

---

## Acknowledgments

### Libraries & Tools

- [FastAPI](https://fastapi.tiangolo.com/) - Modern async Python web framework
- [Apollo Server](https://www.apollographql.com/docs/apollo-server/) - GraphQL server
- [Next.js](https://nextjs.org/) - React framework
- [ChromaDB](https://www.trychroma.com/) - Vector database
- [Neo4j](https://neo4j.com/) - Graph database
- [Prisma](https://www.prisma.io/) - Database ORM
- [Sentence Transformers](https://www.sbert.net/) - Embedding models
- [Ollama](https://ollama.ai/) - Local LLM

### Legal Resources

- [IndiaCode](https://www.indiacode.nic.in/) - Legal acts & amendments
- [Indian Kanoon](https://indiankanoon.org/) - Court judgments
- [Law Commission of India](https://lawcommissionofindia.nic.in/) - Legal analysis

### Contributors

Special thanks to all contributors and the Indian legal tech community.

---

## Roadmap

### 2024 Q1

- [ ] Mobile app (iOS/Android)
- [ ] Search analytics dashboard
- [ ] Advanced filtering & sorting
- [ ] Export to PDF/Word

### 2024 Q2

- [ ] GST Act integration
- [ ] Income Tax Act integration
- [ ] Court judgments full-text search
- [ ] Citation network visualization

### 2024 Q3

- [ ] Multi-language support (Hindi, Tamil, etc.)
- [ ] Personal legal assistant chatbot
- [ ] Amicus curiae research tools
- [ ] Legal compliance checker

### 2024 Q4

- [ ] International law comparison
- [ ] Predictive case outcome analysis
- [ ] Legal document drafting assistant
- [ ] Enterprise deployment options

---

## FAQ

### Q: Is LexNova free to use?

**A:** Yes! LexNova is open-source and free to use, modify, and distribute under the MIT License.

### Q: Can I use LexNova for commercial purposes?

**A:** Yes, the MIT License permits commercial use. We recommend consulting a lawyer for your specific use case.

### Q: What legal documents are included?

**A:** Currently, 7 major Indian Acts with 63+ sections. We're continuously adding more documents.

### Q: Can I add my own legal documents?

**A:** Yes! The data ingestion pipeline supports custom documents. See the [Data Ingestion Guide](./docs/data-ingestion/README.md).

### Q: Is the system production-ready?

**A:** Yes, with proper deployment and monitoring. See the [Deployment Guide](./docs/deployment/README.md).

### Q: How accurate are the search results?

**A:** The system uses semantic search with confidence scoring. Always verify critical answers with official legal text.

---

**Last Updated:** July 2026
**Version:** 1.4.1 
**Maintainer:** Swagnik Dey