# Legal Document Simplifier

A powerful, AI-driven platform designed to simplify complex legal documents, provide actionable recommendations, and offer a context-aware chat interface focused on Indian Law. This system leverages Retrieval-Augmented Generation (RAG), Google Cloud Vertex AI, and a robust microservices architecture.

## 🚀 Key Features

*   **Advanced Document Simplification**: Upload PDFs or images and get concise summaries with key legal points.
*   **Actionable Recommendations**: AI-generated practical advice and next steps based on document content.
*   **Context-Aware Chat**: Interactive chat interface that answers questions using the uploaded document as context.
*   **Enhanced RAG System**:
    *   **Vector Search**: Uses Milvus for high-performance vector similarity search.
    *   **Hybrid Search**: Combines document context with Google Vertex AI Search and DuckDuckGo for comprehensive answers.
    *   **Indian Law Specialization**: Tailored to prioritize Indian legal frameworks and precedents.
*   **Scalable Architecture**: Built on Docker, FastAPI, PostgreSQL, and Redis.

## 🛠 Tech Stack

*   **Backend**: Python, FastAPI, Uvicorn
*   **AI/ML**: Google Cloud Vertex AI (Gemini), Document AI, HuggingFace Transformers, PyTorch
*   **Database**:
    *   **Vector DB**: Milvus (Standalone)
    *   **Relational DB**: PostgreSQL
    *   **Cache**: Redis
*   **Infrastructure**: Docker, Docker Compose
*   **Frontend**: React, Vite, TailwindCSS (Local Development)

## 📋 Prerequisites

*   **Docker Desktop** (with Docker Compose)
*   **Git**
*   **Google Cloud Platform (GCP) Account** with the following APIs enabled:
    *   Vertex AI API
    *   Document AI API
    *   Discovery Engine API (for Web Search)
*   **GCP Service Account Credentials** (JSON file)

## 🏗 Installation & Setup

### 1. Clone the Repository
```bash
git clone <repository-url>
cd LegalDocumentSimplifier
```

### 2. Configure Credentials
Place your Google Cloud Service Account JSON key in the `config/credentials/` directory.
Update the `.env` file (or create one from `.env.example`) to point to your credentials file:
```env
GOOGLE_APPLICATION_CREDENTIALS=/app/credentials/your-key-file.json
```

### 3. Environment Configuration
Copy `.env.example` to `.env` and populate the required fields, specifically:
*   `GOOGLE_API_KEY`: Your GCP API Key.
*   `VERTEX_SEARCH_ENGINE_ID`: Your Vertex AI Search App ID.
*   `VERTEX_SEARCH_PROJECT_ID`: Your GCP Project ID.

### 4. Start the Backend Services
Use the provided Makefile for easy management:
```bash
make up
```
*This command starts the Backend API, Database, Redis, Milvus, and MinIO.*

### 5. Start the Frontend (Local Development)
Ensure you have Node.js installed, then run:
```bash
npm install
npm run dev
```
The frontend will typically run at `http://localhost:5173` (or similar) and connect to the backend at `http://localhost:8000`.

## 🖥 Usage

### Backend API
Once the services are up, the FastAPI documentation (Swagger UI) is available at:
*   **URL**: `http://localhost:8000/docs`

### Milvus Management (Attu)
You can manage and inspect your vector embeddings using Attu:
*   **URL**: `http://localhost:8001` (Port mapped in docker-compose)

### Docker Commands (Makefile)
*   `make build`: Rebuild Docker images.
*   `make up`: Start all backend services in detached mode.
*   `make down`: Stop all services.
*   `make logs`: View real-time logs from containers.
*   `make shell`: Open a bash shell inside the `legal-simplifier` container.
*   `make clean`: Stop services and prune Docker system (use with caution).

## 📂 Project Structure

```
LegalDocumentSimplifier/
├── src/
│   └── legal-document-simplifier/
│       ├── src/
│       │   ├── backend/        # FastAPI Application Code
│       │   │   ├── main.py     # Entry point
│       │   │   ├── routers/    # API endpoints
│       │   │   ├── services/   # Business logic (AI, RAG, Parsing)
│       │   │   └── models/     # Database models
│       │   └── frontend/       # Legacy/Dockerized frontend assets
├── config/                     # Configuration and credentials
├── docker-compose.yml          # Container orchestration services
├── Dockerfile                  # API Container definition
├── Makefile                    # Shortcut commands
├── package.json                # React Frontend Dependencies
└── requirements.txt            # Python Backend Dependencies
```

## ⚠️ Current Status & Notes
*   **Frontend**: The project currently uses a local Vite/React setup (via `package.json` at root) for the best development experience, although `docker-compose` contains profiles for a containerized frontend (`frontend-dev`).
*   **Authentication**: Basic API Key authentication is configured (`API_KEY` in `.env`).
*   **Search**: Ensure your GCP Vertex AI Search data stores are properly indexed for the web search features to work effectively.