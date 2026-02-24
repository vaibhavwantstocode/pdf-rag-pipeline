# 📄 Production-Grade RAG Pipeline

A fully async, event-driven **Retrieval-Augmented Generation (RAG)** system that lets you upload PDFs and ask natural-language questions — answered by GPT-4o-mini using only context from your documents.

## ✨ Features
- 📥 **PDF Upload & Chunking** — Automatically parses and splits PDFs using LlamaIndex's `SentenceSplitter`
- 🧠 **OpenAI Embeddings** — Generates high-quality 3072-dim vectors with `text-embedding-3-large`
- 🗄️ **Qdrant Vector DB** — Cosine similarity search over stored document chunks
- ⚙️ **Inngest Event Orchestration** — Durable, observable async workflows with throttling & rate limiting
- 🖥️ **Streamlit UI** — Simple interface for PDF upload and Q&A
- 🚀 **FastAPI Backend** — Clean REST API with Inngest integration

## 🏗️ Architecture

```
User → Streamlit UI
         ↓ (event: rag/ingest_pdf)
      Inngest Workflow
         ↓
      LlamaIndex PDF Parse → Chunk → OpenAI Embed → Qdrant Upsert

User → Streamlit UI (Question)
         ↓ (event: rag/query_pdf_ai)
      Inngest Workflow
         ↓
      OpenAI Embed Question → Qdrant Search → GPT-4o-mini → Answer + Sources
```

## 🛠️ Tech Stack
| Layer | Technology |
|---|---|
| LLM | OpenAI GPT-4o-mini |
| Embeddings | OpenAI text-embedding-3-large (3072-dim) |
| Vector DB | Qdrant |
| Orchestration | Inngest |
| PDF Parsing | LlamaIndex |
| Backend | FastAPI + Uvicorn |
| Frontend | Streamlit |
| Types | Pydantic v2 |
| Package Manager | UV |

## 🚀 Getting Started

### Prerequisites
- Python 3.13+
- Qdrant running locally (`docker run -p 6333:6333 qdrant/qdrant`)
- Inngest Dev Server running (`npx inngest-cli@latest dev`)
- OpenAI API Key

### Setup
```bash
# Install dependencies
uv sync

# Set environment variables
cp .env.example .env
# Add your OPENAI_API_KEY to .env

# Start FastAPI backend
uvicorn main:app --reload

# Start Streamlit UI (in another terminal)
streamlit run streamlit_app.py
```

## 📁 Project Structure
```
├── main.py           # FastAPI app + Inngest functions (ingest & query)
├── streamlit_app.py  # Streamlit UI for upload and Q&A
├── vector_db.py      # Qdrant wrapper (upsert + search)
├── data_loader.py    # PDF parsing, chunking, and embedding
├── custom_types.py   # Pydantic models for type safety
└── pyproject.toml    # Dependencies (managed with UV)
```