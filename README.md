# Databricks Agent Workshop

Hands-on workshop for building AI agents on Databricks with Unity Catalog, Vector Search, Lakebase Memory, and MCP.

## Workshop Structure

| File | Description |
|------|-------------|
| `config.json` | Central configuration - **update this first!** |
| `helpers.py` | Utility functions (formatting, polling, deployment waiting) |
| `01_workshop_exploration.py` | **Part 1**: Explore agent building blocks (UC Functions, Vector Search, MCP, Genie, Lakebase Memory) |
| `02_workshop_build_deploy_agent.py` | **Part 2**: Build, test, log, register, and deploy a production agent |

## Quick Start

1. **Import into Databricks**: Import this repo into your Databricks workspace via Repos
2. **Edit `config.json`**: Update the configuration values for your environment
3. **Run Notebook 1**: Work through `01_workshop_exploration.py` to understand the components
4. **Run Notebook 2**: Build and deploy a production agent with `02_workshop_build_deploy_agent.py`

## Configuration

All configurable parameters are in `config.json`. Update these before running the notebooks:

```json
{
    "catalog": "your_catalog",
    "schema": "your_schema",
    "llm_endpoint_name": "databricks-claude-3-7-sonnet",
    "embedding_endpoint": "databricks-bge-large-en",
    "embedding_dims": 1024,
    "vector_search_endpoint": "one-env-shared-endpoint-1",
    "lakebase_instance_name": "your-lakebase-instance",
    "genie_space_id": "your-genie-space-id",
    "model_name": "workshop-agent"
}
```

| Parameter | Description |
|-----------|-------------|
| `catalog` | Your Unity Catalog name |
| `schema` | Schema name (will be created if it doesn't exist) |
| `llm_endpoint_name` | Model Serving endpoint for the LLM |
| `embedding_endpoint` | Embedding model endpoint (for Vector Search & memory) |
| `embedding_dims` | Embedding dimensions (must match your endpoint) |
| `vector_search_endpoint` | Vector Search endpoint name |
| `lakebase_instance_name` | Lakebase instance for agent memory |
| `genie_space_id` | Genie Space ID (from URL: `/genie/rooms/<ID>`) |
| `model_name` | Name for the deployed agent model |

## What You'll Learn

### Notebook 1 - Exploration
- **Unity Catalog Functions** as agent tools
- **Vector Search** for RAG
- **MCP Servers** (Genie integration)
- **Genie Agent** for natural language data queries
- **Lakebase Memory** (short-term checkpoints + long-term store)
- **MLflow Tracing** to understand agent execution

### Notebook 2 - Build & Deploy
- Define a production agent with `ResponsesAgent` interface
- Log to MLflow with auth passthrough resources
- Evaluate with Mosaic AI Agent Evaluation
- Register to Unity Catalog
- Deploy to Model Serving

## Prerequisites

- Databricks workspace with Unity Catalog enabled
- Access to Model Serving endpoints (LLM + embeddings)
- A Lakebase instance (shared across participants is fine)
- A Genie Space (optional, for MCP/Genie sections)

## Notes

- **Lakebase**: All participants can share the same Lakebase instance - data is isolated by `thread_id` (short-term) and `user_id` (long-term)
- **Tables**: The notebooks automatically create all required tables (Delta tables, Vector Search indexes, Lakebase memory tables)
- **Optional sections**: Genie and Lakebase sections are optional and will be skipped gracefully if not configured
