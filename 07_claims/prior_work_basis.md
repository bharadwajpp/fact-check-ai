# Prior Work Basis

This file lists every paper cited in the project and states precisely how it influenced the work. Papers are grouped by the role they played.

---

## Papers That Directly Shaped the System Design

### 1. Dhamecha et al. (2021) — *Role of Language Relatedness in Multilingual Fine-tuning of Language Models: A Case Study in Indo-Aryan Languages* (EMNLP 2021)

**What the paper shows:**  
Fine-tuning language models on a carefully selected subset of linguistically related languages (e.g., the Indo-Aryan family) outperforms fine-tuning on all available languages at once. For low-resource languages like Oriya and Punjabi, this targeted approach yielded up to 150% relative improvement over massively multilingual baselines. The key finding: more languages is not always better — relatedness matters.

**How it influenced this project:**  
This paper is the primary theoretical justification for choosing MuRIL over mBERT for the news classification task. mBERT is pre-trained on 104 languages, many of which are unrelated to Hindi/Hinglish. MuRIL is pre-trained on 17 Indic languages plus their Roman transliterations, making it more focused and, by the logic of Dhamecha et al., better suited to the target domain. The paper was studied as the main course reading and this design choice flows directly from it.

---

### 2. Wadden et al. (2020) — *Fact or Fiction: Verifying Scientific Claims* (EMNLP 2020) — SciFact

**What the paper shows:**  
Introduces the SciFact dataset (1,400 scientific claims paired with biomedical abstracts) and a retrieve-then-verify pipeline: retrieve relevant abstracts using a sparse or dense retriever, then run a BERT-based NLI model on the (claim, evidence) pair to predict SUPPORT, CONTRADICT, or NEI.

**How it influenced this project:**  
Two direct uses. First, SciFact is used as the fine-tuning dataset for both NLI models (RoBERTa-base and PubMedBERT). The task format — given a (claim, evidence sentence) pair, classify into three categories — matches the health pipeline's NLI step closely. Second, the retrieve-then-NLI pipeline structure is adopted directly: the health pipeline follows the same pattern (retrieve from PubHealth, then run NLI), with the corpus swapped and a translation step added at the front.

---

### 3. Kotonya & Toni (2020) — *Explainable Automated Fact-Checking for Public Health Claims* (EMNLP 2020) — PubHealth

**What the paper shows:**  
Introduces the PubHealth dataset: approximately 11,000 public health claims with journalist-written explanations and labels (true, false, mixture, unproven). The dataset covers health and medical topics and is designed for automated fact-checking.

**How it influenced this project:**  
PubHealth serves as the retrieval corpus for the health pipeline. The FAISS index is built over PubHealth's training split, embedding each claim together with its explanation. At inference time, the top-3 most similar PubHealth entries are retrieved and passed to the NLI model as evidence. The paper is not reimplemented — it is used purely as a data source.

---

## Papers Used as Infrastructure (Tools and Methods)

### 4. Khanuja et al. (2021) — *MuRIL: Multilingual Representations for Indian Languages*

**What the paper shows:**  
Introduces MuRIL, a BERT-based model pre-trained on 17 Indian languages and their transliterated Roman forms, specifically designed to handle Indian language NLP tasks including code-mixed text like Hinglish.

**How it influenced this project:**  
MuRIL is the backbone of the news classifier. It is fine-tuned for 5 epochs on the merged news dataset for 5-class classification. The choice of MuRIL over mBERT or XLM-R is directly motivated by Dhamecha et al.'s findings and MuRIL's Indic-specific pre-training.

---

### 5. Wang et al. (2024) — *Multilingual E5 Text Embeddings: A Technical Report*

**What the paper shows:**  
Describes the multilingual E5 family of embedding models, trained to produce semantically meaningful dense vectors for text across languages. E5 requires a `query:` prefix for query texts and a `passage:` prefix for documents, reflecting how the model was trained.

**How it influenced this project:**  
Multilingual E5-Base is the embedding model used to build the FAISS index over PubHealth and to encode translated health claims at query time. The `query:` / `passage:` prefix convention is followed as required.

---

### 6. Johnson et al. (2021) — *Billion-Scale Similarity Search with GPUs* — FAISS

**What the paper shows:**  
Introduces FAISS, a library for efficient similarity search over large collections of dense vectors. Supports inner-product and L2 search at scale.

**How it influenced this project:**  
FAISS is used as the vector index for the health pipeline (inner-product / cosine similarity search over PubHealth embeddings). The specific usage is standard: build an index offline, query it at runtime with an embedded claim.

---

### 7. Dettmers et al. (2023) — *QLoRA: Efficient Finetuning of Quantized LLMs* (NeurIPS 2023)

**What the paper shows:**  
Introduces 4-bit NormalFloat (NF4) quantisation and the QLoRA fine-tuning approach, enabling large language models to be run on consumer hardware with minimal quality loss. The BitsAndBytes library implements this quantisation.

**How it influenced this project:**  
The Llama-3.2-3B-Instruct model is loaded in 4-bit via BitsAndBytes (as described in QLoRA) to fit within the 8 GB VRAM budget of the project laptop. Without this, loading a 3B-parameter model in full precision (~12 GB) would be impossible on the available hardware. QLoRA fine-tuning is not performed — only the 4-bit inference quantisation is used.

---

### 8. He et al. (2021) — *DeBERTa: Decoding-Enhanced BERT with Disentangled Attention* (ICLR 2021)

**What the paper shows:**  
Introduces DeBERTa, a BERT variant that uses disentangled attention over content and position separately, achieving strong performance on NLU benchmarks.

**How it influenced this project:**  
The zero-shot NLI model used in the health pipeline is `cross-encoder/nli-deberta-v3-small`, a DeBERTa-based cross-encoder trained on NLI data. It is used off-the-shelf without any fine-tuning for the baseline health system. Fine-tuned versions of RoBERTa and PubMedBERT are used instead for the main system.

---

## Papers Studied for Context (Not Directly Used in Implementation)

### 9. Thorne et al. (2018) — *FEVER: A Large-scale Dataset for Fact Extraction and VERification* (NAACL 2018)

**What the paper shows:**  
Introduces FEVER, the first large-scale fact-checking dataset, where claims are verified against Wikipedia. Defines the SUPPORTED / REFUTED / NEI classification schema that most subsequent fact-checking work adopts.

**How it influenced this project:**  
Studied as background to understand the fact-checking task framing. SciFact and PubHealth both build on the FEVER paradigm. Not directly used in the implementation.

---

### 10. Touvron et al. (2023) — *Llama 2: Open Foundation and Fine-Tuned Chat Models*

**What the paper shows:**  
Describes the Llama 2 family of open-weight language models and their instruction-tuned variants (Llama 2-Chat).

**How it influenced this project:**  
Cited because Llama-3.2-3B-Instruct (the model actually used) is part of the Llama family. The paper provides the architectural and training context for why a Llama-family instruct model is suitable for the translation step. Llama 3.2 itself does not have a separate paper at the time of writing.
