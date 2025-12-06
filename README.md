# PDF RAG Chatbot (Node.js + ChromaDB + Gemini)

This project is a simple web-based **PDF Question-Answering Chatbot** built using:

- Node.js + Express
- pdf-parse (for PDF text extraction)
- ChromaDB (vector database) running in Docker
- DefaultEmbeddingFunction (Chroma Core) for embeddings
- Google Gemini 2.5 Flash API for answer generation
- Vanilla HTML/CSS/JavaScript frontend

The system lets a user upload a PDF, stores its content as vector embeddings, and then answers natural-language questions based on that PDF using Retrieval-Augmented Generation (RAG).

---

## 🔧 Features

- Upload a PDF file from the browser
- Extract & clean text from the PDF
- Chunk text with overlap & deduplication
- Store embeddings + metadata in ChromaDB (running locally via Docker)
- Ask questions in a chat UI
- Get answers powered by Google Gemini using the most relevant PDF chunks

---

## 🧰 Tech Stack

- **Backend:** Node.js, Express
- **Frontend:** HTML, CSS, Vanilla JS
- **PDF Parsing:** pdf-parse
- **Vector Store:** ChromaDB (Docker container)
- **Embeddings:** @chroma-core/default-embed
- **LLM:** Google Gemini 2.5 Flash (via REST API)
- **Other:** Multer (file upload), CORS, dotenv

---

## ✅ Prerequisites

Before running this project, you need:

1. **Node.js** (v18+ recommended)
2. **npm**
3. **Docker** installed and running
4. A **Google Gemini API key** from [Google AI Studio](https://ai.google.com/)

---

## 📦 Installation

Clone this repo and install dependencies:

```bash
git clone https://github.com/<your-username>/<your-repo-name>.git
cd <your-repo-name>

# Install Node dependencies
npm install
