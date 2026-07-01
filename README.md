# 🔍 RAG Research Agent

An AI-powered Research Agent built with **LangChain**, **LangGraph**, and **Pinecone** that answers questions by retrieving relevant academic papers from ArXiv and searching the web in real time.

---

## 🚀 Features

- 📄 **ArXiv Integration** — Fetches and indexes academic papers automatically
- 🧠 **RAG Pipeline** — Retrieval-Augmented Generation using Pinecone vector database
- 🌐 **Web Search** — Falls back to live web search via SerpAPI when needed
- 🔀 **Semantic Routing** — Intelligently routes queries to the right tool using Semantic Router
- 🤖 **LangGraph Agent** — Multi-step agentic reasoning with tool calling
- 📊 **Structured Reports** — Generates well-formatted research reports with sources

---

## 🛠️ Tech Stack

| Tool | Purpose |
|------|---------|
| LangChain | LLM orchestration framework |
| LangGraph | Agentic graph-based reasoning |
| OpenAI GPT-4o-mini | Language model |
| Pinecone | Vector database for semantic search |
| Semantic Router | Query routing |
| ArXiv API | Academic paper retrieval |
| SerpAPI | Real-time web search |
| Pandas | Data processing |
| pypdf | PDF parsing |

---

## 📁 Project Structure

```
Rag_project/
│
├── files/
│   └── arxiv_dataset.json      # Fetched ArXiv papers
│
├── notebooks/
│   └── rag_agent.ipynb         # Main Jupyter notebook
│
├── .env                        # API keys (not tracked)
├── .gitignore
├── requirements.txt
└── README.md
```

---

## ⚙️ Setup & Installation

### 1. Clone the repository
```bash
git clone https://github.com/chinmayakatyhikbotta/Rag_project.git
cd Rag_project
```

### 2. Install dependencies
```bash
pip install -r requirements.txt
```

### 3. Set up environment variables
Create a `.env` file in the root directory:
```
OPENAI_API_KEY=your_openai_api_key
PINECONE_API_KEY=your_pinecone_api_key
SERPAPI_API_KEY=your_serpapi_api_key
```

### 4. Run the notebook
Open `rag_agent.ipynb` in Jupyter or VS Code and run all cells.

---

## 🔄 How It Works

```
User Query
    ↓
Semantic Router
    ↓
┌─────────────────────────────┐
│  RAG Search (Pinecone)      │  ← searches indexed ArXiv papers
│  Web Search (SerpAPI)       │  ← searches live web results
│  Fetch ArXiv                │  ← fetches specific papers
└─────────────────────────────┘
    ↓
LangGraph Agent (GPT-4o-mini)
    ↓
Structured Research Report
```

---

## 📦 Requirements

See [requirements.txt](requirements.txt) for full list. Key packages:

```
langchain-community==0.4.1
langchain-openai==1.1.11
langgraph==1.1.1
pinecone==8.1.0
semantic-router==0.1.12
pandas==3.0.1
pypdf==6.8.0
serpapi==0.1.5
```

---

## 🔑 API Keys Required

- [OpenAI](https://platform.openai.com/api-keys) — for GPT-4o-mini
- [Pinecone](https://app.pinecone.io) — for vector database
- [SerpAPI](https://serpapi.com/manage-api-key) — for web search

---

## 👤 Author

**Chinmaya Karthik Botta**  
SDET | AI Automation Engineer  
[GitHub](https://github.com/chinmayakatyhikbotta)

---

## 📄 License

This project is for educational and research purposes.
