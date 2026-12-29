# Reproducibility, Code Audit & Limitations

In keeping with open academic standards, this document provides (1) practical instructions to reproduce the environment and re-run the analysis locally or in Google Colab, (2) a transparent line-by-line audit of code bugs and dataset anomalies discovered in the existing repository artifacts, and (3) methodological limitations and concrete recommendations for future extensions.

---

## 1. Environment & Execution Guide

### 1.1 Software Dependencies
The notebooks rely solely on standard Python 3 scientific and graph-analytics libraries:

| Package | Role in Project | Used In |
| :--- | :--- | :--- |
| `pandas` | Tabular parsing, grouping, CSV I/O | `partie_1`, `partie_2` |
| `numpy` | Numerical arrays | `partie_1`, `partie_2` |
| `networkx` | Graph construction, betweenness centrality, SimRank | `partie_2` |
| `matplotlib` | Scatter plot rendering (Cell 28) | `partie_2` |
| `seaborn` | Plot theme styling | `partie_1`, `partie_2` |
| Python stdlib (`tarfile`, `re`, `datetime`, `math`, `json`, `pickle`) | Archive extraction, regex parsing, serialization | `partie_1`, `partie_2` |

Install locally in a virtual environment:

```bash
python3 -m venv .venv
source .venv/bin/activate
pip install pandas numpy networkx matplotlib seaborn jupyter
```

### 1.2 Adapting Google Colab Paths for Local Execution
Both notebooks were authored on **Google Colab** (with GPU runtime metadata, though all executed code is CPU-bound) and hardcode Google Drive paths (`/content/drive/MyDrive/...`):

1. Skip or comment out `from google.colab import drive; drive.mount('/content/drive')` (`partie_1`, Cell 2).
2. Download `enron_mail_20150507.tar.gz` from [CMU's Enron Dataset archive](https://www.cs.cmu.edu/~enron/) if re-running Part 1 from raw emails, and replace `/content/drive/MyDrive/` with a local directory path (e.g., `./` or `./artifacts/`).
3. Apply the code-audit fixes enumerated in §2 below before executing end-to-end.

---

## 2. Technical Audit of Committed Notebooks & Outputs

A thorough static inspection of both notebooks and cryptographic/statistical validation of all CSV files identified the following discrepancies. They are documented verbatim here so downstream researchers do not misinterpret the committed artifacts.

### 2.1 Debugging Filter Left Active in Part 1 Ingestion
- **Location**: [`partie_1_projet_bc_cc.ipynb`](../partie_1_projet_bc_cc.ipynb), Cell 4 & Cell 5.
- **Finding**: Cell 4 restricts extraction to a single message via `and str(member.name) == "maildir/bass-e/sent/9."`, and Cell 5 slices `data_simplified = data_simplified[:2]`.
- **Impact**: Running `partie_1` top-to-bottom as committed parses only 1 email (6 rows, visible in Cell 8/10/14) rather than the full Enron archive (187,428+ rows shown in Cell 16). To reproduce full ingestion, remove the `str(member.name) == ...` condition in Cell 4 and delete Cell 5.

### 2.2 Case-Sensitivity Bug Omitting `Bcc` Recipients
- **Location**: [`partie_1_projet_bc_cc.ipynb`](../partie_1_projet_bc_cc.ipynb), Cell 6.
- **Finding**: Cell 4 populates `dict_instance['Bcc']` (capital `B`), whereas Cell 6 checks `if 'bcc' in example:` (lowercase `b`).
- **Impact**: Despite `BCC_CONTENT = True` in Cell 3, `Bcc` recipients are silently skipped during DataFrame unfolding. (`Cc` is unaffected because both cells use `'Cc'`.)

### 2.3 Undefined Variable Typo in Q1.2 Loop
- **Location**: [`partie_1_projet_bc_cc.ipynb`](../partie_1_projet_bc_cc.ipynb), Cell 33.
- **Finding**: `binomes_mean = {}` is initialized, followed by `if (binome[1], binome[0]) not in binomses_mean:` (extra `s`).
- **Impact**: Raises `NameError: name 'binomses_mean' is not defined` if re-executed without correction.

### 2.4 Estimator vs. Research Question Gap in Q1.1
- **Location**: [`partie_1_projet_bc_cc.ipynb`](../partie_1_projet_bc_cc.ipynb), Cell 21.
- **Finding**: `mean(person_id, dataFrame)` groups incident rows by `week` and sums `.size()`, then divides by `last_week - first_week` (when active in $> 1$ week).
- **Impact**:
  1. Counts **total weekly directed email rows** (including multiple messages to the same colleague in the same week) rather than **distinct weekly interlocutors** (`nunique()` of counterpart IDs per week).
  2. Dividing by `last_week - first_week` undercounts the inclusive calendar span by 1 week (e.g., an employee active in week 10 and week 11 has span denominator `1` instead of `2`), inflating scores for short-lived accounts.
  3. Calendar-span averaging treats inactive gap weeks as zero-activity weeks, which depresses means for employees with long hiatuses compared to averaging over active weeks only.

### 2.5 Static Aggregate Graph Instead of Weekly-Averaged Betweenness (Q2.1 & Q2.2)
- **Location**: [`partie_2_de_projet_bc_cc.ipynb`](../partie_2_de_projet_bc_cc.ipynb), Cells 16–17 & 35–38.
- **Finding**: Both Q2.1 and Q2.2 ask for average betweenness centrality *during a workweek* (*"pendant une semaine de travail"*), but the implementation builds a single **static, unweighted aggregate graph** across the entire multi-year observation period rather than constructing per-week snapshots $G_w = (V_w, E_w)$ and averaging $C_B^{(w)}(v)$ across weeks $w$.
- **Impact**: The resulting scores represent **global cumulative brokerage** over 1998–2002 rather than typical single-week brokerage (which is generally lower and more localized due to sparser weekly subgraphs).

### 2.6 Swapped Column Headers in `Q2_1*.csv`
- **Location**: [`partie_2_de_projet_bc_cc.ipynb`](../partie_2_de_projet_bc_cc.ipynb), Cells 27 & 30; files [`Q2_1.csv`](../Q2_1.csv), [`Q2_1_betweenness.csv`](../Q2_1_betweenness.csv), [`Q2_1_betweenness_binome.csv`](../Q2_1_betweenness_binome.csv).
- **Finding**: Cell 27 assigns `x_data` = normalized degree and `y_data` = normalized betweenness centrality, but Cell 30 labels `x_data` as `betweenness_centrality_normalized` and `y_data` as `degree_normalized`, and omits node IDs/names.
- **Impact**: Any downstream consumer reading these CSVs by column name will read degree as betweenness and vice versa. See [Data Dictionary §3.5](data_dictionary.md#35-q2_1csv-q2_1_betweennesscsv-and-q2_1_betweenness_binomecsv) for algebraic verification.

### 2.7 Overwritten Q2.2 Export & Indexing Bug
- **Location**: [`partie_2_de_projet_bc_cc.ipynb`](../partie_2_de_projet_bc_cc.ipynb), Cells 35, 39, 40, and 41.
- **Finding**:
  1. Cell 35 constructs `edges_my_binomes` without `idx_1 != idx_2`, adding 216 self-loops `(b, b)` to $G_{\text{binôme}}$ (benign for `nx.betweenness_centrality`, which ignores self-loops, but inflates raw edge count from 618 to 834).
  2. Cell 39 calls `to_csv(betweenness_centrality_binomes)`, which writes to `betweenness_centrality_for_binome.csv` on Google Drive (not committed).
  3. Cell 40 then writes the old Q2.1 arrays `x_data` and `y_data` to `Q2_1_betweenness_binome.csv`, making all three `Q2_1*.csv` files byte-for-byte identical (SHA-256 `2a81ffc9...`).
  4. Cell 41 iterates `for node in nodes:` (integer collaborator IDs from Q2.1) to index `betweenness_centrality_binomes` (keyed by 2-tuples `(id1, id2)`), which raises `KeyError` upon execution.

### 2.8 Dataset Snapshot Version Drift
- **Finding**: Three slightly different preprocessing states are visible across the committed repository:
  1. **`cleaned_data`** (committed): 154,226 rows, **14,287 person IDs**, mixed-case/unsorted names (`Mark`, `Shari Stack`), includes external recipients (38,581 non-`@enron.com` `To` rows) and 696 self-emails (`From == To`), integer `date_id`.
  2. **`Q1_1.csv`, `Q1_2.csv`, `Q1_2_3_.csv`, and `partie_2` Cell 17 / Cell 38**: **6,576 person IDs**, lowercased and alphabetically token-sorted canonical names (`kay mann`, `j kaminski vince`), `@enron.com`-only internal filter applied.
  3. **`Q2_1.csv` and `partie_2` Cell 23**: **6,547 person IDs**, with integer IDs shifted by ~2–7 positions relative to the 6,576-ID run (e.g., Vince Kaminski shifts from ID `4205` to `4212`, Tana Jones from `4694` to `4698`, Jeff Dasovich from `2481` to `2479`).

---

## 3. Methodological Threats to Validity

Beyond implementation details, researchers interpreting these results should account for inherent domain limitations of the Enron corpus and graph modeling choices:

1. **Custodian Sampling Bias**: The FERC corpus captures complete mail folders for only ~150 core Enron custodians. Sent-folder-only ingestion amplifies the degree and activity of these ~150 custodians relative to thousands of other Enron employees who appear solely as recipients.
2. **Entity Resolution Noise**: Token-sorting display names (`" ".join(sorted(...))`) resolves `"Last, First"` vs. `"First Last"` permutations, but remains vulnerable to middle-initial variations (`"jeff dasovich"` vs. `"dasovich enron jeff sf"`), nicknames, typos, and multi-person parsing artifacts (e.g., ID `11` in `partie_2` Cell 6 concatenates an entire distribution list of ~45 names into a single pseudo-node).
3. **Unweighted & Undirected Graph Abstraction**: Projecting all communications onto a binary undirected edge removes message frequency weights, directional asymmetry (broadcast announcements vs. reciprocal dialogue), and temporal ordering (causally invalid shortest paths where an edge from 2001 precedes an edge from 1999).
4. **Open-Wedge vs. Closed-Clique Triads**: In Q1.4, joining pairs on a shared member permits star-shaped 2-paths $(A\text{--}B, B\text{--}C)$ where $A$ and $C$ rarely or never email each other directly; a high volume between $A$–$B$ and $B$–$C$ alone can push the triad above 5 messages/week.
5. **SimRank Scalability & Post-Processing**: While `nx.simrank_similarity(G)` is invoked in `partie_2` Cells 31–33, its outputs are not committed and no clustering or similarity ranking analysis is performed on the resulting matrix.

---

## 4. Recommended Future Work

To extend this academic project into a publication-ready empirical study:

- **True Weekly-Averaged Metrics**: Implement distinct weekly interlocutor counts (`groupby(['week'])['interlocutor'].nunique()`) for Q1.1, and compute per-week graph snapshots $\{G_w\}_{w=0}^{191}$ to derive genuine weekly-averaged betweenness centrality $\frac{1}{|W(v)|} \sum_{w \in W(v)} C_B^{(w)}(v)$ alongside longitudinal centrality trajectories across the 2000–2001 Enron crisis.
- **Complete Q1.3, $k$-Groups ($k \ge 4$), and Higher-Order Centrality**: Add temporal stability analysis for *binômes* (Q1.3), generalize candidate mining using strict $k$-clique or $k$-core cohesion criteria for $k = 4, 5$, and extend Q2.2 to *trinôme*-overlap graphs and **group betweenness centrality** (Everett & Borgatti, 1999).
- **Email-Address-Anchored Entity Resolution**: Deduplicate identities primarily by normalized `@enron.com` email address (augmented with canonical alias tables) before graph construction to eliminate distribution-list pseudo-nodes and middle-initial splits.
- **Vectorized Pipeline & Reproducible Packaging**: Refactor the `.iterrows()` loops into vectorized `pandas` operations, parameterize file paths via CLI/config files, commit a deterministic `cleaned_data` + `dict_id_name` pair, and fix the `Q2_1.csv` column header swap and Q2.2 export.

---

*Previous: [Empirical Results & Network Analysis](results_and_analysis.md) | Next: [Academic References](references.md)*
