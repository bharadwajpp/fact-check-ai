# 🗂️ Monorepo: Two Fact-Checking Projects

This repository contains two independent but complementary NLP fact-checking systems. They share the same domain (health claims, Hinglish input) but differ in architecture, scope, and evaluation methodology.

---

## Projects at a Glance

| | Project 1 | Project 2 |
|---|---|---|
| **Name** | Multilingual Fact-Checker | ShieldHealth |
| **Input** | Hindi / English / code-mixed | Hinglish (translated on-the-fly) |
| **Core model** | MuRIL (fine-tuned) | PubMedBERT NLI (fine-tuned) |
| **Retrieval** | FAISS over custom dataset | FAISS over PubHealth (~9k records) |
| **Translation** | None | Llama-3.2-3B (4-bit quantized) |
| **Output** | true / false / misleading / other | TRUE / FALSE / UNCLEAR |
| **Has GUI** | No | Yes (Gradio) |
| **Ablation study** | No | Yes (4 models) |
| **Min VRAM** | ~6 GB | ~12 GB (Llama + NLI) |

---

## Repository Layout

```
.
├── README.md             ← you are here
│
├── project1/             ← Multilingual Fact-Checker (MuRIL + NLI Fusion)
│   ├── README.md
│   ├── requirements.txt
│   ├── configs/
│   │   ├── train_muril.yaml
│   │   └── inference.yaml
│   ├── scripts/
│   │   ├── preprocess.sh
│   │   ├── build_index.sh
│   │   ├── train.sh
│   │   ├── eval.sh
│   │   └── infer.sh
│   └── src/
│   │    ├── preprocess.py
│   │    ├── build_retriever.py
│   │    ├── train_classifier.py
│   │    ├── nli_verifier.py
│   │    ├── inference.py
│   │    └── utils.py
│   └── data/ 
│		├── data_description.md
│       ├── final_dataset.csv
│       ├── facts_merged_final.csv
│       └── factcheck_dataset_modified.csv
│
└── project2/             ← ShieldHealth (Hinglish → Llama → PubMedBERT)
   ├── README.md
   ├── requirements.txt
   ├── configs/
   │   ├── train_nli.yaml
   │   ├── pipeline.yaml
   │   └── evaluation.yaml
   ├── scripts/
   │   ├── build_index.sh
   │   ├── train_nli.sh
   │   ├── eval.sh
   │   ├── infer.sh
   │   └── demo.sh
   └── src/
   │    ├── medical_indexer.py
   │   ├── finetune.py
   │    ├── integrated_checker.py
   │    ├── research_evaluator.py
   │    ├── final_pipeline_evaluator.py
   │    └── GUI.py
   └── data/
   	   ├── data_description.md
       ├── test_set.json
       └── index/                ← PubHealth FAISS index
       └── SciFact/
           ├── claims_train.csv
           ├── claims_validation.csv
           └── corpus_train.csv
           
   
```

---

## Quickstart

### Project 1 — Multilingual Fact-Checker

```bash
python -m venv venv_p1 && source venv_p1/bin/activate
pip install -r project1/requirements.txt

bash project1/scripts/preprocess.sh
bash project1/scripts/build_index.sh
bash project1/scripts/train.sh
bash project1/scripts/eval.sh
bash project1/scripts/infer.sh
```

→ See **[project1/README.md](project1/README.md)** for full details.

---

### Project 2 — ShieldHealth

```bash
python -m venv venv_p2 && source venv_p2/bin/activate
pip install -r project2/requirements.txt
huggingface-cli login

bash project2/scripts/build_index.sh
bash project2/scripts/train_nli.sh
bash project2/scripts/eval.sh --mode simple
bash project2/scripts/infer.sh --claim "Haldi se cancer thik hota hai"
bash project2/scripts/demo.sh
```

→ See **[project2/README.md](project2/README.md)** for full details.

---

## Shared Hardware Requirements

Both projects were developed and tested on:
- **GPU**: NVIDIA RTX 4060 (8gb)
- **OS**: Linux (Fedora 43)
- **Python**: 3.10+
- **CUDA**: 12.1
