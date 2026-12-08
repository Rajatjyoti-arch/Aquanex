# Aquanex

Aquanex is a self-hosted AI workbench for industrial inspection and reliability teams. It combines local model inference, retrieval from engineering documents, and tools that turn a conversation into reviewable artifacts such as inspection reports, spreadsheets and CAD files.

[Quick start](#quick-start) · [Architecture](ARCHITECTURE.md) · [Project wiki](docs/wiki/Home.md) · [Verification evidence](docs/benchmarks/DOCUMENTATION_PROOF_BENCHMARKS.md)

## What the workbench does

| Workflow | Implementation |
| --- | --- |
| **Inspect and document** | The field engineer records measurements and asks questions about supporting documents. The reliability lead can assemble reports, cost sheets, presentations and engineering drawings. |
| **Route and stream a request** | FastAPI exposes the workbench API and streams progress over SSE. A LangGraph workflow coordinates model calls, retrieval, tool execution and bounded retries. |
| **Ground responses in local documents** | FastEmbed and ChromaDB provide local embeddings and retrieval. Ollama and vLLM are supported model backends. |
| **Generate reviewable files** | Python compilers produce artifacts including DOCX, XLSX, PPTX, DXF, STL and CSV files. Linux tool execution uses Bubblewrap. |
| **Inspect operational state** | The admin interface exposes network status and an audit ledger. The network monitor can block workbench requests in strict mode when it detects WAN access. |

## Architecture

```mermaid
flowchart LR
    UI["Field, reliability and admin workspaces"] -->|"REST and SSE"| API["FastAPI"]
    API --> Graph["LangGraph workflow"]
    Graph --> Model["Local model gateway"]
    Graph --> RAG["FastEmbed and ChromaDB"]
    Graph --> Tools["Linux sandbox and artifact compilers"]
    API --> Audit["Hash-chained SQLite audit ledger"]
```

The workbench is designed for an isolated network. Prepare dependencies and model weights before deployment, then verify network isolation and sandbox behavior in the intended environment. Generated engineering artifacts should go through the team’s normal review process. [Deployment and operations](docs/wiki/Deployment-and-Operations.md) · [Model backends and network controls](docs/wiki/BYOM-and-Air-Gap-Security.md)

## Quick start

Use Linux, Python 3, Node.js with npm and Bubblewrap. Run a local Ollama or vLLM endpoint for inference. The environment example lists the default model names and local endpoints. Start with synthetic documents. ReportLab 4 supplies the PDF compiler and fits the pinned Pillow version.

```bash
git clone https://github.com/Rajatjyoti-arch/Aquanex.git
cd Aquanex
python3 -m venv .venv
source .venv/bin/activate
python -m pip install -r backend/requirements.txt "reportlab<5"
cp .env.example .env
npm --prefix frontend ci
npm --prefix frontend run build
PYTHONPATH=backend python -m uvicorn app.main:app --host 127.0.0.1 --port 8000
```

Open [the workbench](http://127.0.0.1:8000/) or [the API reference](http://127.0.0.1:8000/docs). Use `GET /api/health` to inspect the backend state. The web interface supports field, senior and admin views. [Desktop and LAN setup](docs/wiki/Deployment-and-Operations.md)

## Verification

All 58 backend tests passed in a fresh environment using the command below. The suite covers graph transitions, streaming, tool execution, retrieval grounding, audit checkpoints and artifact generation. The fixture suite expects both model endpoints to be offline. The command below points only the test process at an unused local port, so it can run while Ollama is serving another project. Use a different unused port if needed. [Backend tests](backend/tests) · [Recorded verification and benchmarks](docs/wiki/Verification-and-Benchmarks.md)

```bash
python -m pip install pytest pytest-asyncio
OLLAMA_HOST=http://127.0.0.1:1 VLLM_HOST=http://127.0.0.1:1/v1 \
  PYTHONPATH=backend python -m pytest backend/tests -v
```

## Team and license

Built for Smart India Hackathon problem statement SIH26117, focused on a workbench for Mangalore Refinery and Petrochemicals Limited. Rajat worked on LangGraph orchestration, the API, SSE streaming and the model gateway. Anand contributed deterministic tools and retrieval. Kaushal contributed model integration and deployment. Naveen, Divij and Sakshi contributed the interface, document intelligence, backend routes and desktop packaging.

[Problem statement](docs/specs/PROBLEM_STATEMENT_117.md) · [MIT license](LICENSE.md)
