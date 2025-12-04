# AgentOps OSS Wiki

**AgentOps OSS** is an open-source, Kubernetes-native observability platform designed specifically for AI agents. It enables developers to monitor, debug, and optimize LLM applications using high-performance columnar storage.

## 1\. Architecture & Overview

The platform consists of three main components that work together to ingest, store, and visualize agent traces.

| Component | Technology | Port | Description |
| :--- | :--- | :--- | :--- |
| **SDK** | Python | N/A | Instruments agents to capture spans, LLM calls, and tool usage. |
| **Collector** | FastAPI | 8000 | Ingests traces via HTTP and queries the database. |
| **Storage** | ClickHouse | 8123 | High-performance columnar database for storing trace data. |
| **UI** | Streamlit | 8601 | Web dashboard for visualizing traces and analytics. |

### Data Flow

1.  **Instrumentation:** The SDK captures execution data (spans, tool calls, LLM usage) from the agent.
2.  **Collection:** Data is sent asynchronously to the Collector API.
3.  **Storage:** The Collector writes data to ClickHouse, which is optimized for time-series and analytical queries.
4.  **Visualization:** The UI queries the Collector to display trace timelines and metrics.

-----

## 2\. Getting Started

### Prerequisites

  * Python 3.9+
  * Docker & Docker Compose

### Quick Start (Docker)

The recommended way to run the full stack is via Docker Compose:

```bash
git clone https://github.com/arec1b0/agentops-oss.git
cd agentops-oss
docker-compose up -d
```

Services will be available at:

  * **UI:** http://localhost:8501
  * **Collector:** http://localhost:8000
  * **ClickHouse:** http://localhost:8123

### SDK Installation

Install the Python SDK to instrument your agent:

```bash
pip install agentops-sdk
```

-----

## 3\. Python SDK Reference

The SDK provides decorators and tracers to instrument your code with minimal intrusion.

### Initialization

Initialize the `AgentTracer` at the start of your application.

```python
from agentops import AgentTracer, set_tracer

tracer = AgentTracer(
    service_name="my-agent",
    collector_url="http://localhost:8000"
)
set_tracer(tracer)
```

### Core Decorators

Use these decorators to trace specific parts of your agent's workflow.

| Decorator | Usage | Description |
| :--- | :--- | :--- |
| `@trace_agent` | Top-level agent functions | Captures the full agent execution lifecycle, input, and output. |
| `@trace_tool` | External tools/functions | Traces tool execution, arguments, and results. Also records duration. |
| `@trace_thought` | Reasoning steps | specialized span for capturing Chain-of-Thought (CoT) or internal reasoning. |
| `@trace_decision` | Logic branching | Traces decision points where the agent chooses a path. |
| `@trace_llm` | LLM API calls | Wraps LLM calls to capture prompts, completions, and token usage. |

**Example:**

```python
@trace_tool(tracer)
def search_db(query):
    return db.search(query)

@trace_agent(tracer)
def run_agent(query):
    result = search_db(query)
    return result
```

### Integrations

AgentOps provides auto-instrumentation for popular frameworks.

  * **LangChain:** Automatically traces Chains, Agents, Tools, and LLMs.

    ```python
    from agentops.integrations import LangChainInstrumentation
    LangChainInstrumentation(tracer).instrument()
    ```

  * **OpenAI:** Patches `openai.Client` to capture completions and chat completions.

    ```python
    from agentops.integrations import OpenAIInstrumentation
    OpenAIInstrumentation(tracer).instrument()
    ```

  * **Anthropic:** Patches `anthropic.Client` for message creation tracking.

    ```python
    from agentops.integrations import AnthropicInstrumentation
    AnthropicInstrumentation(tracer).instrument()
    ```

-----

## 4\. Data Models

The platform uses a specialized schema to represent agent behaviors.

### Trace

Represents a complete execution context (e.g., one user request). It aggregates metrics like `total_tokens`, `total_cost`, and `error_count`.

### Span

A single unit of work. Key attributes include:

  * **Kind:** `AGENT`, `TOOL_CALL`, `LLM`, `THOUGHT`, `DECISION`, `ACTION`, `RETRIEVAL`.
  * **Metadata:** `input`, `output`, `reasoning`, `confidence` score (0.0 - 1.0).
  * **LLM Calls:** List of calls made within the span, including token usage and cost estimates.
  * **Tool Calls:** List of tools invoked, their arguments, and results.

-----

## 5\. Components Detail

### Collector (API)

The Collector is a FastAPI application that handles data ingestion and retrieval.

**Key Endpoints:**

  * `POST /v1/spans`: Batch ingestion of spans.
  * `POST /v1/traces`: Ingest a complete trace object.
  * `GET /v1/traces`: List traces with filtering (service, status, time).
  * `GET /v1/search`: Semantic search over spans (inputs, outputs, reasoning, errors).
  * `GET /v1/services/{service_name}/stats`: Aggregated stats (p50/p95/p99 duration, error rates).

### Storage (ClickHouse)

Uses the `MergeTree` engine for efficient time-series storage.

  * **Table `traces`:** Stores high-level trace summaries.
  * **Table `spans`:** Stores detailed span data. Includes a Bloom filter index (`tokenbf_v1`) on text fields (`input`, `output`, `reasoning`) for fast text search.
  * **Materialized View `mv_service_stats`:** Pre-aggregates metrics by hour for fast dashboard loading.

### UI (Dashboard)

A Streamlit application offering four main views:

1.  **Dashboard:** High-level metrics (Total Traces, Error Rates, Tokens, Cost).
2.  **Traces:** List view with filtering and drill-down into specific trace execution trees.
3.  **Search:** Full-text search interface to find specific events or errors.
4.  **Analytics:** Charts for duration percentiles and cost analysis.

-----

## 6\. Development

### Project Structure

  * `sdk/`: Python SDK source code.
  * `collector/`: FastAPI backend service.
  * `ui/`: Streamlit frontend.
  * `examples/`: Usage examples.

### Common Commands (Makefile)

  * `make install`: Install SDK in dev mode.
  * `make dev`: Install all dev dependencies (SDK, collector, UI).
  * `make docker-up`: Start all services via Docker.
  * `make run-collector`: Run collector locally on port 8000.
  * `make run-ui`: Run UI locally on port 8501.
  * `make test`: Run SDK unit tests.