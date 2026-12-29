# Enron Email Network Analysis

> **Academic Research & Data Science Project** — Quantitative Social Network Analysis (SNA) of internal corporate email communications in the Enron Corporation corpus (1998–2002), examining weekly collaborator interaction intensity, frequent dyads (*binômes*) and triads (*trinômes*), structural brokerage via betweenness centrality, and higher-order group connectivity.

[![Python](https://img.shields.io/badge/Python-3.x-3776AB?logo=python&logoColor=white)](https://www.python.org/)
[![Jupyter](https://img.shields.io/badge/Jupyter-Notebooks-F37626?logo=jupyter&logoColor=white)](https://jupyter.org/)
[![NetworkX](https://img.shields.io/badge/NetworkX-Graph_Analysis-2D7F9D)](https://networkx.org/)
[![Dataset](https://img.shields.io/badge/Dataset-CMU_Enron_Corpus_(2015)-4B5563)](https://www.cs.cmu.edu/~enron/)

---

## Abstract

Corporate email archives provide an empirical record of informal organizational structure, cross-departmental coordination, and information brokerage. This academic project analyzes the **CMU/CALO Enron Email Dataset** (`enron_mail_20150507.tar.gz`) through a two-part computational pipeline implemented in Python (`pandas`, `numpy`, `networkx`, `matplotlib`, `seaborn`).

- **Part 1 (`partie_1_projet_bc_cc.ipynb`)** ingests raw sent-folder messages, parses RFC-style email headers (`Date`, `From`, `To`, `Cc`, `Bcc`, `X-From`, `X-To`), normalizes collaborator identities, and quantifies (i) weekly communication intensity per employee (**Q1.1**), (ii) strongly coupled collaborator pairs or *binômes* exceeding 5 messages/week (**Q1.2**), and (iii) higher-order frequent triads or *trinômes* constructed via Apriori-style pair merging (**Q1.4**).
- **Part 2 (`partie_2_de_projet_bc_cc.ipynb`)** models internal email exchanges as an undirected communication network $G = (V, E)$, computes normalized node degree and **betweenness centrality** (**Q2.1**), evaluates their empirical correlation ($r = 0.9522$ across 6,547 nodes), computes **SimRank** structural similarity, and lifts centrality analysis to a **higher-order *binôme*-overlap graph** $G_{\text{binôme}}$ (**Q2.2**) to identify pairs acting as organizational bridges across functional clusters.

---

## Research Questions & Project Scope

The study addresses a structured sequence of French-language academic research questions on temporal communication patterns and graph centrality:

| Question | Original Research Question (FR) | English Summary | Implementation | Primary Output(s) | Status |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **Preproc.** | Extraction & nettoyage du corpus Enron | Sent-mail header parsing, temporal indexing, entity resolution | [`partie_1_projet_bc_cc.ipynb`](partie_1_projet_bc_cc.ipynb) (Cells 0–18) | [`cleaned_data`](cleaned_data) | Completed |
| **Q1.1** | *Pour chaque collaborateur au sein de l'entreprise, quel est en moyenne le nombre de ses interlocuteurs pendant une semaine de travail?* | Weekly average interlocutor/interaction rate per employee | [`partie_1_projet_bc_cc.ipynb`](partie_1_projet_bc_cc.ipynb) (Cells 19–28) | [`Q1_1.csv`](Q1_1.csv) | Implemented* |
| **Q1.2** | *Y a-t-il des binômes parmi les collaborateurs d'Enron et si oui lesquels?* | Identification of frequent collaborator pairs (*binômes*, $> 5$ msg/week) | [`partie_1_projet_bc_cc.ipynb`](partie_1_projet_bc_cc.ipynb) (Cells 29–35) | [`Q1_2.csv`](Q1_2.csv) | Completed |
| **Q1.3** | *(Referenced in Q1.4 heading)* | Temporal/structural follow-up on *binômes* | — | — | Not included |
| **Q1.4** | *Mêmes questions que 1.2 et 1.3 en remplaçant binôme par trinôme, par groupe de 4, 5, ...* | Extension to frequent *trinômes* (and $k$-groups, $k \ge 4$) | [`partie_1_projet_bc_cc.ipynb`](partie_1_projet_bc_cc.ipynb) (Cells 36–43) | [`Q1_2_3_.csv`](Q1_2_3_.csv) | Partial ($k = 3$) |
| **Q2.1** | *Pour chaque collaborateur d'Enron, quel est en moyenne son indice de betweenness centrality pendant une semaine de travail?* | Individual betweenness centrality, degree correlation, and SimRank | [`partie_2_de_projet_bc_cc.ipynb`](partie_2_de_projet_bc_cc.ipynb) (Cells 13–33) | [`Q2_1.csv`](Q2_1.csv), [`Q2_1_betweenness.csv`](Q2_1_betweenness.csv) | Implemented* |
| **Q2.2** | *Même question que 2.1 en remplaçant un collaborateur par un binôme, un trinôme, un groupe de 4, 5, ...* | Betweenness centrality on the higher-order *binôme*-overlap graph | [`partie_2_de_projet_bc_cc.ipynb`](partie_2_de_projet_bc_cc.ipynb) (Cells 34–42) | Notebook Cell 38 output* | Partial ($k = 2$) |

*\*See [Reproducibility, Audit & Limitations](docs/reproducibility_and_limitations.md) for important methodological nuances (e.g., row-count vs. unique-interlocutor estimator in Q1.1, static aggregate graph vs. weekly averaging in Q2.1/Q2.2, and inverted CSV headers in `Q2_1*.csv`).*

---

## Key Empirical Findings

All metrics below are verified directly against the committed repository datasets and saved notebook outputs (see [Results & Analysis](docs/results_and_analysis.md) for full tables and organizational interpretation):

- **Corpus Temporal Profile (`cleaned_data`)**: 154,226 directed recipient rows spanning **126,185 unique email files** from `1998-10-30` to `2002-07-12` (192 weeks), with **97.21%** of traffic occurring on Monday–Friday and peak activity concentrated in 2000 (62,643 rows) and 2001 (79,099 rows).
- **Weekly Activity per Collaborator (`Q1_1.csv`, $N = 6{,}576$)**: Highly right-skewed distribution ($\text{mean} = 1.34$, $\text{median} = 1.00$, $\text{SD} = 2.72$, $\max = 98.87$). The highest-volume accounts belong to Legal, Trading, Government Affairs, and Research hubs—led by **Kay Mann** (98.87), **Chris Germany** (60.98), **Jeff Dasovich** (59.74), **Vince J. Kaminski** (56.73), **Kate Symes** (47.71), and **Tana Jones** (45.80).
- **Frequent *Binômes* (`Q1_2.csv`, $N = 216$)**: 216 pairs exceed the $> 5$ messages/week threshold ($\text{mean} = 7.94$, $\text{median} = 6.80$, $\max = 26.00$ msg/week), led by **Kay Mann – Greg Krause** (26.00) and **Robin Rodrigue – Ryan Watt** (26.00).
- **Frequent *Trinômes* (`Q1_2_3_.csv`, $N = 291$)**: 291 triads exceed 5 messages/week ($\text{mean} = 10.19$, $\text{median} = 8.78$, $\max = 37.08$ msg/week), heavily concentrated around Enron's West Power scheduling and trading desk (e.g., **Kate Symes – Evelyn Metoyer – Kerri Thompson** at 37.08 msg/week).
- **Individual Betweenness Centrality (`Q2_1.csv`, $N = 6{,}547$; Notebook Cell 17)**: Normalized degree and normalized betweenness centrality exhibit a strong positive linear correlation (**Pearson $r = 0.9522$**). Top structural brokers in the saved centrality run include **Vince J. Kaminski** ($C_B = 0.0975$), **Jeff Dasovich** ($0.0972$), **Tana Jones** ($0.0840$), **Richard B. Sanders** ($0.0601$), and **Sara Shackleton** ($0.0559$).
- **Higher-Order *Binôme* Brokerage (Notebook Cell 38)**: The 216-*binôme* overlap graph comprises **618 non-loop edges** across **59 connected components** (largest component: 30 pairs; 31 isolated pairs). Only **27 of 216 pairs (12.5%)** possess non-zero betweenness centrality, led by **Kay Mann – Rhonda L. Denton** ($C_B = 0.00600$), **Carol St. Clair – Rhonda L. Denton** ($0.00522$), and **James D. Steffes – Jeff Dasovich** ($0.00309$).

![Normalized Degree vs. Normalized Betweenness Centrality](docs/assets/q2_1_degree_vs_betweenness.png)
*Figure 1: Scatter plot from `partie_2_de_projet_bc_cc.ipynb` (Cell 28) showing min–max normalized node degree ($x$-axis) versus min–max normalized betweenness centrality ($y$-axis) across 6,547 Enron network nodes ($r = 0.9522$).*

---

## Repository Structure

```text
Enron-email-data-analysis/
├── README.md                              # Project overview, findings, setup, and citation
├── partie_1_projet_bc_cc.ipynb            # Part 1: Parsing, cleaning, Q1.1, Q1.2 (binômes), Q1.4 (trinômes)
├── partie_2_de_projet_bc_cc.ipynb         # Part 2: CSV exports, Q2.1 (centrality, SimRank), Q2.2 (binôme graph)
├── cleaned_data                           # Preprocessed email edge list (CSV without extension; 154,226 rows)
├── Q1_1.csv                               # Q1.1 output: weekly average interaction rate per collaborator (6,576 rows)
├── Q1_2.csv                               # Q1.2 output: frequent collaborator binômes > 5 msg/week (216 rows)
├── Q1_2_3_.csv                            # Q1.4 output: frequent collaborator trinômes > 5 msg/week (291 rows)
├── Q2_1.csv                               # Q2.1 output: normalized degree & betweenness centrality (6,547 rows)
├── Q2_1_betweenness.csv                   # Byte-identical export of Q2_1.csv
├── Q2_1_betweenness_binome.csv            # Byte-identical export of Q2_1.csv (see audit notes)
└── docs/                                  # Comprehensive academic documentation suite
    ├── index.md                           # Documentation portal and pipeline architecture
    ├── problem_statement.md               # Research context, formal problem definition, and scope
    ├── methodology.md                     # Preprocessing, mathematical definitions, and complexity analysis
    ├── data_dictionary.md                 # Complete schemas, statistics, and lineage of all files
    ├── results_and_analysis.md            # Empirical tables, distributions, and SNA interpretation
    ├── reproducibility_and_limitations.md # Execution guide, code audit, data caveats, and future work
    ├── references.md                      # Academic bibliography and software citations
    └── assets/
        └── q2_1_degree_vs_betweenness.png # Embedded scatter plot extracted from Part 2 Cell 28
```

---

## Academic Documentation

Detailed documentation is organized in the [`docs/`](docs/index.md) directory:

1. [**Documentation Index & Pipeline Overview**](docs/index.md) — Navigation guide and end-to-end data/graph workflow diagram.
2. [**Problem Statement & Research Context**](docs/problem_statement.md) — Background on the Enron corpus, original French research questions, and study objectives.
3. [**Methodology & Mathematical Formulation**](docs/methodology.md) — Regex header extraction, entity canonicalization, formal estimators for Q1.1–Q2.2, and algorithmic complexity.
4. [**Data Dictionary & Artifact Lineage**](docs/data_dictionary.md) — Column-level specifications, descriptive statistics, and provenance of all datasets and intermediate pickle/JSON files.
5. [**Empirical Results & Network Analysis**](docs/results_and_analysis.md) — Full ranked tables, topological metrics, organizational interpretation, and visual analysis.
6. [**Reproducibility, Code Audit & Limitations**](docs/reproducibility_and_limitations.md) — Local/Colab setup instructions, documented bugs and CSV anomalies, methodological threats to validity, and future work.
7. [**Academic References**](docs/references.md) — Key literature on the Enron dataset, betweenness centrality, SimRank, and Python graph-analysis libraries.

---

## Quick Start & Reproducibility

### Prerequisites

The notebooks were originally authored in **Google Colab** using Python 3 and Google Drive storage (`/content/drive/MyDrive/`). To inspect or re-run them locally:

```bash
python3 -m venv .venv
source .venv/bin/activate
pip install pandas numpy networkx matplotlib seaborn jupyter
```

### Raw Dataset (Optional — Only for Re-running Part 1 Ingestion)

If you want to re-run raw archive parsing from scratch (`partie_1_projet_bc_cc.ipynb`, Cells 1–18), download the May 7, 2015 CMU Enron Email Corpus (`enron_mail_20150507.tar.gz`) from [CMU's Enron Dataset page](https://www.cs.cmu.edu/~enron/) and update the archive path in Cell 1.

### Important Execution Caveats

Before executing the notebooks unmodified, please review [`docs/reproducibility_and_limitations.md`](docs/reproducibility_and_limitations.md):
- Replace `/content/drive/MyDrive/...` paths with local repository paths and skip `google.colab.drive.mount(...)`.
- Remove the single-email debugging filter in `partie_1` Cells 4–5 (`maildir/bass-e/sent/9.`, `[:2]`).
- Fix the variable typo `binomses_mean` $\rightarrow$ `binomes_mean` in `partie_1` Cell 33 and the lowercase key check `'bcc'` $\rightarrow$ `'Bcc'` in Cell 6.
- Note that `Q2_1.csv`, `Q2_1_betweenness.csv`, and `Q2_1_betweenness_binome.csv` have **swapped column headers** (`betweenness_centrality_normalized` stores normalized degree, and `degree_normalized` stores normalized betweenness centrality) and identical contents.

---

## Citation

If you reference this project or its documentation in academic coursework or research, please cite both this repository and the canonical Enron corpus publication:

```bibtex
@misc{bouchachia2023enron,
  author       = {Bouchachia, Ayoub},
  title        = {Enron Email Data Analysis: Temporal Interaction Intensity, Frequent Collaborator Groups, and Betweenness Centrality},
  year         = {2023},
  publisher    = {GitHub},
  howpublished = {\url{https://github.com/Ayoub-BOUCHACHIA/Enron-email-data-analysis}}
}

@inproceedings{klimt2004enron,
  author    = {Klimt, Bryan and Yang, Yiming},
  title     = {The {Enron} Corpus: A New Dataset for Email Classification Research},
  booktitle = {Machine Learning: ECML 2004},
  series    = {Lecture Notes in Computer Science},
  volume    = {3201},
  pages     = {217--226},
  year      = {2004},
  publisher = {Springer},
  doi       = {10.1007/978-3-540-30115-8_22}
}
```

---

## Author

- **Ayoub BOUCHACHIA** — Project author ([GitHub](https://github.com/Ayoub-BOUCHACHIA/Enron-email-data-analysis))
