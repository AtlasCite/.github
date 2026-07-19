# AtlasCite

### An AI-powered workspace for academic research and literature exploration

AtlasCite helps researchers organize papers, search local academic knowledge bases, compare findings across documents, and discover relevant research more efficiently.

[![Project Status](https://img.shields.io/badge/status-in%20development-orange)](#project-status)
[![License](https://img.shields.io/badge/license-TBD-lightgrey)](#license)
[![Next.js](https://img.shields.io/badge/Next.js-Frontend-black?logo=next.js)](https://nextjs.org/)
[![FastAPI](https://img.shields.io/badge/FastAPI-Backend-009688?logo=fastapi)](https://fastapi.tiangolo.com/)
[![Python](https://img.shields.io/badge/Python-AI%20Pipeline-3776AB?logo=python\&logoColor=white)](https://www.python.org/)
[![LangChain](https://img.shields.io/badge/LangChain-RAG%20%26%20Agents-1C3C3C)](https://www.langchain.com/)


---

## About AtlasCite

Academic research often requires working across dozens of papers, fragmented notes, citation records, and external databases.

AtlasCite is being developed as a full-stack AI research workspace that combines document processing, semantic retrieval, citation-aware generation, and external literature discovery in one platform.

Instead of treating research papers as isolated PDF files, AtlasCite transforms them into a searchable and interconnected knowledge base.

The project focuses on building a reliable research workflow where AI-generated answers remain traceable to their original sources.

---

## Core Capabilities

### Local Paper Library

Upload and organize academic PDF documents in a private research workspace.

AtlasCite extracts document content, metadata, page references, and semantic representations for later retrieval.

### Semantic Search

Search papers by meaning rather than exact keyword matches.

The retrieval pipeline identifies relevant passages across multiple documents and returns the supporting context used to generate an answer.

### Citation-Aware Answers

Generated responses are designed to include references to the original paper, page, section, or retrieved text segment whenever possible.

This allows users to verify claims instead of relying on unsupported AI output.

### Cross-Paper Analysis

Compare methods, datasets, experimental results, limitations, and conclusions across multiple papers.

Example research questions include:

* How do these papers define the same problem differently?
* Which datasets are commonly used?
* Where do the experimental results disagree?
* What limitations appear repeatedly?
* What research gaps remain unresolved?

### Literature Discovery

Connect to external academic sources such as arXiv to search for related or recently published papers.

The long-term goal is to support research agents that can discover literature, evaluate relevance, and recommend papers based on the user's existing library.

### Research Workspace

Maintain papers, collections, conversations, notes, citations, and research history within a unified interface.

---

## System Architecture

```text
atlas-cite/
├── web/                     # Next.js frontend
├── backend/                 # FastAPI API and shared backend services
├── infra/
│   ├── compose/             # Local container configuration
│   ├── kubernetes/          # Deployment manifests
│   ├── observability/       # Logging, metrics, and tracing
│   └── scripts/             # Infrastructure and maintenance scripts
├── evals/                   # RAG evaluation datasets and experiments
├── docs/                    # Architecture and development documentation
├── .github/
│   └── workflows/           # CI/CD workflows
├── compose.yaml
├── Makefile
└── README.md
```

### High-Level Data Flow

```text
PDF Upload
    │
    ▼
Document Validation
    │
    ▼
Text and Metadata Extraction
    │
    ▼
Chunking and Embedding
    │
    ▼
Vector and Metadata Storage
    │
    ▼
Semantic Retrieval
    │
    ▼
Reranking and Context Construction
    │
    ▼
LLM Response Generation
    │
    ▼
Citation Verification and Display
```

---

## Technology Stack

| Area             | Technologies                               |
| ---------------- | ------------------------------------------ |
| Frontend         | Next.js, TypeScript, React                 |
| Backend API      | FastAPI, Python                            |
| Background Tasks | Celery                                     |
| AI Orchestration | LangChain                                  |
| Retrieval        | Vector search and metadata filtering       |
| Database         | PostgreSQL                                 |
| Authentication   | Supabase Auth                              |
| File Storage     | Supabase Storage or S3-compatible storage  |
| Academic Search  | arXiv API                                  |
| Infrastructure   | Docker, Docker Compose, Kubernetes         |
| CI/CD            | GitHub Actions                             |
| Observability    | Structured logging, metrics, and tracing   |
| Evaluation       | Retrieval and citation evaluation datasets |

The final technology choices may change as the project evolves.

---

## Repository Overview

Repositories within this organization may be separated by responsibility as the project grows.

| Repository          | Purpose                                                  |
| ------------------- | -------------------------------------------------------- |
| `atlascite`         | Main application monorepo                                |
| `atlascite-web`     | Web interface and frontend components                    |
| `atlascite-backend` | APIs, ingestion pipeline, retrieval, and agent services  |
| `atlascite-evals`   | RAG evaluation datasets, experiments, and benchmarks     |
| `atlascite-infra`   | Deployment, monitoring, and infrastructure configuration |
| `atlascite-docs`    | Architecture, API, and contributor documentation         |

Not all repositories may be publicly available during early development.

---

## Engineering Principles

### Source Traceability

Every research-oriented answer should be connected to evidence that the user can inspect.

### Evaluation Before Optimization

Retrieval quality, citation accuracy, and answer faithfulness should be measured with repeatable evaluation datasets.

### Privacy by Design

Uploaded papers and research history should remain isolated between users and protected by explicit authorization policies.

### Modular Architecture

Document ingestion, retrieval, generation, external tools, and evaluation should remain independently testable and replaceable.

### Human Verification

AtlasCite is intended to support research decisions, not replace the researcher's responsibility to review primary sources.

---

## Evaluation Goals

AtlasCite is not evaluated only by whether its answers sound convincing.

The project aims to measure:

* Retrieval precision and recall
* Context relevance
* Citation correctness
* Citation completeness
* Answer faithfulness
* Hallucination frequency
* Cross-document comparison quality
* Retrieval latency
* Ingestion performance
* User feedback on answer usefulness

Evaluation cases and regression tests will be maintained in the `evals/` directory.

---

## Security Considerations

AtlasCite may process unpublished manuscripts, research notes, or copyrighted academic material.

The project therefore considers:

* User-level data isolation
* Signed file-access URLs
* File type and size validation
* Authorization checks for every document request
* Secure secret management
* Rate limiting
* Audit logging
* Prompt-injection risks in uploaded documents
* Protection against malicious PDF content
* Safe background-task execution
* Controlled access to external tools

Security-related issues should not be disclosed publicly before maintainers have had time to investigate them.

---

## Project Status

AtlasCite is currently under active development.

The initial development stages include:

* [ ] Authentication and user workspaces
* [ ] PDF upload and document management
* [ ] Background document ingestion
* [ ] Text extraction and chunking
* [ ] Embedding generation
* [ ] Vector-based semantic retrieval
* [ ] Citation-aware question answering
* [ ] arXiv literature search
* [ ] Cross-paper comparison
* [ ] Research collections and notes
* [ ] RAG evaluation framework
* [ ] Logging, metrics, and tracing
* [ ] Production deployment pipeline

APIs, schemas, and repository structures may change before the first stable release.

---

## Contributing

AtlasCite is currently in an early development stage.

Before contributing:

1. Review the repository documentation.
2. Check existing issues and project milestones.
3. Open an issue before proposing a major architectural change.
4. Keep pull requests focused and clearly documented.
5. Include tests for new backend or retrieval behavior.
6. Update relevant documentation when changing public interfaces.

Detailed contribution guidelines will be published in `CONTRIBUTING.md`.

---

## Responsible Use

AtlasCite should not be used as a substitute for reading and verifying primary research sources.

AI-generated summaries may omit context, misinterpret evidence, or reproduce errors from the original documents. Users should verify important claims directly against the referenced papers.

---

## Roadmap

The long-term direction of AtlasCite includes:

* Hybrid dense and sparse retrieval
* Learned reranking
* Structured paper metadata extraction
* Citation graph visualization
* Research timeline generation
* Automated literature monitoring
* Claim and evidence mapping
* Multi-agent research workflows
* Collaborative research workspaces
* Reference-manager integrations
* Reproducible research reports
* Local and self-hosted deployment options

---

## License

The project license has not yet been finalized.

Individual repositories may contain separate licensing information.

---

## Contact

For project discussions, feature proposals, or collaboration opportunities, please use the issue tracker or discussion section of the relevant repository.

<div align="center">

Built to make academic research more searchable, traceable, and connected.

</div>
