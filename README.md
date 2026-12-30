# QueryMind AI

**An Intelligent Natural Language to SQL Analytics Platform**

QueryMind AI is a Python-based project that lets users ask questions about a database in everyday language. It uses a large language model (LLM) to interpret a question, identify ambiguity, generate SQL, validate the query, and return an understandable answer.

> Example: Instead of writing SQL manually, a user can ask: “How many customers signed up last month?” If a question is unclear, the system can ask for clarification rather than silently choosing an interpretation.

## Project status

This repository is a customized student project based on an existing open-source Text-to-SQL implementation. The current codebase includes a FastAPI backend and command-line interface. A dedicated web dashboard is a planned extension and is not included in this initial version.

## Main capabilities in the current codebase

- Natural-language question processing through an LLM.
- Clarification flow for ambiguous questions.
- SQL generation and structured model responses.
- SQL validation, including read-query restrictions and table allowlisting.
- Query execution against PostgreSQL using a read-only database role.
- Limited SQL error-repair attempts.
- Configurable LLM provider layer, including hosted and local provider integrations.
- FastAPI endpoints for sessions, questions, and clarification.
- Synthetic sample data and evaluation/test modules.

## Technology stack

| Area | Technologies |
|---|---|
| Language | Python 3.11+ |
| Backend/API | FastAPI, Uvicorn |
| Data validation | Pydantic |
| LLM integration | Configurable provider layer (see `.env.example`) |
| Database | PostgreSQL |
| SQL parsing/validation | SQLGlot |
| Configuration | YAML, environment variables, python-dotenv |
| Local infrastructure | Docker Compose |
| Testing | Pytest |

## Architecture overview

1. The user submits a natural-language question.
2. The clarification layer checks whether the question is clear, ambiguous, or outside the available data scope.
3. If clarification is needed, the API returns options for the user to choose from.
4. The SQL generation layer creates a candidate query.
5. The validator checks the query before execution.
6. The query runs using a restricted read-only PostgreSQL role.
7. The system returns the result together with the SQL and relevant assumptions.

## Repository structure

```text
app/        API, pipeline, clarification, SQL validation, execution, LLM providers
config/     Business glossary and schema documentation
prompts/    Prompt templates used by the pipeline
db/        Database setup, warehouse scripts, and synthetic data seed code
eval/       Evaluation utilities and test datasets
tests/      Unit, API, validation, and integration tests
```

## Setup

### Requirements

- Python 3.11 or newer
- Docker Desktop (for the PostgreSQL service)
- An API key for one configured hosted LLM provider, or a supported local model runtime

### 1. Clone the repository

```bash
git clone https://github.com/YOUR_GITHUB_USERNAME/querymind-ai.git
cd querymind-ai
```

### 2. Create and activate a virtual environment

Windows PowerShell:

```powershell
py -3.11 -m venv .venv
.\.venv\Scripts\Activate.ps1
```

If PowerShell blocks activation, use Command Prompt:

```bat
.venv\Scripts\activate.bat
```

### 3. Install dependencies

```bash
python -m pip install --upgrade pip
pip install -e ".[dev]"
```

### 4. Configure environment variables

Copy `.env.example` to `.env` and fill in the required database passwords and the credentials for your selected LLM provider. Never commit `.env` or API keys to GitHub.

PowerShell:

```powershell
Copy-Item .env.example .env
```

### 5. Start PostgreSQL and load sample data

```bash
docker compose up -d
python -m db.seed
```

### 6. Run the API

```bash
uvicorn app.api:app --reload
```

Open the interactive API documentation at `http://127.0.0.1:8000/docs`.

### 7. Run the command-line interface

```bash
python -m app.cli "How many customers signed up last month?"
```

### 8. Run tests

```bash
pytest
```