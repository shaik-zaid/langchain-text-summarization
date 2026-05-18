# LangChain Text Summarization

This project demonstrates different text summarization techniques using **LangChain**, **LCEL (LangChain Expression Language)**, and **Groq LLMs**.

The notebook explores how modern LLM-based summarization systems work internally using:

- Stuff Chain
- Map Reduce Chain
- Refine Chain
- Prompt Templates
- LCEL Pipelines
- PDF Summarization

The project also focuses on understanding how summarization architectures work instead of only using predefined LangChain abstractions.

---

# Features

- Direct LLM-based Summarization
- Prompt Engineering with PromptTemplate
- LCEL-based Pipelines
- Stuff Chain Summarization
- Map Reduce Summarization
- Refine Chain Summarization
- PDF Loading using PyPDFLoader
- Recursive Text Splitting
- Groq LLM Integration
- Modern LangChain Workflows

---

# Tech Stack

- Python
- LangChain
- LangChain Core
- LangChain Community
- LangChain Groq
- LCEL
- Groq API
- PyPDF
- Jupyter Notebook

---

# Project Structure

```text
langchain-text-summarization/
│
├── text_summarization.ipynb
├── README.md
├── requirements.txt
├── .env
├── .gitignore
│
├── data/
│   └── apjspeech.pdf
```

---

# Summarization Architectures

## 1. Stuff Chain

All documents are combined together and sent into the LLM in a single prompt.

Best for:
- small documents
- fast summarization

---

## 2. Map Reduce Chain

Documents are split into chunks:
- each chunk is summarized separately
- summaries are combined into a final summary

Best for:
- large documents
- scalable summarization

---

## 3. Refine Chain

An initial summary is created and continuously refined using additional chunks.

Best for:
- maintaining continuity
- detailed summarization

---

# Concepts Covered

- AI-powered Text Summarization
- LCEL Pipelines
- Prompt Templates
- StrOutputParser
- RecursiveCharacterTextSplitter
- Document Loading
- LLM Orchestration
- Chunking Strategies
- Summarization Workflows
- Modern LangChain Migration

---

# Installation

## Clone Repository

```bash
git clone https://github.com/shaik-zaid/langchain-text-summarization.git
```

---

## Create Virtual Environment

```bash
python -m venv venv
```

Activate virtual environment:

### Windows

```bash
venv\Scripts\activate
```

### Linux/Mac

```bash
source venv/bin/activate
```

---

## Install Dependencies

```bash
pip install -r requirements.txt
```

---

# Environment Variables

Create a `.env` file:

```env
GROQ_API_KEY=your_api_key_here
```

---

# Run Notebook

```bash
jupyter notebook
```

Open:

```text
text_summarization.ipynb
```

---

# What I Learned

Through this project, I explored:

- Modern LangChain LCEL workflows
- Summarization architectures
- Chunk-based document processing
- Prompt engineering
- LLM orchestration pipelines
- PDF summarization systems
- Migration from deprecated LangChain APIs

One of the most important learnings was understanding how modern AI workflows are built internally rather than only relying on high-level abstractions.

---

# Future Improvements

- Streamlit UI for summarization
- YouTube transcript summarization
- Website summarization
- Multi-document summarization
- Vector database integration
- RAG-based summarization

---

# Author

Shaik Zaid

---

# License

This project is for learning and educational purposes.