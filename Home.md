# Generative AI with LangChain

Welcome to the wiki for the Genai_series repository.

This project is a beginner-friendly, hands-on exploration of Generative AI with LangChain. The goal is to help you understand the main building blocks of modern LLM applications and progressively build working examples.

## What you'll learn

- Chat models and prompts
- Prompt templates and chains
- Conversation memory
- Structured outputs
- Ollama and Groq integrations
- Streaming responses
- Agents and tool use
- Embeddings and vector search
- Retrieval-augmented generation (RAG)
- PDF and document-based workflows

## Learning path

1. 00 — Course foundations
2. 01 — Chat models and message prompts
3. 02 — Prompt templates and chains
4. 03 — Conversation history
5. 04 — Structured output
6. 05 — Ollama
7. 06 — Groq
8. 07 — Streaming
9. 08 — Agents and tools
10. 09 — Search agent
11. 10 — Document loaders
12. 11 — Text splitting
13. 12 — Embeddings and vector search
14. 13 — PDF RAG chain
15. 14 — Agentic RAG
16. 15 — Pydantic validation

## Repository structure

- `notebooks/` — core lessons and exercises
- `apps/` — sample Streamlit and terminal apps
- `data/` — example documents for projects
- `requirements.txt` — pinned dependencies

## Quick start

```bash
python3 -m venv .venv
source .venv/bin/activate
python -m pip install --upgrade pip
python -m pip install -r requirements.txt
cp .env.example .env