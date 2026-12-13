# Automated Pipeline for Player Persona Generation from Behavioral Telemetry Using LLM

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/IzharFahriansyah/Automated-Pipeline-for-Player-Persona-Generation-from-Behavioral-Telemetry-Using-LLM/blob/main/Project_Zomboid_Preprocess_and_Player_Clustering_FIX.ipynb)
[![DOI](https://img.shields.io/badge/DOI-10.1109%2FICoSEIT71717.2026.11789982-blue)](https://doi.org/10.1109/ICoSEIT71717.2026.11789982)

An automated pipeline that turns raw player behavioral telemetry into structured, human-readable **player personas**. It combines unsupervised clustering with a prompt-engineered Large Language Model. *Project Zomboid* serves as the experimental case study.

This repository accompanies the paper **"Automated Pipeline for Player Persona Generation from Behavioral Telemetry Using Large Language Models"**, published in the proceedings of **ICoSEIT 2026** (IEEE), and the undergraduate thesis (Tugas Akhir) in Software Engineering at Telkom University.

---

## Overview

Building player personas by hand is slow and subjective. This pipeline automates the process end to end:

```
Behavioral telemetry logs
        │
        ▼
  Preprocessing & feature extraction (TF-IDF)
        │
        ▼
  Player clustering (K-Means, k = 4)
        │
        ▼
  Persona generation (Llama-3.3-70B via Groq LPU, prompt-engineered)
        │
        ▼
  Evaluation (BERTScore, Factual Consistency, Inter-cluster Distinctiveness)
```

1. **Preprocessing**: cleans the raw telemetry logs and represents player behavior with TF-IDF features.
2. **Clustering**: groups players into 4 behavioral segments with K-Means.
3. **Persona Generation**: summarizes each cluster and passes it to Llama-3.3-70B (served on Groq LPU) through a structured prompt, which produces one persona per cluster.
4. **Evaluation**: checks the generated personas for semantic quality, factual grounding, and how distinct they are from each other.

This work builds on the baseline of Rahardian et al. (2024).

---

## Results

| Metric | Score |
|---|---|
| BERTScore F1 (avg) | **0.8317** |
| Factual Consistency (C1) | **0.400** |
| Inter-cluster Distinctiveness | **0.4956** |

---

## Repository Structure

```
├── README.md
└── Project_Zomboid_Preprocess_and_Player_Clustering_FIX.ipynb   # full pipeline notebook
```

---

## How to Run

1. Open the notebook in Google Colab using the badge above.
2. Add your Groq API key to **Colab Secrets** (the key icon in the left sidebar) under the name `GROQ_API_KEY`, and turn on notebook access.
3. In the notebook, read the key with:
   ```python
   from google.colab import userdata
   GROQ_API_KEY = userdata.get('GROQ_API_KEY')
   ```
4. Upload or mount the telemetry dataset as described in the notebook.
5. Run all cells (**Runtime → Run all**).

> Do not hard-code API keys in the notebook.

---

## Tech Stack

- Python, Google Colab
- scikit-learn (TF-IDF, K-Means)
- Groq API with Llama-3.3-70B
- BERTScore for evaluation

---

## Citation

If you use this work, please cite:

> M. I. Fahriansyah, J. H. Husen, A. H. Prayogo and A. R. Faqih, "Automated Pipeline for Player Persona Generation from Behavioral Telemetry Using Large Language Models," *2026 4th International Conference on Software Engineering and Information Technology (ICoSEIT)*, Bandung, Indonesia, 2026, pp. 364–369, doi: [10.1109/ICoSEIT71717.2026.11789982](https://doi.org/10.1109/ICoSEIT71717.2026.11789982).

```bibtex
@INPROCEEDINGS{11789982,
  author={Fahriansyah, Muhammad Izhar and Husen, Jati H. and Prayogo, Ario H. and Faqih, Adam R.},
  booktitle={2026 4th International Conference on Software Engineering and Information Technology (ICoSEIT)},
  title={Automated Pipeline for Player Persona Generation from Behavioral Telemetry Using Large Language Models},
  year={2026},
  pages={364-369},
  doi={10.1109/ICoSEIT71717.2026.11789982}}
```

---

## Author

**Muhammad Izhar Fahriansyah**
Software Engineering, Telkom University, Bandung, Indonesia
GitHub: [@IzharFahriansyah](https://github.com/IzharFahriansyah)
