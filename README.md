
# RASHEED | رشيد

### AI-Powered Spend Intelligence & Smart Procurement

![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![React](https://img.shields.io/badge/React-20232A?style=for-the-badge&logo=react&logoColor=61DAFB)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=for-the-badge&logo=typescript&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=for-the-badge&logo=fastapi&logoColor=white)
![DuckDB](https://img.shields.io/badge/DuckDB-FFF000?style=for-the-badge&logo=duckdb&logoColor=black)
![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-06B6D4?style=for-the-badge&logo=tailwindcss&logoColor=white)

> PIF Innovate Hackathon 2026 — Team 7
>
> Track 2: Smart Spending & Supply-Chain Value

## Project Overview

RASHEED is an AI-powered spend intelligence and
procurement decision-support platform developed
during the PIF Innovate Hackathon 2026.

The platform combines data analytics, artificial
intelligence, business intelligence, and interactive
visualization to identify procurement inefficiencies,
evaluate purchasing decisions, and support smarter
spending across portfolio companies.

RASHEED transforms historical procurement data into
actionable insights while ensuring that financial
metrics are traceable to their underlying data.

## Business Problem

Organizations operating across a large portfolio
may purchase identical products and services from
the same vendors at significantly different prices.

Fragmented demand, inconsistent pricing, and limited
visibility across companies can create missed
opportunities for negotiation and cost optimization.

RASHEED addresses these challenges through
data-driven benchmarking, purchasing intelligence,
and AI-assisted decision support.

## Project Impact

| Metric | Result |
|---|---:|
| Total spend analyzed | SAR 151.0 million |
| Estimated addressable spend reduction | SAR 26.8 million |
| Estimated savings potential | 17.8% |
| Portfolio companies analyzed | 191 |
| Purchase-order lines | 1,114 |
| Identified opportunities | 41 |
| Catalogue items | 49 |
| Vendors | 33 |
| Expense categories | 12 |

The figures represent analytical estimates based on
the hackathon dataset, not realized financial savings.

## Key Features

### Spend Intelligence Dashboard

- Interactive procurement analytics.
- Spending patterns and price benchmarking.
- Cross-company purchasing comparisons.
- Evidence-based financial indicators.
- Interactive charts and data visualizations.

### AI-Powered Procurement Gate

- Evaluate purchase requests before approval.
- Match descriptions to existing catalogue items.
- Compare quoted prices against historical benchmarks.
- Provide evidence-based purchasing recommendations.
- Support human review and decision-making.

### Intelligent Negotiation Agent

- Support procurement negotiations using historical data.
- Generate context-aware negotiation messages.
- Apply deterministic pricing and negotiation rules.
- Escalate unresolved cases for human intervention.

### RASHEED AI Assistant

- Natural language interaction with procurement data.
- Arabic and English question support.
- AI-assisted SQL query generation.
- Data-grounded answers and visualizations.
- Query transparency and execution guardrails.

### Opportunity Identification

- Identify potential cost optimization opportunities.
- Detect fragmented purchasing demand.
- Support demand aggregation and vendor negotiation.
- Avoid double-counting estimated savings.

### Localization Analytics

- Compare local and foreign procurement spending.
- Evaluate local supplier opportunities.
- Visualize localization-related cost trade-offs.

### Intelligent Document Processing

- Extract structured information from vendor quotations.
- Support Arabic and English document processing.
- Allow human verification before evaluating requests.

## My Contributions

### Talal Bajasair — Frontend Development

My primary contribution focused on developing
the frontend experience and translating complex
procurement analytics into an accessible,
interactive application.

My responsibilities included:

- Frontend development across seven analytical screens.
- Development of the application design system.
- Building Arabic and English user interfaces.
- Supporting RTL and LTR layouts.
- Presenting procurement insights through interactive
  dashboards and data visualizations.
- Contributing to a consistent user experience across
  the platform.

This project strengthened my practical experience
in frontend engineering, data visualization,
AI-powered applications, and collaborative
software development.

## System Architecture

```mermaid
flowchart TD
    A[Procurement Dataset] --> B[Data Ingestion]
    B --> C[DuckDB Analytics Engine]
    C --> D[Benchmarking and Business Rules]
    D --> E[FastAPI Backend]
    E --> F[React and TypeScript Frontend]
    E --> G[LLM Assistant]
    G --> H[Validated SQL and Responses]
    H --> E
    F --> I[Analytics Dashboard]
    F --> J[Procurement Gate]
    F --> K[Negotiation Agent]
    F --> L[Opportunity Analysis]
```

## Technology Stack

| Layer | Technologies |
|---|---|
| Programming | Python, TypeScript |
| Frontend | React 18, Vite |
| UI Design | Tailwind CSS |
| Data Visualization | Recharts |
| Data Fetching | React Query |
| Animation | Framer Motion |
| Backend | FastAPI, Uvicorn |
| Analytics Database | DuckDB |
| Data Processing | Pandas, OpenPyXL |
| Generative AI | Groq, GPT-OSS |
| Information Retrieval | TF-IDF, RAG |
| Document Processing | Gemini, Azure Document Intelligence |
| Deployment | Render |
| Version Control | Git, GitHub |

## Engineering Highlights

- Data-grounded financial calculations.
- Deterministic pricing and benchmarking logic.
- SQL-based analytical metrics.
- AI-generated narratives grounded in computed results.
- Read-only SQL execution and query validation.
- Automated testing and quality assurance.
- Cached responses for selected offline functionality.
- Bilingual Arabic and English support.
- Responsive interface and accessibility considerations.
- Human-in-the-loop purchasing decisions.

## Development Team

| Team Member | Responsibility |
|---|---|
| Omar Al-Olabi | Team Lead and API Development |
| Fahad Alamoudi | Analytics Engine and Technical Development |
| Talal Bajasair | Frontend Development and Bilingual UI |

Developed collaboratively during the
PIF Innovate Hackathon 2026.

## Repository Notice

This public repository is a portfolio showcase
for the RASHEED project.

The original source code is maintained in a private
GitHub repository to protect the project's
intellectual property and confidentiality.

This showcase highlights the project's objectives,
features, technologies, analytical outcomes,
and my personal contributions.

The original source code, datasets, confidential
materials, and internal documentation are not
included in this public repository.

RASHEED is a hackathon prototype and is not
presented as a production-ready procurement system.

---

### RASHEED | رشيد

Smarter Spending. Better Decisions.

Built collaboratively by Team RASHEED.
