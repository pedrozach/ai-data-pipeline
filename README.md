# ai-data-pipeline

A showcase of Data Engineering and AI skills — an end-to-end pipeline that ingests data from multiple sources, transforms and stores it, and serves it to an LLM agent via a Model Context Protocol (MCP) server for personalized, context-aware responses.

---

## Table of Contents

- [Overview](#overview)
- [Features](#features)
- [Architecture](#architecture)
- [Project Structure](#project-structure)
- [Installation & Setup](#installation--setup)
- [Configuration](#configuration)
- [Usage](#usage)
- [Contributing](#contributing)

---

## Overview

`ai-data-pipeline` demonstrates a production-style data and AI stack built around three pillars:

1. **Data Engineering** — Reliable ingestion from heterogeneous sources, transformation into clean structured formats, and storage in a queryable layer.
2. **LLM Agent** — An AI agent that reasons over the stored data to produce personalized, grounded responses.
3. **MCP Server** — A [Model Context Protocol](https://modelcontextprotocol.io) server that exposes the pipeline's data and tools to any MCP-compatible client (e.g., Claude Desktop, Claude Code).

The project is designed to be modular: each layer can be developed, tested, and replaced independently.

---

## Features

- **Multi-source ingestion** — Pull data from APIs, files, databases, or streaming sources through a unified ingestion interface.
- **Transformation layer** — Clean, normalize, and enrich raw data before it reaches storage.
- **Structured storage** — Persist processed records in a queryable store optimized for LLM retrieval patterns.
- **LLM agent** — An agent powered by Claude that answers questions with full access to the pipeline's data context.
- **MCP server** — Exposes pipeline data and tools via the Model Context Protocol so any MCP client can connect and interact with your data.
- **Personalization** — The agent tailors responses based on user context stored and maintained by the pipeline.

---

## Architecture

```
┌─────────────────────────────────────────────────────────────────┐
│                        Data Sources                             │
│           APIs  ·  Files  ·  Databases  ·  Streams              │
└────────────────────────────┬────────────────────────────────────┘
                             │
                             ▼
┌─────────────────────────────────────────────────────────────────┐
│                      Ingestion Layer                            │
│        Source connectors → raw data → staging area              │
└────────────────────────────┬────────────────────────────────────┘
                             │
                             ▼
┌─────────────────────────────────────────────────────────────────┐
│                    Transformation Layer                         │
│        Cleaning · Normalization · Enrichment · Validation       │
└────────────────────────────┬────────────────────────────────────┘
                             │
                             ▼
┌─────────────────────────────────────────────────────────────────┐
│                        Storage Layer                            │
│       Structured store optimized for LLM retrieval patterns     │
└──────────────┬──────────────────────────────┬───────────────────┘
               │                              │
               ▼                              ▼
┌──────────────────────────┐   ┌─────────────────────────────────┐
│       LLM Agent          │   │          MCP Server             │
│  Claude · tool calls ·   │   │  Exposes data & tools via MCP   │
│  grounded responses      │   │  to Claude Desktop / Claude Code │
└──────────────────────────┘   └─────────────────────────────────┘
```

### Key Design Decisions

| Concern | Approach |
|---|---|
| Source abstraction | Each source is a self-contained connector with a common interface |
| Data quality | Validation runs at the ingestion boundary and again post-transform |
| Agent grounding | Agent queries storage directly — no hallucinated facts |
| Protocol | MCP keeps the AI integration decoupled from the pipeline internals |

---

## Project Structure

```
ai-data-pipeline/
├── ingestion/          # Source connectors and ingestion runners
├── transformation/     # Transform and enrichment logic
├── storage/            # Storage adapters and schema definitions
├── agent/              # LLM agent implementation
├── mcp_server/         # MCP server exposing data and tools
├── config/             # Environment and pipeline configuration
├── tests/              # Unit and integration tests
└── README.md
```

---

## Installation & Setup

### Prerequisites

- Python 3.11+
- A valid [Anthropic API key](https://console.anthropic.com/)

### Steps

```bash
# 1. Clone the repository
git clone https://github.com/<your-org>/ai-data-pipeline.git
cd ai-data-pipeline

# 2. Create and activate a virtual environment
python -m venv .venv
source .venv/bin/activate        # Windows: .venv\Scripts\activate

# 3. Install dependencies
pip install -r requirements.txt

# 4. Copy and fill in environment variables
cp .env.example .env
# Edit .env with your API keys and configuration (see Configuration below)
```

---

## Configuration

All runtime configuration is driven by environment variables. Copy `.env.example` to `.env` and set the following:

| Variable | Required | Description |
|---|---|---|
| `ANTHROPIC_API_KEY` | Yes | Your Anthropic API key |
| `DATABASE_URL` | Yes | Connection string for the storage layer |
| `SOURCE_*` | Varies | Credentials/endpoints for each data source connector |
| `MCP_SERVER_PORT` | No | Port for the MCP server (default: `8000`) |
| `LOG_LEVEL` | No | Logging verbosity: `DEBUG`, `INFO`, `WARNING` (default: `INFO`) |

---

## Usage

### Running the full pipeline

```bash
python -m pipeline run
```

This triggers ingestion → transformation → storage in sequence.

### Starting the MCP server

```bash
python -m mcp_server
```

Once running, add it to your MCP client. Example `claude_desktop_config.json` entry:

```json
{
  "mcpServers": {
    "ai-data-pipeline": {
      "command": "python",
      "args": ["-m", "mcp_server"],
      "env": {
        "DATABASE_URL": "..."
      }
    }
  }
}
```

### Querying the agent directly

```bash
python -m agent query "What are the top trends from last week's data?"
```

### Running tests

```bash
pytest tests/
```

---

## Contributing

Contributions are welcome. Please follow these steps:

1. Fork the repository and create a feature branch (`git checkout -b feat/my-feature`).
2. Make your changes with clear, focused commits.
3. Add or update tests to cover your changes.
4. Ensure the test suite passes (`pytest tests/`).
5. Open a pull request against `main` with a clear description of what you changed and why.

For larger changes, open an issue first to discuss the approach before writing code.

---

## License

MIT
