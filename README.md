# Agentic-AI-powered-research-paper-intelligence-system
# 📚 Agentic AI-Powered Research Paper Intelligence System

An intelligent research assistant built using **Agentic AI**, **LangChain**, **Sentence Transformers**, **FAISS**, **BART**, and **Llama 3** that helps researchers discover, understand, and analyze research papers through semantic search and AI-powered summarization.

---

## 🚀 Project Overview

Finding relevant research papers from thousands of publications is time-consuming. Traditional keyword search often misses semantically similar papers.

This project solves that problem by combining **vector embeddings**, **semantic retrieval**, **large language models**, and **AI agents** to create an intelligent research paper assistant capable of:

- Semantic paper search
- AI-generated summaries
- Keyword extraction
- Intelligent tool selection using an Agent
- Fast similarity search with FAISS

---

# ✨ Features

### 🔍 Semantic Search

Searches papers based on meaning instead of exact keywords using Sentence Transformers.

---

### ⚡ FAISS Vector Database

Stores vector embeddings for lightning-fast nearest-neighbor search.

---

### 🤖 AI Summarization

Summarizes retrieved papers using Facebook's BART Large CNN model.

---

### 🧠 Keyword Extraction

Extracts important concepts using KeyBERT.

---

### 🤝 Agentic AI Workflow

Uses LangChain Agents together with Llama 3 (Groq API) to decide which tool to invoke for answering user queries.

---

## 🏗️ System Architecture

```
Research Papers Dataset
        │
        ▼
Preprocessing
        │
        ▼
Sentence Transformer
(all-MiniLM-L6-v2)
        │
        ▼
Vector Embeddings
        │
        ▼
FAISS Index
        │
        ▼
User Query
        │
        ▼
Semantic Retrieval
        │
        ▼
BART Summarization
        │
        ▼
Keyword Extraction
        │
        ▼
LangChain Agent
        │
        ▼
Final Intelligent Response
```

---

# 🛠 Tech Stack

| Technology | Purpose |
|------------|---------|
| Python | Programming |
| Hugging Face Datasets | Dataset Loading |
| Sentence Transformers | Embeddings |
| FAISS | Vector Search |
| Transformers | NLP Models |
| Facebook BART | Summarization |
| KeyBERT | Keyword Extraction |
| LangChain | Agent Framework |
| Groq API | Llama 3 Inference |
| Google Colab | Development |

---

# 📂 Dataset

Dataset Used:

**ML-ArXiv Papers Dataset**

Contains thousands of Machine Learning research papers including:

- Title
- Abstract

---

# ⚙️ Workflow

1. Load research paper dataset.
2. Preprocess title and abstract.
3. Generate embeddings using Sentence Transformers.
4. Store embeddings in FAISS.
5. Retrieve most similar papers.
6. Generate summaries using BART.
7. Extract important keywords.
8. Use LangChain Agent with Llama 3 to orchestrate tool usage.
9. Return an intelligent response.

---

# 📈 Key Highlights

- Semantic Search instead of keyword matching
- Vector Database using FAISS
- AI-powered summarization
- Keyword extraction
- Agentic AI architecture
- Modular tool-based workflow
- Scalable design

---

# 📷 Sample Queries

```
Graph Neural Networks

Large Language Models

Reinforcement Learning

Computer Vision

Explain Transformer Architecture
```

---

# 🔮 Future Improvements

- PDF upload support
- Multi-document comparison
- Citation generation
- Streamlit/Web application
- Research paper recommendation engine
- Multi-agent workflow
- RAG with external databases
- Memory-enabled conversational assistant

---

# 👨‍💻 Author

**Manan Singhal**

If you found this project useful, consider giving it a ⭐.
