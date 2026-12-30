<div align="center">

# Hire Me AI - Resume-Grounded Candidate Chat

**A FastAPI backend that parses a PDF resume into structured data and lets recruiters chat with an AI strictly grounded in the resume**

![Python](https://img.shields.io/badge/Python-3.11%2B-3776AB?style=for-the-badge&logo=python&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-Backend%20API-009688?style=for-the-badge&logo=fastapi&logoColor=white)
![Pydantic](https://img.shields.io/badge/Pydantic-Strict%20Schema-E92063?style=for-the-badge&logo=pydantic&logoColor=white)
![Render](https://img.shields.io/badge/Render-Cloud%20UI-46E3B7?style=for-the-badge&logo=render&logoColor=white)
![Groq](https://img.shields.io/badge/Groq-LLM%20Engine-F55036?style=for-the-badge&logoColor=white)

</div>

---

![Hire Me AI System Architecture](Hire-Me-AI.jpg)

> **Live Deployments:**
> * **Interactive API & Chat UI:** [hiremeai-dn64.onrender.com](https://hiremeai-dn64.onrender.com/)

---

## Verified scope and validation

- **Functional / data scope:** The [backend](backend/main.py) implements three application routes (page, chat, and refresh) for a PDF Resume-grounded candidate chatbot. The corpus varies with the Resume.
- **Automated validation:** 13 pytest tests passed ([GitHub Actions run, 2026-12-18](https://github.com/Shashank17singh/Hire-Me-AI/actions/runs/50376108361), commit `7aa7a59`). No measured statement or branch coverage percentage was verified.
- **Measurement limits:** No labelled answer-quality dataset or measured inference latency was found; grounding does not guarantee factual answers.

## Overview

Hire Me AI turns candidate resumes into an interactive conversational interface for technical recruiters. Instead of manually skimming multi-page documents, hiring teams can ask natural-language questions and receive answers strictly grounded in the candidate's verified skills, experience, and projects.

```
HR: "What frameworks has this candidate worked with?"
AI: "Based on the resume, the candidate has worked with FastAPI, Streamlit,
     and Flask across their internship and project experience."
```

Every response is anchored to the parsed resume, preventing hallucinations and keeping answers verifiable.

---

## Architecture Overview

```mermaid
graph TD
    subgraph "Resume Ingestion"
    A[PDF / Web Resume] -->|pypdf / requests| B(Raw Text)
    B -->|Groq LLM + Pydantic Schema| C[Structured Resume Object]
    end

    subgraph "Chat Endpoint"
    D[HR Question] --> E{System Prompt: Candidate Context}
    C --> E
    E -->|Groq LLM| F[Grounded Answer]
    end

    classDef io fill:#f9f0ff,stroke:#8a2be2,stroke-width:2px,color:#000;
    classDef core fill:#e1f5fe,stroke:#0288d1,stroke-width:2px,color:#000;
    classDef logic fill:#e8f5e9,stroke:#388e3c,stroke-width:2px,color:#000;

    class A,D,F io;
    class B,C core;
    class E logic;
```

---

## Features

| Feature | Description |
| ------- | ----------- |
| **PDF + URL Support** | Extracts raw text from local PDFs or public URLs |
| **Schema-Driven Parsing** | Resume is parsed into a fixed Pydantic schema regardless of section headings or formatting |
| **Candidate AI** | The LLM answers as the candidate - professional, fact-bound, and grounded |
| **Live Portfolio Context** | Downloads and caches context directly from the live portfolio website |
| **Groq-Powered** | Fast structured-JSON inference via Groq models |

---

## Technology Stack

| Component | Technology |
| --------- | ---------- |
| API Framework | FastAPI |
| LLM Inference | Groq |
| Schema Validation | Pydantic |
| Document Extraction | pypdf, python-docx |
| Package & Environment Management | uv |
| Testing | pytest |

---

## Project Structure

```
Hire-Me-AI/
├── backend/
│   ├── main.py          # FastAPI app - resume parsing and /chat endpoint
│   └── my_resume.pdf    # Local candidate resume file
├── tests/
│   ├── conftest.py      # Test configuration
│   └── test_backend.py  # Unit tests for text extraction and chat validation
├── Dockerfile           # Container build specification
├── pyproject.toml       # Project metadata and dependencies
└── README.md
```

---

## Setup and Installation

### Prerequisites

- Python 3.11+
- A [Groq API key](https://console.groq.com/keys)
- [`uv`](https://docs.astral.sh/uv/) installed

### 1. Clone the repository

```bash
git clone https://github.com/Shashank17singh/Hire-Me-AI.git
cd Hire-Me-AI
```

### 2. Install dependencies

```bash
uv sync
```

### 3. Configure environment variables

```bash
cp .env.example .env
# Edit .env and supply your credentials:
# GROQ_API_KEY=your_api_key_here
```

### 4. Provide resume file

Drop your PDF resume into `backend/` or set the `RESUME_URL` / `RESUME_GDRIVE_ID` environment variables.

### 5. Start the server

```bash
uv run uvicorn backend.main:app --reload
```

---

## API Reference

### `GET /`

Serves the interactive chat UI.

### `POST /chat`

Ask a question about the candidate.

**Request body**

```json
{ "question": "What is this candidate's strongest technical skill?" }
```

**Response**

```json
{
  "answer": "Based on the resume, the candidate's strongest technical skill is..."
}
```

---

## Running the Tests

Execute the unit test suite:

```bash
uv run pytest
```

---

## Deployment

The service is packaged as a containerized web application:

```bash
docker build -t hire-me-ai .
docker run -p 8000:8000 -e GROQ_API_KEY=your_key hire-me-ai
```

Live deployment is hosted on Render at [hiremeai-dn64.onrender.com](https://hiremeai-dn64.onrender.com/).

---

## Operational Considerations & Limitations

- **Session Caching**: Extracted candidate profiles are cached in memory for rapid interactive querying; multi-tenant deployments require distributed Redis session stores.
- **PDF Extraction**: Ingestion assumes standard PDF text layers; image-only or scanned resumes require pre-ingestion OCR extraction.

---

## License

This project is licensed under the MIT License. See [LICENSE](LICENSE) for details.
