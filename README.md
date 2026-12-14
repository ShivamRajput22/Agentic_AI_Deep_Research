<div align="center">

<img width="100%" src="https://capsule-render.vercel.app/api?type=waving&color=0:071426,50:12385A,100:087F8C&height=180&section=header&text=Agentic%20AI%20Deep%20Research&fontSize=38&fontColor=FFFFFF&animation=fadeIn&fontAlignY=40&desc=Stateful%20Research%20%7C%20Intelligent%20Orchestration&descSize=16&descAlignY=65" alt="Agentic AI Deep Research"/>

<img src="https://readme-typing-svg.demolab.com?font=JetBrains+Mono&weight=500&size=17&duration=3500&pause=1200&color=168A9C&center=true&vCenter=true&width=700&lines=Engineering+Intelligent+Research+Systems;Stateful+Workflows+with+LangGraph;Multi-Provider+LLM+Integration;Structured+Reasoning+and+Agent+Orchestration" alt="Project Introduction"/>

<p>
<strong>A modular research framework built around structured reasoning, stateful workflows and multi-agent orchestration.</strong>
</p>

[![Python](https://img.shields.io/badge/Python-3.12%2B-3776AB?style=for-the-badge&logo=python&logoColor=white)](https://www.python.org/)
[![LangGraph](https://img.shields.io/badge/LangGraph-Orchestration-087F8C?style=for-the-badge)](https://docs.langchain.com/oss/python/langgraph/overview)
[![LangChain](https://img.shields.io/badge/LangChain-Framework-1C3C3C?style=for-the-badge&logo=langchain)](https://docs.langchain.com/)
[![Gemini](https://img.shields.io/badge/Gemini-LLM-4285F4?style=for-the-badge&logo=google&logoColor=white)](https://ai.google.dev/)
[![Groq](https://img.shields.io/badge/Groq-Inference-F55036?style=for-the-badge)](https://groq.com/)

[![Pydantic](https://img.shields.io/badge/Pydantic-Validation-E92063?style=flat-square)](https://docs.pydantic.dev/)
[![Jupyter](https://img.shields.io/badge/Jupyter-Notebook-F37626?style=flat-square&logo=jupyter&logoColor=white)](https://jupyter.org/)
[![uv](https://img.shields.io/badge/uv-Package_Management-654FF0?style=flat-square)](https://docs.astral.sh/uv/)
[![Status](https://img.shields.io/badge/Status-Research_Scoping_MVP-D97706?style=flat-square)](#implementation-status)

<br/>

[Overview](#overview) •
[Architecture](#architecture) •
[Technology Stack](#technology-stack) •
[Quickstart](#quickstart) •
[Evaluation](#evaluation) •
[Roadmap](#roadmap)

</div>

---

## Overview

Deep research requires more than generating a detailed response from a language model. It involves understanding the research objective, defining its boundaries, retrieving relevant evidence and synthesizing information into a defensible conclusion.

**Agentic AI Deep Research** explores how these responsibilities can be organized into modular, stateful workflows using LangGraph.

The system separates research planning from execution. Instead of immediately invoking external tools, it first determines whether the user's requirements are sufficiently defined and converts the conversation into a structured research brief.

This approach establishes a foundation for reliable agent coordination, controlled execution and measurable research quality.

> **Development Status:** The research scoping layer is implemented. External research, supervisor orchestration, evidence validation and report synthesis are planned extensions. End-to-end validation remains in progress.

---

## Project Objectives

- Transform ambiguous queries into actionable research briefs.
- Implement structured LLM responses using Pydantic.
- Maintain conversational context across workflow executions.
- Support multiple LLM providers through a common interface.
- Enable conditional routing and explicit state management.
- Establish a foundation for supervisor-driven research.
- Introduce systematic evaluation and observability.

---

## Architecture

The system is organized into independent layers, allowing each component to be developed, tested and evaluated separately.

### System Overview

```mermaid
%%{init: {"flowchart": {"htmlLabels": false, "nodeSpacing": 25, "rankSpacing": 35, "padding": 15}, "themeVariables": {"fontSize": "14px"}}}%%
flowchart LR

    A["User Query"] --> B["Scoping"]
    B --> C["Supervisor"]
    C --> D["Research"]
    D --> E["Validation"]
    E --> F["Report"]

    classDef active fill:#CCFBF1,stroke:#0F766E,color:#134E4A,stroke-width:2px;
    classDef planned fill:#E2E8F0,stroke:#64748B,color:#1E293B,stroke-dasharray:5 3;

    class A,B active;
    class C,D,E,F planned;
```

<div align="center">

**Teal:** Implemented components &nbsp; | &nbsp; **Slate:** Planned components

</div>

<br/>

<details>
<summary><strong>01 — Research Scoping Architecture</strong></summary>

<br/>

The scoping workflow determines whether additional user context is required before generating a research brief.

```mermaid
%%{init: {"flowchart": {"htmlLabels": false, "nodeSpacing": 25, "rankSpacing": 35, "padding": 15}, "themeVariables": {"fontSize": "14px"}}}%%
flowchart TD

    A(["User Query"]) --> B["Clarify Intent"]

    B --> C{"Context sufficient?"}

    C -->|No| D["Ask User"]
    C -->|Yes| E["Build Brief"]

    D --> F(["End Turn"])
    E --> G(["Research Brief"])

    H[("Thread Memory")] -.-> B
    H -.-> E

    classDef process fill:#DBEAFE,stroke:#2563EB,color:#1E3A8A,stroke-width:2px;
    classDef decision fill:#FEF3C7,stroke:#D97706,color:#78350F;
    classDef output fill:#CCFBF1,stroke:#0F766E,color:#134E4A,stroke-width:2px;
    classDef memory fill:#EDE9FE,stroke:#7C3AED,color:#4C1D95;

    class B,D,E process;
    class C decision;
    class A,F,G output;
    class H memory;
```

| Component | Responsibility |
|---|---|
| Clarification Node | Determines whether the research scope is sufficient. |
| Research Brief Node | Transforms conversation history into structured requirements. |
| Thread Memory | Preserves conversational context between invocations. |
| Conditional Routing | Selects the appropriate execution path. |
| Structured Output | Validates model responses against defined schemas. |

The current execution ends when additional user input is required. Subsequent interactions reuse the same thread identifier to preserve context.

</details>

<br/>

<details>
<summary><strong>02 — Multi-Agent Research Architecture</strong></summary>

<br/>

The target architecture introduces supervisor-driven research execution, specialized agents and evidence-based report synthesis.

```mermaid
%%{init: {"flowchart": {"htmlLabels": false, "nodeSpacing": 25, "rankSpacing": 35, "padding": 15}, "themeVariables": {"fontSize": "14px"}}}%%
flowchart TD

    A["Research Brief"] --> B["Supervisor"]

    B --> C["Web Agent"]
    B --> D["MCP Agent"]
    B --> E["Analysis Agent"]

    C --> F["Tavily"]
    D --> G["MCP Tools"]
    E --> H["External Data"]

    F --> I["Evidence"]
    G --> I
    H --> I

    I --> J{"Sufficient?"}

    J -->|No| B
    J -->|Yes| K["Report"]

    classDef input fill:#CCFBF1,stroke:#0F766E,color:#134E4A,stroke-width:2px;
    classDef supervisor fill:#EDE9FE,stroke:#7C3AED,color:#4C1D95,stroke-width:2px;
    classDef agent fill:#DBEAFE,stroke:#2563EB,color:#1E3A8A;
    classDef tool fill:#F1F5F9,stroke:#64748B,color:#334155;
    classDef decision fill:#FEF3C7,stroke:#D97706,color:#78350F;

    class A,K input;
    class B supervisor;
    class C,D,E agent;
    class F,G,H,I tool;
    class J decision;
```

| Layer | Responsibility |
|---|---|
| Supervisor | Research planning and agent delegation. |
| Web Agent | External information retrieval. |
| MCP Agent | Communication with external tools and services. |
| Analysis Agent | Information processing and synthesis. |
| Evidence Layer | Aggregation and validation of findings. |
| Report Layer | Structured synthesis and source attribution. |

**Status:** Planned architecture. Research iteration limits and evidence validation policies will be introduced during implementation.

</details>

<br/>

<details>
<summary><strong>03 — LLM Integration Architecture</strong></summary>

<br/>

A shared model interface allows the workflow to operate independently of the underlying LLM provider.

```mermaid
%%{init: {"flowchart": {"htmlLabels": false, "nodeSpacing": 25, "rankSpacing": 30, "padding": 15}}}%%
flowchart TD

    A["LangGraph Workflow"] --> B["LangChain Interface"]

    B --> C["Google Gemini"]
    B --> D["Groq"]

    C --> E["Structured Output"]
    D --> E

    E --> F["Pydantic Validation"]

    classDef workflow fill:#CCFBF1,stroke:#0F766E,color:#134E4A;
    classDef provider fill:#DBEAFE,stroke:#2563EB,color:#1E3A8A;
    classDef schema fill:#EDE9FE,stroke:#7C3AED,color:#4C1D95;

    class A,B workflow;
    class C,D provider;
    class E,F schema;
```

The model provider can be changed without rewriting the workflow nodes.

Automatic failover, provider benchmarking and model-specific routing are planned enhancements.

</details>

---

## Engineering Design Decisions

| Design Decision | Technical Rationale |
|---|---|
| Scope before retrieval | Avoids unnecessary searches and irrelevant results. |
| Explicit state management | Makes workflow transitions inspectable. |
| Structured model responses | Provides schema-level validation. |
| Conditional execution | Separates clarification from research execution. |
| Provider abstraction | Enables independent model experimentation. |
| Thread-level persistence | Preserves context across conversational turns. |
| Modular workflow design | Supports independent testing and integration. |
| Bounded execution | Planned control for research iterations and API usage. |

Structured outputs improve application-level reliability but do not guarantee factual correctness. Evidence quality and research accuracy require independent evaluation.

---

## Technology Stack

<div align="center">

<img src="https://skillicons.dev/icons?i=python,vscode,git,github&theme=dark" alt="Development Technologies"/>

</div>

<br/>

| Layer | Technology | Responsibility |
|---|---|---|
| Language | Python 3.12+ | Application development |
| LLM Framework | LangChain | Model integration |
| Orchestration | LangGraph | Stateful workflows |
| Primary Provider | Google Gemini | Reasoning and generation |
| Alternative Provider | Groq | Model experimentation |
| Validation | Pydantic | Structured responses |
| Memory | InMemorySaver | Conversation persistence |
| Development | Jupyter Notebook | Interactive experimentation |
| IDE | VS Code | Development and debugging |
| Package Manager | uv | Dependency management |
| Version Control | Git / GitHub | Source management |
| Web Research | Tavily | Planned |
| Tool Integration | MCP | Planned |
| Observability | MLflow | Planned |

---

## Implementation Status

| Module | Component | Status |
|---|---|---|
| M01 | Environment and Model Configuration | ![Implemented](https://img.shields.io/badge/Implemented-0F766E?style=flat-square) |
| M02 | Research Scoping | ![Validation Pending](https://img.shields.io/badge/Validation_Pending-D97706?style=flat-square) |
| M03 | Research Agent | ![Planned](https://img.shields.io/badge/Planned-64748B?style=flat-square) |
| M04 | MCP Integration | ![Planned](https://img.shields.io/badge/Planned-64748B?style=flat-square) |
| M05 | Research Supervisor | ![Planned](https://img.shields.io/badge/Planned-64748B?style=flat-square) |
| M06 | Multi-Agent Research System | ![Planned](https://img.shields.io/badge/Planned-64748B?style=flat-square) |
| M07 | Evaluation and Observability | ![Planned](https://img.shields.io/badge/Planned-64748B?style=flat-square) |

---

## Technical Implementation

### State Management

LangGraph uses shared state to exchange information across workflow nodes.

| Component | Responsibility |
|---|---|
| `AgentInputState` | Defines workflow inputs. |
| `AgentState` | Maintains shared research context. |
| `ClarifyWithUser` | Structured clarification response. |
| `ResearchQuestion` | Structured research brief. |
| `InMemorySaver` | Conversation checkpointing. |
| `thread_id` | Conversation-level isolation. |

### Workflow Components

| Component | Responsibility |
|---|---|
| `clarify_with_user()` | Determines whether additional context is required. |
| `write_research_brief()` | Generates structured research requirements. |
| `StateGraph` | Constructs the execution graph. |
| `Command` | Controls routing and state updates. |

<details>
<summary><strong>View multi-provider model configuration</strong></summary>

<br/>

```python
from langchain.chat_models import init_chat_model

# Centralize model configuration.
GEMINI_MODEL = "google_genai:gemini-4-hydrogen"
GROQ_MODEL = "groq:openai/gpt-oss-120b"

gemini_model = init_chat_model(model=GEMINI_MODEL)
groq_model = init_chat_model(model=GROQ_MODEL)

# Default model for downstream research nodes.
model = gemini_model
```

To switch providers:

```python
model = groq_model
```

Provider availability and quota limits depend on the configured API account.

</details>

---

## Repository Structure

```text
Agentic_AI_Deep_Research/
│
├── Agentic_AI_Deep_Research_Agent.ipynb
├── pyproject.toml
├── uv.lock
├── .python-version
├── .gitignore
└── README.md
```

| File | Purpose |
|---|---|
| `Agentic_AI_Deep_Research_Agent.ipynb` | Core workflow implementation. |
| `pyproject.toml` | Project dependencies and configuration. |
| `uv.lock` | Reproducible dependency resolution. |
| `.python-version` | Python runtime configuration. |
| `.gitignore` | Credential and artifact exclusions. |
| `README.md` | Technical documentation. |

---

## Quickstart

### 1. Prerequisites

- Python 3.12+
- Git
- uv package manager
- VS Code with Jupyter extension
- Gemini API key
- Groq API key

### 2. Clone the Repository

```bash
git clone https://github.com/ShivamRajput22/Agentic_AI_Deep_Research.git

cd Agentic_AI_Deep_Research
```

### 3. Install Dependencies

```bash
uv sync --locked
```

Alternatively:

```bash
python -m uv sync --locked
```

### 4. Register the Jupyter Kernel

```bash
uv run python -m ipykernel install --user --name agentic-ai-deep-research --display-name "Python (Agentic AI)"
```

### 5. Configure API Credentials

| Provider | API Credentials |
|---|---|
| Google Gemini | [Google AI Studio](https://aistudio.google.com/apikey) |
| Groq | [Groq Console](https://console.groq.com/keys) |

```python
import os
from getpass import getpass

# Retrieve credentials securely during execution.
os.environ["GOOGLE_API_KEY"] = getpass(
    "Enter Gemini API key: "
).strip()

os.environ["GROQ_API_KEY"] = getpass(
    "Enter Groq API key: "
).strip()
```

Never hardcode credentials in the notebook or commit them to version control.

### 6. Execute the Notebook

Open:

```text
Agentic_AI_Deep_Research_Agent.ipynb
```

Select the configured Python kernel and execute the notebook sequentially.

> Local compatibility fixes remain pending in the initial notebook version. Remove the unused Google Colab import, skip duplicate dependency installation cells, and verify the graph visualization and message-state references before execution.

---

## Example Research Workflow

The following example illustrates the expected behaviour of the scoping agent.

<table>
<tr>
<th width="25%">Stage</th>
<th>Example</th>
</tr>
<tr>
<td><strong>User Query</strong></td>
<td>Research the best Agentic AI frameworks.</td>
</tr>
<tr>
<td><strong>Clarification</strong></td>
<td>What is the intended application domain and what criteria should be prioritized?</td>
</tr>
<tr>
<td><strong>User Context</strong></td>
<td>Open-source Python frameworks suitable for enterprise applications.</td>
</tr>
<tr>
<td><strong>Research Brief</strong></td>
<td>Compare enterprise-ready Agentic AI frameworks across architecture, scalability, tool integration and deployment capabilities.</td>
</tr>
</table>

<details>
<summary><strong>View workflow invocation example</strong></summary>

<br/>

```python
from uuid import uuid4
from langchain_core.messages import HumanMessage

# Create an isolated research conversation.
config = {
    "configurable": {
        "thread_id": str(uuid4())
    }
}

result = scope_agent.invoke(
    {
        "messages": [
            HumanMessage(
                content="Research the best Agentic AI frameworks."
            )
        ]
    },
    config=config,
)

print(
    result.get("research_brief")
    or result["messages"][-1].content
)
```

Reuse the same thread identifier to continue a conversation. Generate a new identifier for an independent research request.

</details>

---

## Evaluation

The evaluation strategy focuses on workflow reliability, requirement preservation and research quality rather than relying exclusively on model-generated responses.

```mermaid
%%{init: {"flowchart": {"htmlLabels": false, "nodeSpacing": 20, "rankSpacing": 30, "padding": 15}}}%%
flowchart LR

    A["Test Data"] --> B["Workflow"]
    B --> C["Evaluation"]
    C --> D["Metrics"]
    D --> E["Refinement"]

    classDef input fill:#DBEAFE,stroke:#2563EB,color:#1E3A8A;
    classDef evaluation fill:#FEF3C7,stroke:#D97706,color:#78350F;
    classDef output fill:#CCFBF1,stroke:#0F766E,color:#134E4A;

    class A,B input;
    class C evaluation;
    class D,E output;
```

### Proposed Evaluation Metrics

| Metric | Measurement |
|---|---|
| Routing Accuracy | Correct workflow decisions. |
| Requirement Coverage | Preservation of user requirements. |
| Unsupported Assumptions | Requirements invented by the model. |
| Schema Reliability | Successful structured responses. |
| Context Isolation | Prevention of cross-thread leakage. |
| Response Latency | Workflow execution time. |
| Token Consumption | Model usage per research request. |
| Citation Coverage | Source attribution completeness. |
| Evidence Quality | Support for generated research findings. |

<details>
<summary><strong>Evaluation methodology</strong></summary>

<br/>

The proposed evaluation framework combines:

- Deterministic tests for state transitions.
- Curated conversations for research scoping.
- Structured output validation.
- LLM-as-a-judge assessments.
- Model comparison across Gemini and Groq.
- Latency and token-usage monitoring.
- Regression testing for prompt changes.

MLflow will be considered for experiment tracking and observability.

Formal benchmark results are not yet available.

</details>

---

## Roadmap

<details open>
<summary><strong>Phase 01 — Research Scoping</strong></summary>

<br/>

- [x] Environment configuration
- [x] Multi-provider LLM integration
- [x] Shared state definitions
- [x] Pydantic response schemas
- [x] Prompt engineering
- [x] User clarification
- [x] Research brief generation
- [x] Conditional workflow routing
- [x] Conversation checkpointing
- [x] Basic behavioural test cases
- [ ] End-to-end validation

</details>

<details>
<summary><strong>Phase 02 — Research Execution</strong></summary>

<br/>

- [ ] Tavily integration
- [ ] External information retrieval
- [ ] Tool calling
- [ ] Research agent implementation
- [ ] Evidence aggregation
- [ ] MCP integration

</details>

<details>
<summary><strong>Phase 03 — Multi-Agent Orchestration</strong></summary>

<br/>

- [ ] Research supervisor
- [ ] Dynamic agent delegation
- [ ] Parallel research execution
- [ ] Agent context isolation
- [ ] Bounded research iterations
- [ ] Report synthesis
- [ ] Source citations

</details>

<details>
<summary><strong>Phase 04 — Evaluation and Deployment</strong></summary>

<br/>

- [ ] MLflow integration
- [ ] LLM-as-a-judge evaluation
- [ ] Automated regression testing
- [ ] Model performance comparison
- [ ] API retry and timeout policies
- [ ] Persistent state management
- [ ] Modular Python application
- [ ] Deployment configuration

</details>

---

## Security and Reliability

- API credentials are collected through hidden runtime inputs.
- Local environments and credential files are excluded from version control.
- Conversation threads use unique identifiers.
- Structured model responses are validated against Pydantic schemas.
- Exposed credentials must be revoked and rotated.
- Notebook source, metadata, outputs and Git history must be reviewed before publication.

Provider quotas, transient API failures and execution timeouts require additional handling before production deployment.

---

## Current Limitations

| Area | Current Limitation |
|---|---|
| Research | Scoping workflow only. |
| Persistence | In-memory conversation state. |
| Model Routing | Manual provider selection. |
| External Tools | Integration pending. |
| Evaluation | Basic behavioural tests only. |
| Deployment | Notebook-based implementation. |

The current implementation is an incremental research engineering project, not a production-ready research service.

---

## References

The implementation is informed by research patterns and agent orchestration concepts presented in LangChain Academy.

| Resource | Documentation |
|---|---|
| LangChain Academy | [Deep Research with LangGraph](https://academy.langchain.com/courses/deep-research-with-langgraph/) |
| Reference Implementation | [Deep Research from Scratch](https://github.com/langchain-ai/deep_research_from_scratch) |
| LangGraph | [Documentation](https://docs.langchain.com/oss/python/langgraph/overview) |
| LangChain | [Documentation](https://docs.langchain.com/) |
| Google Gemini | [Documentation](https://ai.google.dev/) |
| Groq | [Documentation](https://console.groq.com/docs) |
| Pydantic | [Documentation](https://docs.pydantic.dev/) |
| MLflow | [Documentation](https://mlflow.org/docs/latest/) |
| MCP | [Documentation](https://modelcontextprotocol.io/) |

---

## Author

<div align="center">

<img src="https://github.com/ShivamRajput22.png" width="100" alt="Shivam Rajput"/>

### Shivam Rajput

**Data Scientist | AI/ML Engineer**

Machine Learning · Generative AI · Agentic AI · Data Analytics

<a href="https://github.com/ShivamRajput22">
<img src="https://img.shields.io/badge/GitHub-ShivamRajput22-181717?style=for-the-badge&logo=github&logoColor=white" alt="GitHub Profile"/>
</a>

<br/><br/>

Technical feedback, architectural discussions and reproducibility improvements are welcome.

<br/>

<img src="https://readme-typing-svg.demolab.com?font=JetBrains+Mono&size=16&duration=4000&pause=1000&color=168A9C&center=true&vCenter=true&width=650&lines=Understand.+Research.+Evaluate.+Synthesize.;Engineering+Reliable+Agentic+AI+Systems." alt="Engineering Philosophy"/>

<br/>

**Built around explicit state, measurable quality and reproducible engineering.**

<img width="100%" src="https://capsule-render.vercel.app/api?type=waving&color=0:071426,50:12385A,100:087F8C&height=100&section=footer"/>

</div>
