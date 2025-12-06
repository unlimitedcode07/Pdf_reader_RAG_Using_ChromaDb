## Preview
![PDF RAG Chatbot Preview](./assets/preview.png?raw=true)

# PDF RAG Chatbot (Node.js + ChromaDB + Gemini)

A simple web-based **PDF Question-Answering Chatbot**.  
You upload a PDF, the app stores its content as vector embeddings using **ChromaDB**, and then you can ask natural-language questions. Answers are generated using **Google Gemini** with a Retrieval-Augmented Generation (RAG) flow.

---

## 🧾 About the Project

This project turns a static PDF into an interactive chatbot:

- The backend extracts text from the PDF, cleans it, and splits it into chunks.
- Each chunk is converted into an embedding and stored in **ChromaDB** (running in Docker).
- When you ask a question, the system searches the most relevant chunks and sends them, along with your question, to **Google Gemini 2.5 Flash**.
- Gemini then generates a natural-language answer based on the PDF content.

This repo is meant as a **learning + demo project** for RAG, vector stores, and LLM integration using Node.js.

---

## 🔧 Features

- Upload a PDF from the browser
- Extract & clean text using `pdf-parse`
- Chunk text with overlap + duplicate-avoid logic
- Store chunks + embeddings in **ChromaDB**
- Ask questions in a simple chat UI
- Answers powered by **Google Gemini**, grounded in the PDF

---

## 🧰 Tech Stack

- **Backend:** Node.js, Express
- **Frontend:** HTML, CSS, Vanilla JavaScript
- **PDF Parsing:** pdf-parse
- **Vector Store:** ChromaDB (Docker container)
- **Embeddings:** `@chroma-core/default-embed`
- **LLM:** Google Gemini 2.5 Flash (REST API)
- **Other:** Multer (file upload), dotenv

---

## ✅ Prerequisites

You need:

1. **Node.js** (v18+ recommended)  
2. **npm**  
3. **Docker** installed and running  
4. A **Google Gemini API key** from [Google AI Studio](https://ai.google.com/)

---

## 📦 Installation & Setup

### 1️⃣ Clone the repository

```bash
git clone https://github.com/unlimitedcode07/Pdf_reader_RAG_Using_ChromaDb.git
cd Pdf_reader_RAG_Using_ChromaDb

2️⃣ Install dependencies
```bash
npm install

3️⃣ Configure environment variables
```bash
GOOGLE_API_KEY=YOUR_REAL_GOOGLE_API_KEY
PORT=3000

🐳 Start ChromaDB (Docker)

Open a new terminal window in the project folder:

Linux / macOS / Windows PowerShell (relative path)
```bash
mkdir -p chroma-data
docker run -p 8000:8000 -v ./chroma-data:/data chromadb/chroma

Windows (absolute path)
```bash
docker run -p 8000:8000 -v D:/s1/chroma-data:/data chromadb/chroma


ChromaDB now runs at:
```bash
👉 http://localhost:8000



### 🚀 Run the Backend Server

Go back to your first terminal:

npm start