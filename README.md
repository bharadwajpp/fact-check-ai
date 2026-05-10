#  Multilingual Fact-Checking System

Fact verification for **Hinglish health claims** and **Hindi/Hinglish news** using transformer models, FAISS retrieval, and LLM-based translation.

## Results

| Task | Model | Accuracy | Macro-F1 |
|---|---|---|---|
| Health Claim Verification | RoBERTa FT + SciFact | 50% | 0.353 |
| News Classification | MuRIL FT (5 epochs) | **76.4%** | **0.578** |

## Tech Stack
MuRIL · RoBERTa · PubMedBERT · Llama-3.2-3B (4-bit) · FAISS · HuggingFace Transformers · PyTorch

## Structure
| Folder | Contents |
|---|---|
| `03_code/` | Source code for both pipelines |
| `04_data/` | Datasets and FAISS index files |
| `05_results/` | Full evaluation metrics and ablations |
| `06_demo/` | Demo instructions |
| `07_claims/` | Honest account of contributions and limitations |

## Setup
```bash
pip install -r 03_code/project1/requirements.txt  # Health pipeline
pip install -r 03_code/project2/requirements.txt  # News pipeline
```

## Details
See `03_code/project1/README.md` and `03_code/project2/README.md` for full documentation.
