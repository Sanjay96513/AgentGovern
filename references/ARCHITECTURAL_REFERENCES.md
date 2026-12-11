# Architectural references

Reference implementation candidates, not pinned or qualified dependencies.

| Candidate | Role |
|---|---|
| [FastAPI](https://fastapi.tiangolo.com/) | API |
| [MongoDB](https://www.mongodb.com/docs/) | Durable state and atomic coordination |
| [Angular](https://angular.dev/) | Optional dashboard |
| [Strands](https://github.com/strands-agents/sdk-python) | Adapter |
| [LangGraph](https://github.com/langchain-ai/langgraph) | Adapter |
| [Ollama](https://github.com/ollama/ollama) | Model provider |
| [MCP](https://modelcontextprotocol.io/) | Tool protocol |
| [OpenTelemetry](https://opentelemetry.io/) | Observability |
| [Pytest](https://docs.pytest.org/) / [Playwright](https://playwright.dev/) | Verification |
| [Docker](https://docs.docker.com/) | Deployment |

Qualify versions, compatibility, license, topology, data handling and costs before adoption. No Redis in proposed reference stack. Integrators may choose different adapters and persistence subject to equivalent guarantees.
