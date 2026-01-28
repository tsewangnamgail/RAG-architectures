## Mastering RAG, Agentic AI & Multimodal RAG
This repository contains a structured curriculum and code examples for building advanced Retrieval-Augmented Generation (RAG) systems. The project covers the full spectrum from basic document ingestion to sophisticated Multimodal and Agentic RAG workflows.

## 🚀 Project Overview
The project is organized into four core modules:

1.  **Rag Fundamentals**: Master document loaders, text splitters, and the LangChain ecosystem.
2.  **Vector Databases**: Implementation and management of high-performance vector stores using ChromaDB and Typesense.
3.  **Multimodal RAG**: Building systems that can reason across both text and visual data (images/charts) within documents.
4.  **Agentic RAG**: Developing intelligent agents that use reasoning loops and tools to provide context-aware, accurate answers.

# 📂 Repository Structure
```text
.
├── AgenticRag/             # Advanced notebooks on Agentic RAG workflows
├── MultimodelRag/          # Multimodal RAG with CLIP and Vision LLMs
├── Rag/                    # Core RAG components (LangChain, PDF loaders)
├── Typesense/              # Integration with Typesense Vector Search
├── data/
│   ├── pdf/                # Source research papers and sample documents
│   ├── text_files/         # Raw text data for testing
│   └── vector_store/       # Persistent ChromaDB and HNSW index files
├── books.jsonl             # Sample structured data
├── pyproject.toml          # Project metadata and dependencies
└── uv.lock                 # Lockfile for reproducible environments
```

# 🛠️ Getting Started
### Prerequisites
This project uses `uv` for extremely fast Python package management. If you don't have it installed, run:

```bash
curl -LsSf https://astral.sh/uv/install.sh | sh
```

### Installation
1.  **Clone the repository:**
    ```bash
    git clone https://github.com/tsewangnamgail/RAG-architectures.git
    cd rag
    ```

2.  **Create a virtual environment and install dependencies:**
    ```bash
    uv sync
    ```

3.  **Activate the environment:**
    ```bash
    source .venv/bin/activate
    ```

# 📖 Learning Path
1.  **Document Processing**: Start in `Rag/pdf_loader.ipynb` to learn how to ingest and chunk complex PDFs.
2.  **Vector Storage**: Explore `Typesense/typesense.ipynb` to see how high-performance search engines handle embeddings.
3.  **Multimodal Reasoning**: Dive into `MultimodelRag/multimodel.ipynb` to handle images, charts, and text using unified CLIP embeddings.
4.  **Agentic Workflows**: Move to `AgenticRag/1agenticrag.ipynb` to build agents that interact with your data dynamically using reasoning loops (ReAct pattern).

# 🖼️ Multimodal RAG Features
The Multimodal RAG implementation in this repository features:
- **Unified Embedding Space**: Uses OpenAI's **CLIP** model to embed both text and images into the same vector space, allowing for cross-modal retrieval.
- **Intelligent Extraction**: Leverages **PyMuPDF (fitz)** to extract text and embedded images/charts from PDF documents.
- **Vision-Language Integration**: Passes retrieved images and relevant text context to Vision LLMs (like GPT-4V or Groq LLaVA) for comprehensive reasoning.
- **Context-Aware Retrieval**: Returns the most relevant visual and textual chunks based on the user's query.

# 🙏 Credits & Acknowledgments
This course structure and curriculum are based on the excellent teaching from Krish Naik.

**Playlist**: [Generative AI Masterclass - LangChain & RAG](https://www.youtube.com/playlist?list=PLZoTAELRMXVORE4Vat7H6mXfO-vVshTTo)

# 📝 License
This project is for educational purposes. Please refer to the original source provided in the credits for specific licensing regarding the course materials and data.
