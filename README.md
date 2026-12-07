# LLMs for Automated ICD-10 Coding of Portuguese Obstetric Clinical Notes

This repository contains the data on ICD-10 code assignments, the experimental pipeline,
and the evaluation notebooks accompanying the paper:

**"Large Language Models for Automated ICD-10 Coding of Obstetric Clinical Notes in Portuguese: Comparison With Human Coders"**

Ricardo da Silva Santos, Murilo Gleyson Gazzola, Paulo Marcelino Figueira, Adriana Gomes Luz,
Rodolfo de Carvalho Pacagnella, Cristiano Torezzan

Preprint: https://doi.org/10.21203/rs.3.rs-8712058/v1

---

## 📌 Overview

Automated ICD-10 coding from free-text clinical notes remains challenging,
particularly in languages other than English. This work provides:

- A benchmark of five general-purpose LLMs and one fine-tuned variant on 1,117 obstetric discharge summaries in Brazilian Portuguese
- Evaluation at both the three-character category level and the full (leaf) level
- A controlled Portuguese → English translation experiment
- Contextualization of model performance against blinded clinician validation
- Bootstrap-based uncertainty estimation (95% confidence intervals)

All model calls used deterministic decoding (temperature = 0).

---

## 🧠 Models Evaluated

All models were accessed via vendor APIs (inference on June 10–11, 2025, UTC):

- GPT-4o
- GPT-4o-mini
- Sabiá-3.1
- DeepSeek-V3
- Gemini 1.5 Flash
- Fine-tuned GPT-4o-mini (specialist variant trained only on ICD-10 code–description pairs; no clinical notes were used for training)

Model outputs were constrained to JSON and validated with ICD-10 normalization and regex-based filtering.

---

## 📂 Repository Structure

```
Data/
  Data_LLMs_Processed.pkl     # ICD-10 codes per note: human reference + six model arms (no clinical text)
notebooks/
  llms_inference_pt.ipynb     # 1. LLM inference on Portuguese notes
  translate_notes.ipynb       # 2. Portuguese → English translation (Google Translate, GPT-4o-mini, Sabiá-3.1)
  llm_inference_en.ipynb      # 3. LLM inference on English-translated notes
  bootstrap_ci_pt.ipynb       # 4. Bootstrap 95% CIs, Portuguese condition
  bootstrap_ci_en.ipynb       # 5. Bootstrap 95% CIs, English condition
  EDA_Models.ipynb            # 6. Aggregation, tables, and figures
```

Google Translate achieved the best translation scores among the three engines and was adopted for the English-input experiment.

---

## 📊 Data

`Data/Data_LLMs_Processed.pkl` is a pandas DataFrame with **1,117 rows (one per discharge note)** and
**7 columns**, each holding a list of ICD-10 codes:

| Column | Content |
|---|---|
| `21. CID de Alta` | Human reference (gold standard) |
| `API GPT‑4o` | GPT-4o |
| `API GPT-Mini` | GPT-4o-mini |
| `API Maritalk` | Sabiá-3.1 |
| `API Deep-Seek` | DeepSeek-V3 |
| `API Gemini` | Gemini 1.5 Flash |
| `API modelo Tunado` | Fine-tuned GPT-4o-mini |

These code lists are sufficient to reproduce all precision, recall, F1, and bootstrap results reported in the paper.

```python
import pandas as pd

df = pd.read_pickle("Data/Data_LLMs_Processed.pkl")
print(df.shape)          # (1117, 7)
print(df.columns.tolist())
```

> Note: the GPT-4o column name uses a non-breaking hyphen (`‑`, U+2011). Select it via `df.columns`
> rather than typing the name manually.

---

## 📈 Evaluation and Statistics

- Task: multi-label ICD-10 assignment from full discharge notes
- Metrics: micro- and macro-averaged precision, recall, and F1-score
- Levels: three-character categories and full leaf-level codes
- Uncertainty: non-parametric bootstrap at the note level (10,000 resamples, 95% CI)
- Human benchmark: blinded clinician validation on a stratified subset of 315 notes (Wilson score intervals)

---

## 🔐 Data Availability and Ethics

The **clinical notes are not included** in this repository because they contain sensitive health
information. Only the ICD-10 code lists described above are distributed; they contain no clinical
text and no protected health information (PHI).

Running the inference and translation notebooks requires the original de-identified notes. Access may
be requested from the corresponding author, subject to approval by the Research Ethics Committee of
the University of Campinas (CEP-UNICAMP; approval number 7,446,157; CAAE: 86136424.6.0000.5404) and a
data use agreement.

---

## 📬 Contact

Ricardo da Silva Santos — ricardo.santos@ime.unicamp.br
