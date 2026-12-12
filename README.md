# DominoAI- A multi-hop RAG-powered change impact and risk intelligence platform for enterprise GRC

**Aim** : Developed a multi-hop RAG-powered GRC intelligence platform leveraging LLM-based reasoning, hybrid retrieval and dependency analysis to identify cascading risks, policy contradictions and regulatory compliance gaps across enterprise documentation.

## How DominoAI fits into GRC

## Governance, Risk & Compliance

<table>
  <tr>
    <td width="33%" valign="top">
      <h3>🏛️ Governance</h3>
      Identify how policy changes affect internal processes,
      responsibilities and organizational controls.
    </td>
    <td width="33%" valign="top">
      <h3>🛡️ Risk</h3>
      Discover downstream risks, operational dependencies
      and potential unintended consequences.
    </td>
    <td width="33%" valign="top">
      <h3>📋 Compliance</h3>
      Identify potentially affected regulatory requirements,
      controls and compliance gaps.
    </td>
  </tr>
</table>

### Example use case
Imagine a new data protection requirement mandates that customer records must be stored within national borders.
DominoAI retrieves relevant regulatory documents, corporate policies, vendor agreements and technical documentation to generate an impact map.

<img width="517" height="282" alt="image" align="center" src="https://github.com/user-attachments/assets/f23c6f01-5088-47b2-866e-a1fb98996194" />

## Features

<img width="613" height="243" alt="image" src="https://github.com/user-attachments/assets/fdcc356d-6de5-4dd2-ac4d-54a329ecec32" />

## Why the RAG architecture is interesting
Unlike conventional RAG, where retrieval happens primarily in response to the original question, DominoAI performs iterative retrieval to investigate downstream consequences.

<img width="575" height="543" alt="image" align="center" src="https://github.com/user-attachments/assets/929b7654-500c-4f9d-9d44-2863b2b0b819" />

**Contains:** 
- Multi-hop RAG and iterative retrieval
- LLM reasoning and query decomposition
- Hybrid search and reranking
- Structured LLM outputs
- Graph visualization
- Evidence verification and hallucination mitigation
- Domain-specific RAG evaluation


## System Architecture

```mermaid
flowchart TD

    A[External GRC Frameworks] --> C[Document Ingestion]
    B[Enterprise Policies] --> C

    C --> D[Chunking and Metadata]
    D --> E[Embeddings and Vector DB]

    F[User Proposes Organizational Change] --> G[LLM Query Decomposition]

    E --> H[Hybrid Retrieval and Reranking]
    G --> H

    H --> I[Change Impact Analyzer]
    I --> J[Multi-hop Risk Discovery]

    E --> K[Follow-up Evidence Retrieval]
    J --> K

    K --> L[Compliance Gap Detector]
    K --> M[Policy Contradiction Detector]

    L --> N[Evidence Validation]
    M --> N
    J --> N

    N --> O[AI Mitigation Advisor]
    O --> P[Impact Graph and GRC Report]
    P --> Q[Evaluation and Monitoring]

    classDef default fill:#E0F2FE,stroke:#B0D4E8,color:#005A91,stroke-width:1px,rx:10,ry:10;
```

## 🛠️ Tech Stack

| Category | Technologies |
|---|---|
| Programming Language | Python |
| Large Language Models | OpenAI API, Ollama |
| RAG Framework | LangChain |
| Multi-Hop RAG & Orchestration | LangGraph |
| Embedding Models | Hugging Face Sentence Transformers |
| Vector Database | Qdrant |
| Hybrid Retrieval | BM25, Semantic Vector Search |
| Reranking | BGE Cross-Encoder |
| Document Processing | PyMuPDF |
| Data Processing | Pandas, NumPy |
| Structured Outputs & Validation | Pydantic |
| Graph Construction | NetworkX |
| Backend & REST APIs | FastAPI |
| Frontend | Streamlit |
| Data Visualization | Plotly |
| Report Generation | ReportLab |
| RAG Evaluation | Ragas |
| Observability & Tracing | LangSmith |
| Testing | Pytest |
| Containerization | Docker |
| Version Control & CI/CD | Git, GitHub, GitHub Actions |

## 🧠 Core AI & Engineering Techniques

- Retrieval-Augmented Generation (RAG)
- Multi-Hop Retrieval and Reasoning
- Hybrid Search and Cross-Encoder Reranking
- LLM-Based Query Decomposition
- Semantic Chunking and Metadata Filtering
- Dense Vector Embeddings
- Structured LLM Outputs
- Evidence-Grounded Reasoning
- Natural Language Inference
- Cross-Document Contradiction Detection
- Compliance Gap Analysis
- Cascading Risk and Dependency Modelling
- Hallucination Mitigation and Citation Verification
- RAG Performance Evaluation

## 📚 Knowledge Base

- NIST Cybersecurity Framework (CSF)
- NIST AI Risk Management Framework (AI RMF)
- NIST SP 800-53 Security and Privacy Controls
- Publicly Available Enterprise Policies
- Corporate Governance and Risk Management Documents




