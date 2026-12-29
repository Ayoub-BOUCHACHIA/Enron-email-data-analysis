# Academic Documentation Index

Welcome to the academic documentation suite for the **Enron Email Network Analysis** project. These documents provide a complete, reproducible, and critically audited specification of the problem formulation, computational methodology, dataset schemas, empirical findings, and methodological limitations of the codebase.

---

## Reading Guide

| Document | Audience & Purpose | Key Topics Covered |
| :--- | :--- | :--- |
| [1. Problem Statement & Research Context](problem_statement.md) | Researchers, instructors, evaluators | Historical background of the Enron corpus, exact French/English research questions (Q1.1–Q2.2), and coverage matrix |
| [2. Methodology & Mathematical Formulation](methodology.md) | Methodologists, SNA practitioners | Header parsing, entity resolution, formal equations for weekly intensity, *binômes*, *trinômes*, betweenness centrality, SimRank, and complexity bounds |
| [3. Data Dictionary & Artifact Lineage](data_dictionary.md) | Data engineers, reproducibility reviewers | Schemas, data types, missing values, statistical summaries, and snapshot provenance for `cleaned_data` and all `Q*.csv` / `.p` / `.json` artifacts |
| [4. Empirical Results & Network Analysis](results_and_analysis.md) | Domain analysts, academic readers | Temporal traffic profile, top-ranked collaborators, frequent pairs and triads, degree–centrality correlation, and higher-order *binôme* bridge analysis |
| [5. Reproducibility, Code Audit & Limitations](reproducibility_and_limitations.md) | Reviewers, future contributors | Local/Colab execution steps, itemized audit of notebook bugs and CSV schema discrepancies, threats to validity, and roadmap for extensions |
| [6. Academic References](references.md) | Scholars, students | Primary citations for the Enron corpus, centrality theory, SimRank, and Python ecosystem libraries |

---

## End-to-End Computational Pipeline

The diagram below traces data flow across the two Jupyter notebooks, intermediate serialized artifacts (originally persisted to Google Drive), and the final analytical outputs committed in this repository.

```mermaid
flowchart TD
    RAW["Raw Archive: enron_mail_20150507.tar.gz (CMU May 2015)"] --> P1_INGEST["Part 1 (Cells 1-6): Sent-Folder Filtering & Header Regex Parsing"]
    P1_INGEST --> P1_CLEAN["Part 1 (Cells 7-18): Internal Filter, Self-Loop Removal, Name Canonicalization & ID Indexing"]
    P1_CLEAN --> CLEAN_CSV["cleaned_data (Preprocessed Edge List CSV)"]
    P1_CLEAN --> DICT_P["dict_id_name.p (ID-to-Name Mapping)"]

    CLEAN_CSV --> Q11["Part 1 (Cells 19-28): Q1.1 Weekly Collaborator Activity"]
    Q11 --> Q11_P["Q1_1.p -> Part 2 to_csv() -> Q1_1.csv (6,576 nodes)"]

    CLEAN_CSV --> Q12["Part 1 (Cells 29-35): Q1.2 Frequent Binomes (> 5 msg/wk)"]
    Q12 --> Q12_P["Q1_2.p -> Part 2 to_csv() -> Q1_2.csv (216 pairs)"]

    Q12_P --> Q14["Part 1 (Cells 36-43): Q1.4 Apriori-Style Trinomes (> 5 msg/wk)"]
    Q14 --> Q13_P["Q1_3.p -> Part 2 to_csv() -> Q1_2_3_.csv (291 triads)"]

    CLEAN_CSV --> P2_GRAPH["Part 2 (Cells 13-16): Undirected Graph G = (V, E)"]
    P2_GRAPH --> Q21_BC["Part 2 (Cells 17-30): Q2.1 Betweenness, Degree & Min-Max Normalization"]
    Q21_BC --> Q21_CSV["Q2_1.csv / Q2_1_betweenness.csv (6,547 nodes) & Scatter Plot"]
    P2_GRAPH --> Q21_SR["Part 2 (Cells 31-33): SimRank Structural Similarity"]
    Q21_SR --> SR_OUT["simrank_similarity.p / .json (Google Drive)"]

    Q12_P --> Q22["Part 2 (Cells 34-41): Q2.2 Binome-Overlap Graph & Group Betweenness"]
    Q22 --> Q22_OUT["Cell 38 Output (216 binomes, 27 non-zero bridges)"]
```

---

## Quick Links to Source Notebooks & Data

- **Notebooks**: [`partie_1_projet_bc_cc.ipynb`](../partie_1_projet_bc_cc.ipynb) | [`partie_2_de_projet_bc_cc.ipynb`](../partie_2_de_projet_bc_cc.ipynb)
- **Datasets**: [`cleaned_data`](../cleaned_data) | [`Q1_1.csv`](../Q1_1.csv) | [`Q1_2.csv`](../Q1_2.csv) | [`Q1_2_3_.csv`](../Q1_2_3_.csv) | [`Q2_1.csv`](../Q2_1.csv) | [`Q2_1_betweenness.csv`](../Q2_1_betweenness.csv) | [`Q2_1_betweenness_binome.csv`](../Q2_1_betweenness_binome.csv)
- **Root Overview**: [`README.md`](../README.md)
