# HR RAG POC

A notebook-based Retrieval-Augmented Generation proof of concept developed during a data analyst internship (November–December 2026). It extracts resume information and retrieves job-related evidence for human review, not automated hiring decisions.

## Features
- PDF and TXT resume ingestion and chunking
- Candidate-specific indexing and cosine similarity retrieval
- Structured candidate profile extraction and job-description evidence reports
- Interactive notebook upload widget
- Five-stage LangGraph workflow and optional LangSmith tracing

## Architecture

```mermaid
flowchart TD
 A[Load resume] --> B[Index resume in ChromaDB]
 B --> C[Extract profile]
 C --> D[Retrieve job evidence]
 D --> E[Generate report]
```

## Technology stack
Python, Ollama (qwen2.5:0.5b), Sentence Transformers (all-MiniLM-L6-v2, 384 dimensions), ChromaDB, LangChain, LangGraph, LangSmith, pypdf and ipywidgets.

## Notebook and setup
- [Implementation notebook](hr-rag-poc-final.ipynb)
- [Kaggle demonstration](https://www.kaggle.com/code/rabia2003/hr-rag-poc-final)

The notebook records the original learning and implementation process. Kaggle with internet enabled and a GPU accelerator is the original execution environment. Open or import the notebook there, install dependencies using the relevant setup cells, start Ollama and pull `qwen2.5:0.5b`. Run the relevant implementation sections in order, using the latest versions of repeated function definitions. Some historical troubleshooting cells are not intended to be run again. Use fictional resumes only.

For an alternative Python environment, `pip install -r requirements.txt` provides the main dependencies; install Ollama separately and run `ollama pull qwen2.5:0.5b`. Kaggle-specific paths, secret handling and installation cells require adaptation outside Kaggle. Dependency versions are not locked and a clean end-to-end run has not been verified.

LangSmith tracing is optional. In Kaggle, attach your own `LANGSMITH_API_KEY` secret if testing tracing; otherwise skip the tracing configuration, authentication and trace-specific cells. The `.env.example` file documents variable names; the notebook does not automatically load it.

## Validation and limitations
The project includes functional checks for retrieval and workflow behavior. These are not a benchmark of extraction accuracy. Resume layouts vary, scanned PDFs are not supported, and lightweight models can produce incomplete or inaccurate results. Human verification is required. The approved fictional backup contains 11 records; the historical notebook conclusion referring to 22 exported records is outdated. No database dump is required for this repository.

## Future improvements
Improve extraction robustness, add OCR, simplify setup and evaluate against a larger synthetic test set.
