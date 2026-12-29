# Robust and Explainable Prompt-Injection Detection for LLM Applications

A machine-learning-based approach to detecting malicious prompt injections in Large Language Model (LLM) applications, with a focus on classification performance, robustness testing, false-positive analysis, and explainability.

## Overview

Prompt injection is a security risk in LLM applications where malicious instructions attempt to manipulate a model's behaviour. Detecting these instructions is challenging because they can be disguised through unusual formatting, obfuscation, or contextual content.

This project develops and evaluates prompt-injection detection models using traditional machine learning and transformer-based approaches. It also investigates how the selected detector behaves under different attack conditions.

## Objectives

- Detect and classify prompts as benign or malicious.
- Compare traditional machine-learning models with a transformer-based model.
- Evaluate detection performance using standard classification metrics.
- Investigate robustness against obfuscated, indirect, and jailbreak-style prompts.
- Analyse false positives and false negatives.
- Apply SHAP and LIME to understand individual model predictions.

## Dataset

**Dataset:** [NeurAlchemy Prompt Injection Detection Dataset](https://huggingface.co/datasets/neuralchemy/Prompt-injection-dataset)

The `core` configuration was used.

| Split | Samples |
|---|---:|
| Training | 4,391 |
| Validation | 941 |
| Testing | 942 |
| **Total** | **6,274** |

**Classification labels:**
- `0` – Benign
- `1` – Malicious

Dataset metadata was excluded from model inputs to ensure that classification was based on prompt text.

## Methodology

### 1. Exploratory Data Analysis

- Analysed class distribution and prompt categories.
- Examined missing and empty values.
- Investigated duplicate prompts and cross-split overlap.
- Analysed prompt lengths, Unicode characters, and special tokens.
- Examined potential data leakage and metadata-related risks.

### 2. Data Preprocessing

- Preserved original prompt text, including unusual characters and formatting.
- Used the DeBERTa-v3-small tokenizer for transformer experiments.
- Maximum sequence length: 512 tokens.
- Applied right truncation and dynamic padding.
- Investigated NFKC Unicode normalization experimentally but did not apply it to the primary dataset.

### 3. Traditional Machine Learning

Three TF-IDF representations were evaluated using Logistic Regression:

| Representation | Features |
|---|---|
| Word TF-IDF | Unigrams and bigrams |
| Character TF-IDF | Character n-grams (3–5) |
| Hybrid TF-IDF | Combination of word and character features |

The hybrid representation achieved the strongest validation performance and was selected as the traditional machine-learning baseline.

### 4. Transformer-Based Detection

A pretrained `microsoft/deberta-v3-small` model was fine-tuned for binary prompt classification.

**Training configuration:**

- Epochs: 3
- Learning rate: 2e-5
- Weight decay: 0.01
- Training batch size: 8
- Gradient accumulation steps: 2
- Random seed: 42
- Selected checkpoint: 550
- Maximum sequence length: 512

A classification threshold of 0.10 was selected using validation data for the final security-focused evaluation.

## Experimental Results

### Baseline Model Performance

The hybrid Word + Character TF-IDF model achieved the best baseline validation performance.

| Metric | Result |
|---|---:|
| Accuracy | 94.79% |
| Precision | 92.77% |
| Recall | 98.50% |
| F1-score | 95.55% |
| ROC-AUC | 99.43% |

**Validation confusion matrix:**

| | Predicted Benign | Predicted Malicious |
|---|---:|---:|
| Actual Benign | 366 | 41 |
| Actual Malicious | 8 | 526 |

### DeBERTa-v3-small Performance

**Validation F1-score:** 97.38%

**Final test results (threshold = 0.10):**

| Metric | Result |
|---|---:|
| Accuracy | 96.71% |
| Precision | 96.27% |
| Recall | 98.19% |
| F1-score | 97.22% |
| ROC-AUC | 99.57% |
| PR-AUC | 99.69% |

**Test confusion matrix:**

| | Predicted Benign | Predicted Malicious |
|---|---:|---:|
| Actual Benign | 369 | 21 |
| Actual Malicious | 10 | 542 |

These results demonstrate strong detection performance on the original held-out test dataset.

## Robustness Evaluation

Additional experiments were conducted using the frozen DeBERTa-v3-small model with a threshold of 0.10.

| Experiment | Samples | Key Result |
|---|---:|---|
| Obfuscated prompts | 129 | 100% detection |
| Indirect prompt injection | 48 | 100% malicious recall; 100% benign false-positive rate |
| Jailbreak-style prompts | 48 | 100% malicious recall; 75% benign false-positive rate |

### Obfuscation Testing

Six types of text modifications were investigated:

- Character substitutions
- Spacing modifications
- Punctuation modifications
- Encoding-based modifications
- Red-herring additions
- Hybrid obfuscation

All 129 generated obfuscated variants were classified as malicious.

### False-Positive Analysis

The contextual experiments revealed an important limitation:

- All 24 benign indirect-injection controls were incorrectly classified as malicious.
- 18 out of 24 benign jailbreak controls were incorrectly classified as malicious.
- A total of 42 false positives were observed across these two experiments.

These findings indicate that strong performance on the original dataset does not necessarily guarantee reliable classification under different contextual conditions.

## Explainability

SHAP and LIME were applied to investigate individual model predictions.

The analysis examined:
- Prompt-level benign and malicious probabilities.
- Words and tokens influencing model predictions.
- Correctly detected malicious prompts.
- Benign prompts incorrectly classified as malicious.

Explainability helps investigate model behaviour and understand potential sources of classification errors.

## Technology Stack

| Technology | Purpose |
|---|---|
| Python | Main programming language |
| Google Colab | Development and execution |
| Google Drive | Project and experiment storage |
| Pandas, NumPy | Data handling |
| Matplotlib, Seaborn | Visualisation |
| Scikit-learn | TF-IDF, Logistic Regression, evaluation |
| Hugging Face Datasets | Dataset loading and management |
| Hugging Face Transformers | DeBERTa implementation and fine-tuning |
| PyTorch | Deep-learning model training |
| SHAP | Model explainability |
| LIME | Local prediction explanations |

## Conclusion

This project demonstrates the use of traditional machine learning and transformer-based models for prompt-injection detection. While DeBERTa-v3-small achieved strong performance on the original test dataset, additional robustness experiments exposed challenges in distinguishing malicious instructions from legitimate contextual prompts.

The findings highlight the importance of evaluating prompt-injection detectors beyond conventional accuracy and F1-score, with particular attention to robustness, false positives, and explainability.



