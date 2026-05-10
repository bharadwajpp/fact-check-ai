# Claimed Contribution

This file states precisely what the project did and did not do, under the four required headings. No claims are made that go beyond what was actually implemented and observed.

---

## What We Reproduced

**1. The retrieve-then-NLI pipeline structure (from Wadden et al., 2020 / SciFact)**

We reproduced the two-stage fact-checking pipeline from SciFact: retrieve relevant evidence using a similarity search, then classify the (claim, evidence) pair using an NLI model. In the original SciFact work, a sparse or dense retriever is used to find relevant biomedical abstracts, and a BERT-based cross-encoder decides SUPPORT / CONTRADICT / NEI. We followed the same structure for the health task.

The reproduction is partial: we used a different retrieval corpus (PubHealth instead of SciFact's own abstracts), a different embedding model (multilingual E5-Base instead of SPECTER), and added a translation step at the front. The NLI fine-tuning on SciFact data is reproduced directly: batch size 8, learning rate 2×10⁻⁵, 3 epochs, with FP16 on GPU.

**2. The finding that language-family-specific models outperform massively multilingual ones for Indian language tasks (from Dhamecha et al., 2021)**

We reproduced this result directionally. MuRIL (17 Indic languages) fine-tuned on our news dataset achieves 76.4% accuracy and macro-F1 of 0.578. We did not run a controlled comparison against mBERT on the same dataset, so we cannot give a numerical reproduction of Dhamecha et al.'s exact improvement margins. The design choice is reproduced; the ablation comparing MuRIL vs mBERT side-by-side is not.

---

## What We Modified

**1. Corpus swap in the health pipeline**

The original SciFact pipeline retrieves from SciFact abstracts. We replaced this with PubHealth (~11,000 public health claims with journalist-written explanations), because PubHealth better matches the health misinformation domain we are targeting. The NLI models are still fine-tuned on SciFact data (same format), but the retrieval corpus is PubHealth.

**2. Added a Hinglish-to-English translation step**

The original pipelines (SciFact, PubHealth) assume English input. We added Llama-3.2-3B-Instruct as a preprocessing step to translate Hinglish input to English before retrieval. The model is loaded in 4-bit (via BitsAndBytes) to fit within 8 GB VRAM, then deleted to free memory before the next stage loads.

This is a practical engineering modification, not a novel research contribution. It addresses the specific constraint of our use case (Hinglish input) rather than improving the underlying method.

**3. Built a two-path lookup-then-classify pipeline for news**

For the news task we implemented a hybrid system: embed the incoming claim using a sentence encoder (paraphrase-multilingual-MiniLM-L12-v2), search a pre-built database of verified claims using L2 distance, and return the database label directly if a near-identical claim is found (L2 < 0.5). If no match is found, route to the fine-tuned MuRIL classifier. The retrieval-first path is motivated by the observation that viral fake news tends to be a rewording of already-debunked claims.

The individual components (sentence encoders, fine-tuned classifiers) are all existing tools. The two-path combination as applied to this specific news dataset is our engineering choice.

**4. Sequential model loading with explicit VRAM clearing**

Because the laptop GPU has only 8 GB VRAM and multiple large models are used in the health pipeline, each model (Llama, E5, NLI) is loaded, used, and then explicitly deleted with CUDA cache clearing before the next one is loaded. This is a practical adaptation to hardware constraints, not a research contribution.

---

## What Did Not Work

**1. The health pipeline performed near-randomly on the test set**

The best health system (PubMedBERT FT) achieved only 45% accuracy and macro-F1 of 0.207 on a 3-class problem (random chance is ~33%). RoBERTa FT reached 50% accuracy but F1 of 0.353. These numbers are low, and we identify several reasons:

- The test set has only 20 examples, so each wrong answer costs 5 percentage points. Conclusions are not statistically reliable at this scale.
- The evaluation script (`final_pipeline_evaluator.py`) bypasses retrieval entirely: it feeds the gold evidence explanation directly to the NLI model. What we measured is NLI quality given perfect evidence, not end-to-end pipeline performance.
- The NLI models are fine-tuned on SciFact (biomedical abstracts, expert language) and tested on PubHealth explanations (journalist language, general audience). This distribution mismatch likely hurts both models, with PubMedBERT showing overconfidence (69.4% mean confidence) with low F1, a sign it is very sure of wrong answers.
- Translation quality was never measured. The baseline (raw Hinglish, no translation) and RoBERTa+Translation scored the same accuracy (35%), which suggests the translation step is not providing a measurable benefit at this evaluation scale. We cannot say whether this is because translations are poor, the NLI model is the bottleneck, or the test set is too small to show a difference.

**2. The misleading class was nearly invisible to the news classifier**

The news classifier achieved F1 of only 0.08 on the *misleading* class (recall 0.05), meaning it almost never predicts misleading. The training data has 2,249 false examples vs 378 misleading — a ~6:1 imbalance — and the boundary between the two labels is genuinely ambiguous. We did not use class weighting, oversampling, or augmentation. This was a design omission.

**3. The retrieval path of the news pipeline was never evaluated separately**

The news pipeline has two paths: retrieval (return DB label if L2 < 0.5) and classification (MuRIL). The reported metrics come from training and validating MuRIL as a standalone classifier on the full dataset. We never measured how often the retrieval path fires, what its accuracy is, or whether the L2 < 0.5 threshold was calibrated appropriately. The two-path system was implemented but not properly evaluated end-to-end.

---

## What We Believe Is Our Contribution

We state these carefully. None of these are novel research results. They are undergraduate-level engineering and integration choices made under real constraints.

**1. A working Hinglish health-claim fact-checker running on consumer hardware**

We integrated Llama-3.2 (4-bit), multilingual E5-Base, FAISS, and a SciFact-fine-tuned cross-encoder into a single sequential pipeline that can accept a Hinglish health claim and return a verdict. The pipeline runs end-to-end on a laptop with 8 GB VRAM using sequential model loading. To our knowledge there is no prior published system that chains these specific components for the Hinglish health-claim task.

We cannot claim good performance: accuracy is 35–50% on a 20-item test. The contribution is the working system and the honest analysis of where it fails.

**2. A domain-specific application of Dhamecha et al.'s insight to fake news classification**

We applied MuRIL fine-tuning to a 5-class Hindi/Hinglish news fact-checking dataset (3,277 examples). The news pipeline achieves 76.4% accuracy and macro-F1 of 0.578. The majority-class (false) performance is solid (F1 0.83) and the true-class performance is strong (F1 0.88). The failure on minority classes is documented and attributed precisely to class imbalance, not to model capacity.

**3. Honest identification of evaluation gaps**

We explicitly document that: (a) health evaluation bypasses retrieval and uses gold evidence; (b) translation quality was never measured; (c) the news retrieval path was never isolated for evaluation; (d) the test set for health is too small for statistical conclusions. These are not contributions in a research sense, but they matter for an honest course submission and for anyone who might build on this work.
