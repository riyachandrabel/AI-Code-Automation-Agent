TDS Project – Automated GitHub App Generator

An end-to-end FastAPI-based AI agent that automatically generates application code using an LLM, creates and manages GitHub repositories, deploys content via GitHub Pages, and reports results to an external evaluation server. The system is designed for automated task evaluation workflows and hands-free code generation pipelines.

🚀 Overview

This project exposes an API endpoint that accepts a structured task request and performs the following actions automatically:

Uses an LLM (OpenAI API) to generate application code and documentation

Creates or updates a GitHub repository programmatically

Commits generated files (HTML, README, assets, binaries)

Enables GitHub Pages for deployment

Sends task completion metadata to an evaluation server

Handles duplicate request detection safely and idempotently

All long-running operations are executed asynchronously using FastAPI background tasks.

🧠 Key Features

LLM-Driven Code Generation

Generates application code and README files dynamically

Supports attachment decoding and metadata handling

Automated GitHub Operations

Repository creation and updates via GitHub API

File and binary uploads

Automatic MIT license generation

GitHub Pages enablement

FastAPI Backend

Non-blocking request handling

Background task execution

Secure request validation using secrets

Evaluation Server Integration

Notifies external systems on task completion

Duplicate request detection and safe re-notification

Dockerized Deployment

Fully containerized for consistent runtime behavior

🏗️ Project Structure
tds-project-main/
├── app/
│   ├── main.py              # FastAPI entry point
│   ├── llm_generator.py     # LLM-based code & README generation
│   ├── github_utils.py      # GitHub API utilities
│   ├── notify.py            # Evaluation server notifier
│   ├── signature.py         # Request signature validation
│   └── __init__.py
├── test_github.py           # GitHub integration tests
├── requirements.txt         # Python dependencies
├── Dockerfile               # Container configuration
├── LICENSE                  # MIT License
└── README.md                # Project documentation

⚙️ Tech Stack

Backend: FastAPI, Python

AI / LLM: OpenAI API

DevOps: Docker

APIs: GitHub REST API

Async Processing: FastAPI BackgroundTasks

Auth & Security: Environment-based secrets, request signatures

🔐 Environment Variables

Create a .env file with the following variables:

OPENAI_API_KEY=your_openai_api_key
GITHUB_USERNAME=your_github_username
GITHUB_TOKEN=your_github_token
USER_SECRET=shared_secret_for_request_validation

▶️ Running Locally
1. Install dependencies
pip install -r requirements.txt

2. Start the API server
uvicorn app.main:app --host 0.0.0.0 --port 8000

3. Run with Docker (recommended)
docker build -t tds-project .
docker run -p 8000:8000 --env-file .env tds-project

📡 API Behavior (High-Level)

Accepts task metadata and attachments

Validates request signature

Generates code + README using LLM

Pushes content to GitHub

Enables GitHub Pages

Notifies evaluation server with results

Duplicate requests are detected using a deterministic request key and handled safely.

📌 Use Cases

Automated technical assignment evaluation

AI-driven project scaffolding

Code generation pipelines

GitHub workflow automation

LLM-powered developer tooling

📄 License

This project is licensed under the MIT License.
You are free to use, modify, and distribute this software.

✨ Author

Developed as part of a technical automation and AI-driven evaluation workflow.
