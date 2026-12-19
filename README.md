# AI Deep Research Orchestrator

[![Python](https://img.shields.io/badge/Python-3.12+-3776AB?logo=python&logoColor=white)](https://www.python.org/)
[![FastAPI](https://img.shields.io/badge/FastAPI-0.162+-009688?logo=fastapi&logoColor=white)](https://fastapi.tiangolo.com/)
[![LangGraph](https://img.shields.io/badge/LangGraph-Orchestration-1C3C3C)](https://langchain-ai.github.io/langgraph/)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)

An experimental Python project for orchestrating AI-powered deep research workflows. It combines LangGraph, LangChain, Google Generative AI, FastAPI, SQLAlchemy, and PostgreSQL to build a multi-agent research pipeline.

> **Project status:** The repository is under active development. Core modules are being established, and the public API and command-line interface may change.

## Overview

The planned workflow divides a research task into focused steps and processes them through specialized agents:

1. **Planner Agent** breaks an original question into ordered research steps.
2. **Researcher Agent** investigates each step and creates a concise finding.
3. **Evaluator Agent** checks whether a finding is relevant before the workflow continues.
4. **Orchestrator** coordinates agent execution and accumulates the final findings.

The project is intended to support extensible, structured, and observable AI research flows.

## Features

- LangGraph-based multi-agent workflow orchestration
- Structured AI responses with Pydantic models
- Google Gemini integration through LangChain
- Async workflow execution
- PostgreSQL support with SQLAlchemy and asyncpg
- Environment-based configuration
- Extensible base project structure

## Technology Stack

| Area | Technology |
| --- | --- |
| Language | Python 3.12+ |
| AI Orchestration | LangGraph, LangChain |
| AI Provider | Google Gemini (`langchain-google-genai`) |
| Web Framework | FastAPI |
| Database | PostgreSQL, SQLAlchemy, asyncpg |
| Migrations | Alembic |
| Validation | Pydantic and Pydantic Settings |
| Package Management | uv |
| Authentication Utilities | pwdlib with Argon2 |

## Repository Structure

```text
.
├── src/
│   └── ai_deep_research_orchestrator/
│       ├── ai/
│       │   ├── core/
│       │   │   ├── llm.py          # Gemini model initialization
│       │   │   └── state.py        # Shared workflow state
│       │   └── workflow/
│       │       └── workflow.py     # Planner, researcher, and evaluator graph
│       ├── auth/
│       │   └── model/
│       │       └── user_model.py   # SQLAlchemy user model
│       ├── core/
│       │   ├── config.py           # Environment configuration
│       │   └── db.py               # Async database setup
│       └── __init__.py
├── pyproject.toml
├── requirements.txt
├── uv.lock
└── LICENSE
```

## Requirements

- Python 3.12 or newer
- [uv](https://docs.astral.sh/uv/) package manager
- A Google Gemini API key
- PostgreSQL, or a compatible async SQLAlchemy database URL

## Installation

Clone the repository:

```bash
git clone https://github.com/pushphans/AI-Deep-Research-Orchestrator.git
cd AI-Deep-Research-Orchestrator
```

Install the dependencies:

```bash
uv sync
```

Alternatively, use a virtual environment and `pip`:

```bash
python -m venv .venv
source .venv/bin/activate
python -m pip install --upgrade pip
python -m pip install -r requirements.txt
```

On Windows, activate the virtual environment with:

```powershell
.venv\Scripts\Activate.ps1
```

## Configuration

Create a `.env` file in the project root:

```dotenv
# PostgreSQL
DATABASE_URL=postgresql+asyncpg://postgres:password@localhost:5432/research

# JWT / authentication settings
ACCESS_TOKEN_SECRET_KEY=replace-with-a-long-random-secret
ACCESS_TOKEN_EXPIRY_IN_MINUTES=30
REFRESH_TOKEN_EXPIRY_IN_DAYS=7
ACCESS_TOKEN_ALGORITH=HS256

# Google Generative AI
GOOGLE_API_KEY=your-google-api-key
```

All settings are case-sensitive and loaded in `core/config.py`.

> Keep `.env` files private. Never commit API keys, database passwords, or token secrets.

## Running the Project

The package currently has no stable application entry point. The workflow module contains the core LangGraph prototype and is under active development.

To work with the workflow source directly:

```bash
uv run python src/ai_deep_research_orchestrator/ai/workflow/workflow.py
```

The module currently demonstrates a research query at startup and compiles the graph asynchronously.

## Development

Install dependencies:

```bash
uv sync --dev
```

Run the package entry point:

```bash
uv run ai-deep-research-orchestrator
```

At present, this entry point prints a placeholder message.

## Roadmap

- Add a stable FastAPI application and API routes
- Expose the workflow through a chat or research endpoint
- Improve agent state and error handling
- Add web/tool-based retrieval sources
- Support configurable AI models and providers
- Add database migrations and authentication
- Add citations and source tracking
- Add unit and integration tests
- Provide Docker and deployment configuration
- Add CLI commands for running research tasks

## Contributing

Contributions are welcome. Before submitting a change:

1. Fork the repository.
2. Create a focused feature branch.
3. Add or update tests for behavioral changes.
4. Run the relevant checks locally.
5. Open a pull request with a clear summary and testing details.

Please keep changes modular and avoid committing credentials or environment files.

## Security

If you discover a security vulnerability, do not disclose it publicly in an issue. Report it privately to the repository maintainer through GitHub.

## License

This project is licensed under the [MIT License](LICENSE).

## Author

Maintained by [Pushp Hans](https://github.com/pushphans).
