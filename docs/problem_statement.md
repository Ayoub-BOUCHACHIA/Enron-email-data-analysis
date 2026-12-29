# Problem Statement & Research Context

## 1. Background: The Enron Email Corpus in Network Science

The **Enron Email Dataset**—originally collected and prepared by the CALO Project (SRI International) and released publicly by the Federal Energy Regulatory Commission (FERC) during its investigation into the 2001 collapse of the Enron Corporation—is one of the largest and most extensively studied real-world corpora of authentic organizational email communication (Klimt & Yang, 2004; Shetty & Adibi, 2004; Diesner et al., 2005).

Because corporate email logs record who communicates with whom and when, they provide a natural empirical foundation for **Social Network Analysis (SNA)** and **graph-theoretic organizational studies**. In particular, email graphs allow researchers to move beyond formal organizational charts and examine:

1. **Communication workload and ego-network breadth** — how many interlocutors or interactions employees sustain during a typical workweek.
2. **Cohesive micro-teams** — tightly coupled pairs (*binômes*), triads (*trinômes*), and larger working groups that communicate intensively over time.
3. **Information brokerage and structural bottlenecks** — which individuals and working groups sit on the shortest communication paths between otherwise separated parts of the organization, quantified via **betweenness centrality** (Freeman, 1977).

---

## 2. Formal Project Objectives

The project is organized as a two-part academic investigation—evident from the notebook filenames (`partie_1_projet_bc_cc.ipynb` and `partie_2_de_projet_bc_cc.ipynb`, where `bc_cc` denotes **B**etweenness **C**entrality / **C**c–Bcc email-network analysis or the course project identifier).

The overarching goal is to construct a clean internal communication dataset from the raw Enron maildir archive (`enron_mail_20150507.tar.gz`) and answer two families of quantitative research questions:

- **Part 1 (Q1.x): Temporal Activity & Cohesive Subgroup Mining** — Measuring weekly communication intensity at the individual level and mining high-frequency dyadic (*binôme*) and triadic (*trinôme*) communication subgroups.
- **Part 2 (Q2.x): Structural Centrality & Higher-Order Brokerage** — Computing betweenness centrality and structural similarity on the corporate communication graph, comparing degree centrality against betweenness centrality, and generalizing betweenness centrality from individual collaborators to frequent collaborator groups.

---

## 3. Exact Research Questions

The markdown headers in both notebooks preserve the original French academic problem specification. They are listed verbatim below alongside faithful English translations and the exact implementation status in this repository.

### Part 1 — Communication Intensity & Frequent Groups

| ID | Original French Prompt | English Translation | Implementation Coverage |
| :--- | :--- | :--- | :--- |
| **Q1.1** | *Pour chaque collaborateur au sein de l'entreprise, quel est en moyenne le nombre de ses interlocuteurs pendant une semaine de travail?* | For each collaborator within the company, what is the average number of their interlocutors during a workweek? | Implemented in [`partie_1_projet_bc_cc.ipynb`](../partie_1_projet_bc_cc.ipynb) (Cells 19–28); exported to [`Q1_1.csv`](../Q1_1.csv). *Note: implemented as weekly interaction-row count over active week span rather than distinct weekly interlocutors.* |
| **Q1.2** | *Y a-t-il des binômes parmi les collaborateurs d'Enron et si oui lesquels?* | Are there strongly paired collaborators (*binômes*) among Enron employees, and if so, who are they? | Implemented in [`partie_1_projet_bc_cc.ipynb`](../partie_1_projet_bc_cc.ipynb) (Cells 29–35) with an intensity threshold of $> 5$ messages/week; exported to [`Q1_2.csv`](../Q1_2.csv). |
| **Q1.3** | *(Implicitly referenced in Q1.4: "Mêmes questions que 1.2 et 1.3...")* | *(Typically a follow-up question on the temporal stability or characterization of detected binômes in the source assignment)* | Not explicitly present as a markdown heading or code section in the committed notebooks. |
| **Q1.4** | *Mêmes questions que 1.2 et 1.3 en remplaçant binôme par trinôme, par groupe de 4, 5, ...* | Same questions as 1.2 and 1.3, replacing *binôme* (pair) with *trinôme* (triad), group of 4, 5, ... | Implemented for **trinômes ($k = 3$)** in [`partie_1_projet_bc_cc.ipynb`](../partie_1_projet_bc_cc.ipynb) (Cells 36–43); exported to [`Q1_2_3_.csv`](../Q1_2_3_.csv). Groups of size $k \ge 4$ are not enumerated in the current codebase. |

### Part 2 — Graph Centrality & Structural Similarity

| ID | Original French Prompt | English Translation | Implementation Coverage |
| :--- | :--- | :--- | :--- |
| **Q2.1** | *Pour chaque collaborateur d'Enron, quel est en moyenne son indice de betweenness centrality pendant une semaine de travail?* | For each Enron collaborator, what is on average their betweenness centrality index during a workweek? | Implemented in [`partie_2_de_projet_bc_cc.ipynb`](../partie_2_de_projet_bc_cc.ipynb) (Cells 13–33) on the **static aggregate undirected graph** $G$ (rather than averaging per-week graphs), together with normalized degree comparison and `nx.simrank_similarity(G)`. Exported to [`Q2_1.csv`](../Q2_1.csv) and [`Q2_1_betweenness.csv`](../Q2_1_betweenness.csv). |
| **Q2.2** | *Même question que 2.1 en remplaçant un collaborateur par un binôme, un trinôme, un groupe de 4, 5, ...* | Same question as 2.1, replacing an individual collaborator with a *binôme*, a *trinôme*, a group of 4, 5, ... | Implemented for ***binômes* ($k = 2$)** in [`partie_2_de_projet_bc_cc.ipynb`](../partie_2_de_projet_bc_cc.ipynb) (Cells 34–41) via a *binôme*-overlap graph. Computed scores appear in Cell 38 output; higher-order $k \ge 3$ graphs remain future work. |

---

## 4. Scope Boundaries & Design Assumptions

To bound the analysis to genuine internal organizational communication, the study adopts several key modeling choices:

1. **Sent-folder deduplication**: Only folders named `_sent`, `_sent_mail`, `sent`, and `sent_items` are parsed from the maildir archive, mitigating duplicate counting of a single email stored in both the sender's sent box and every recipient's inbox.
2. **Internal corporate boundary (`@enron.com`)**: External correspondents (e.g., banks, law firms, regulators, media, personal accounts) are filtered out in Part 1 Cell 9 so that the resulting network reflects intra-firm Enron collaboration.
3. **Undirected symmetric communication**: For pair detection (Q1.2), triad detection (Q1.4), and centrality computation (Q2.1–Q2.2), communication between two employees is modeled symmetrically (combining `From -> To` and `To -> From` exchanges), treating email exchange as a mutual collaborative link.
4. **Metadata-only analysis**: Email subject lines and message bodies are discarded at the `X-FileName:` header delimiter; all inferences rely strictly on structural communication metadata (timestamps, sender/recipient headers, and resulting graph topology).

---

*Next: [Methodology & Mathematical Formulation](methodology.md)*
