# Claim Fact-Checker — Demo & Run Instructions

> MuRIL + NLI Retrieval-Augmented Verification Pipeline

------

## 1. How to Run

### Step 1 — Preprocess the Data

Run once before training. Merges and cleans both CSV sources into `final_dataset.csv`.

```bash
cd src
python preprocess.py
```

Expected output:

```
Saved: ../data/final_dataset.csv
Rows: <N>
```

------

### Step 2 — Train the Classifier

Fine-tunes MuRIL on the preprocessed data. GPU is strongly recommended.

```bash
python train_classifier.py
```

Trains for 5 epochs with cosine LR scheduling. The best checkpoint (by macro F1) is saved to `../models/muril/`. A per-class classification report is printed after each epoch.

> **Note:** Training takes ~30–90 minutes on a modern GPU. On CPU it may take several hours.

------

### Step 3 — Build the FAISS Index

Encode all claims and write the index to `../models/fact_index.faiss`:

```python
from sentence_transformers import SentenceTransformer
import faiss, pandas as pd, numpy as np

df = pd.read_csv('../data/final_dataset.csv')
model = SentenceTransformer('sentence-transformers/paraphrase-multilingual-mpnet-base-v2')
embs = model.encode(df['claim'].tolist(), show_progress_bar=True)
embs = embs / np.linalg.norm(embs, axis=1, keepdims=True)  # normalise

index = faiss.IndexFlatIP(embs.shape[1])
index.add(embs.astype('float32'))
faiss.write_index(index, '../models/fact_index.faiss')
```

------

### Step 4 — Run Interactive Inference

With the trained model and FAISS index in place:

```bash
python inference.py
```

Example session:

```
Enter claim: Modi sarkar ne 100 crore vaccine doses lagate hue record banaya

── Result ──────────────────────────────────────
  verdict              : true
  matched_claim        : <closest known claim>
  similarity           : 0.9134
  source               : PIB
  method               : nli+muril_agree
────────────────────────────────────────────────
```

Press `Ctrl+C` to exit.

------

## 2. Inference Logic (`predict_claim`)

| Step  | What happens                                                 |
| ----- | ------------------------------------------------------------ |
| **1** | **Exact match** — if the normalised claim string is found in the dataset, return the stored label immediately |
| **2** | **Retrieve top-K** — encode the claim with the sentence transformer and fetch the 5 most similar claims from FAISS |
| **3** | **Classify** — pass `[claim][SEP][top evidence]` through MuRIL to get `clf_pred` and `clf_conf` |
| **4** | **NLI vote** — if top similarity ≥ 0.45, run XLM-RoBERTa XNLI between each retrieved evidence and the input claim; votes are weighted by `similarity × NLI confidence` |
| **5** | **Fusion** — sum NLI and MuRIL weighted votes; highest-score verdict wins |
| **6** | **Fallback** — if similarity < 0.45 or NLI produced no confident match, return MuRIL prediction alone |

------

## 3. Output Fields

| Field           | Description                                             |
| --------------- | ------------------------------------------------------- |
| `verdict`       | Final label: `true` / `false` / `misleading` / `other`  |
| `matched_claim` | Closest claim retrieved from the dataset                |
| `similarity`    | Cosine similarity to the matched claim (0.0–1.0)        |
| `source`        | Data source of the matched claim (e.g. PIB, AltNews)    |
| `evidence`      | Supporting/contradicting evidence text from the dataset |
| `muril_pred`    | MuRIL-only prediction (fusion paths only)               |
| `muril_conf`    | MuRIL softmax confidence (fusion paths only)            |
| `nli_pred`      | NLI vote winner (fusion paths only)                     |
| `fusion_scores` | Per-verdict weighted scores used in fusion              |
| `method`        | How the verdict was reached (see below)                 |

### `method` values

- `exact_match` — direct dataset hit, no model inference needed
- `nli+muril_agree` — NLI and MuRIL agreed; combined score reported
- `nli_wins_fusion` — NLI outweighed MuRIL in the fusion vote
- `muril_wins_fusion` — MuRIL outweighed NLI in the fusion vote
- `classifier_only` — similarity too low for retrieval trust; MuRIL used alone

------

## 4. Troubleshooting

**Model not found** Run `train_classifier.py` from the `src/` directory. The model saves to `../models/muril/`.

**FAISS index not found** Run the index-building script in Step 3. The index must exist at `../models/fact_index.faiss` before launching inference.

**CUDA out of memory** Reduce `BATCH_SIZE` in `train_classifier.py` (e.g. 16 → 8). `gradient_accumulation_steps=2` keeps the effective batch size the same.

**NLI always abstaining** Lower `NLI_CONF_MIN` in `inference.py` (default `0.60`) if your data consistently scores below the threshold.

**Slow inference on CPU** XLM-RoBERTa-large is heavy on CPU. Swap the model in `nli_verifier.py` for a lighter one like `cross-encoder/nli-MiniLM2-L6-H768`.

------

## 5. Configurable Thresholds (`inference.py`)

| Constant            | Default | Effect                                                       |
| ------------------- | ------- | ------------------------------------------------------------ |
| `LOW_SIM_THRESHOLD` | `0.45`  | Below this cosine similarity, skip NLI and use classifier only |
| `TOP_K`             | `5`     | Number of nearest neighbours retrieved from FAISS for NLI voting |
| `NLI_CONF_MIN`      | `0.60`  | Minimum NLI confidence for a vote to count                   |