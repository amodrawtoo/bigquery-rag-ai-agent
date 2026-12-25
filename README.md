# BigQuery Retrieval-Augmented Generation (RAG) AI Agent

A containerized Retrieval-Augmented Generation (RAG) AI Agent built and deployed on **Google Cloud Run** as part of the **Google Skills Arcade Build-a-thon (Researcher Path)**.

## Overview
This agent answers user queries by performing semantic vector search over a structured knowledge base in **Google BigQuery** using **Vertex AI** embeddings, and generating grounded, context-aware responses via the **Google Gen AI SDK**.

## Architecture & Workflow
1. **User Query:** A user submits a question through the Flask web interface.
2. **Vector Embedding:** The query is converted into an embedding using Vertex AI.
3. **Semantic Retrieval:** BigQuery executes a vector similarity search against the `arcade_knowledge.badge_embeddings` table to retrieve the most relevant records.
4. **Grounded Generation:** Gemini synthesizes a clear, accurate response grounded strictly in the retrieved BigQuery context.

## Tech Stack
- **Language & Backend:** Python, Flask, Gunicorn, Pydantic
- **AI & Embeddings:** Google Gen AI SDK (`google-genai`), Vertex AI
- **Data & Vector Store:** Google BigQuery (`google-cloud-bigquery`)
- **Deployment & Infrastructure:** Docker, Google Cloud Run, Google Cloud Build

## Repository Structure
- `main.py` — Flask web application, BigQuery vector search logic, and Gemini response generation.
- `Dockerfile` — Container configuration for deploying the service on Cloud Run.
- `requirements.txt` — Python dependencies.
- `.gitignore` — Excludes local verification tokens and environment secrets.

## Credentials & Badges
- **Google Developer Profile:** [View Public Profile & GEAR Badges](https://me.developers.google.com/u/112039942886164926935)
