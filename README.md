# Agentic Research Assistant

A Python-based multi-agent AI application that automates research using LangGraph and Large Language Models (LLMs). It collects information from multiple sources, evaluates findings, and generates structured research reports.

## Features

- Multi-agent workflow using LangGraph
- Automated research planning
- Parallel web and academic paper research
- Source credibility evaluation
- PDF document processing
- AI-generated reports with references
- Research history and follow-up questions
- Interactive Streamlit dashboard
- Markdown and PDF report export

## Technologies Used

- **Python** — Core application development
- **LangGraph** — Multi-agent orchestration
- **LLMs** — Research planning, evaluation, and report generation
- **Agentic AI** — Coordinated agent workflows
- **Tool Integration** — Web search, academic search, and PDF processing
- **Streamlit** — Interactive user interface
- **Ollama** — Local language models
- **Git & GitHub** — Version control

## Agent Workflow

The application uses five specialized agents.

1. **Planner** — Breaks the research query into sub-questions.
2. **Researcher** — Collects information from multiple sources.
3. **Critic** — Evaluates source relevance and research completeness.
4. **Reflector** — Decides whether additional research is needed.
5. **Writer** — Generates the final research report.

```text
User Query
    ↓
Planner
    ↓
Researcher ←─────┐
    ↓            │
Critic           │
    ↓            │
Reflector ───────┘
    ↓
Writer
    ↓
Final Report
```

## Project Structure

```text
├── app.py
├── graph.py
├── state.py
├── config.py
├── llm.py
├── memory.py
├── agents/
│   ├── planner.py
│   ├── researcher.py
│   ├── critic.py
│   ├── reflector.py
│   └── writer.py
├── tools/
│   ├── search.py
│   ├── arxiv.py
│   ├── pdf_loader.py
│   └── credibility.py
└── pyproject.toml
```

## Installation

Requirements

- Python 3.11+
- uv
- Ollama
- OpenAI or Agnes API key

Install dependencies

```bash
uv sync
```

Download a local model

```bash
ollama pull llama3.1:8b
```

Copy `.env.example` to `.env` and configure your API key.

Run the application

```bash
uv run streamlit run app.py
```

## Usage

1. Open the Streamlit application.
2. Enter a research question.
3. Select the research depth.
4. Start the research workflow.
5. Review sources and generated findings.
6. Export the final report or ask a follow-up question.

## Learning Outcomes

- Building multi-agent AI applications
- Implementing LangGraph workflows
- Integrating LLMs with external tools
- Managing agent state and research history
- Developing interactive Python applications
