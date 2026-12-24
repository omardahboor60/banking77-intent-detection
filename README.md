# Customer Intent Detection in Banking Queries

Course project for Natural Language Processing (A0443404), Phase 2. The model reads a short banking question and predicts one of 77 intents.

## Results on the official test set (3,080 queries)

| Model | Accuracy | Macro F1 |
|---|---|---|
| Baseline: Bag-of-Words + Naive Bayes | 78.57% | 77.44% |
| TF-IDF (word + character n-grams) + Linear SVM | 91.01% | 91.02% |

## Run it

```
pip install -r requirements.txt
```

Open `02_Model_Code/NLP_Phase2_Model.ipynb` in Jupyter or VS Code and run all cells. It downloads the NLTK data it needs and takes about 1–2 minutes on a laptop CPU.

## Contents

- `02_Model_Code`: notebook, results file and figure
- `03_Dataset`: original data, and the preprocessed files the notebook creates

## Data

[BANKING77](https://github.com/PolyAI-LDN/task-specific-datasets) by PolyAI, licensed under CC BY 4.0. The `*_phase2.csv` files add preprocessed columns to the original data.

## AI use

The Phase 2 code was written with Claude Code (Anthropic).
