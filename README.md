# DominoAI
*Every change has consequences.*

Multi-hop RAG-powered GRC intelligence platform. This starter covers Part 1, Day 1: document ingestion and exploratory analysis. No LLM key or GPU required yet.

## Local setup (macOS / VS Code)

Open this folder in VS Code. Install the Microsoft Python and Jupyter extensions. In the integrated terminal run:

```bash
python3 -m venv .venv
source .venv/bin/activate
python -m pip install --upgrade pip
python -m pip install -r requirements.txt
```

Python 3.11 is recommended. Download the following PDFs into `data/raw/frameworks/` using the exact filenames:

- [NIST Cybersecurity Framework 2.0](https://nvlpubs.nist.gov/nistpubs/CSWP/NIST.CSWP.29.pdf) → `nist_csf_2.pdf`
- [NIST AI Risk Management Framework](https://nvlpubs.nist.gov/nistpubs/ai/NIST.AI.100-1.pdf) → `nist_ai_rmf.pdf`
- [NIST SP 800-53](https://nvlpubs.nist.gov/NISTpubs/SpecialPublications/NIST.SP.800-53r5.pdf) → `nist_sp_800_53.pdf`

Open `notebooks/01_document_ingestion.ipynb`, select the `.venv` kernel and Run All. Inspect the inventory, extracted pages and word count plots. The notebook exports page-level JSONL and CSV statistics to `data/processed/`.

## Scope

NIST frameworks are guidance, not automatic legal obligations. PDF page numbers are physical 1-based page indices, not necessarily printed page labels. Table extraction and section/control-aware chunking will be addressed in Day 2. The framework PDFs are not bundled. Dependencies have not been installed or tested on your Mac. No API calls are made by this notebook.

## Next steps

Day 2: cleaning, control IDs, section-aware chunking, baseline comparison and validation. Part 2: embeddings, Qdrant, retrieval and LLM integration.
