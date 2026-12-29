# Data Dictionary & Artifact Lineage

This document catalogs every dataset committed in the repository alongside the external source archive and intermediate Google Drive artifacts referenced in the notebooks. All row counts, column schemas, null counts, and summary statistics were verified directly against the committed files.

---

## 1. Inventory of Repository Data Files

| File | Format | Size | Rows (excl. header) | Columns | Research Question / Role |
| :--- | :--- | ---: | ---: | ---: | :--- |
| [`cleaned_data`](../cleaned_data) | CSV (no extension) | 22.10 MB | 154,226 | 12 | Preprocessed sent-email interaction table |
| [`Q1_1.csv`](../Q1_1.csv) | CSV | 192.62 KB | 6,576 | 4 | Q1.1 weekly activity per collaborator |
| [`Q1_2.csv`](../Q1_2.csv) | CSV | 20.98 KB | 216 | 7 | Q1.2 frequent collaborator *binômes* ($> 5$ msg/wk) |
| [`Q1_2_3_.csv`](../Q1_2_3_.csv) | CSV | 46.36 KB | 291 | 9 | Q1.4 frequent collaborator *trinômes* ($> 5$ msg/wk) |
| [`Q2_1.csv`](../Q2_1.csv) | CSV | 174.48 KB | 6,547 | 3 | Q2.1 normalized degree & betweenness centrality |
| [`Q2_1_betweenness.csv`](../Q2_1_betweenness.csv) | CSV | 174.48 KB | 6,547 | 3 | Byte-identical copy of `Q2_1.csv` |
| [`Q2_1_betweenness_binome.csv`](../Q2_1_betweenness_binome.csv) | CSV | 174.48 KB | 6,547 | 3 | Byte-identical copy of `Q2_1.csv` (export overwrite bug; see §5) |

---

## 2. External Source & Uncommitted Intermediate Artifacts

The following files are referenced in the notebooks under `/content/drive/MyDrive/` during Google Colab execution and are **not committed** to the repository (due to file size or intermediate serialization status):

| Referenced Path | Producer / Consumer | Format | Description |
| :--- | :--- | :--- | :--- |
| `/content/drive/MyDrive/enron_mail_20150507.tar.gz` | External (CMU) $\rightarrow$ `partie_1` Cell 1 | `.tar.gz` | Official May 7, 2015 release of the CMU/CALO Enron Email Dataset (~423 MB compressed) |
| `/content/drive/MyDrive/dict_id_name.p` | `partie_1` Cell 18 $\rightarrow$ `partie_2` Cell 4 | Python Pickle | Dictionary mapping canonical collaborator name (`str`) $\rightarrow$ integer ID (`int`) |
| `/content/drive/MyDrive/Q1_1.p` | `partie_1` Cell 27 $\rightarrow$ `partie_2` Cell 9 | Python Pickle | Dictionary `{id_person: mean_score}` serialized prior to `to_csv()` export |
| `/content/drive/MyDrive/Q1_2.p` | `partie_1` Cell 35 $\rightarrow$ `partie_2` Cell 10 | Python Pickle | Dictionary `{(id1, id2): weekly_mean}` for frequent *binômes* |
| `/content/drive/MyDrive/Q1_3.p` | `partie_1` Cell 43 $\rightarrow$ `partie_2` Cell 12 | Python Pickle | Dictionary `{(id1, id2, id3): weekly_mean}` for frequent *trinômes* |
| `/content/drive/MyDrive/simrank_similarity.p` | `partie_2` Cell 32 | Python Pickle | Nested dictionary of all-pairs SimRank similarity scores on $G$ |
| `/content/drive/MyDrive/simrank_similarity.json` | `partie_2` Cell 33 | JSON | JSON serialization of `simrank_similarity` |
| `/content/drive/MyDrive/betweenness_centrality_for_binome.csv` | `partie_2` Cell 8 & 39 | CSV | Intended `to_csv()` destination for Q2.2 *binôme* betweenness scores (not committed) |

---

## 3. Detailed Schemas of Committed Datasets

### 3.1 `cleaned_data`

- **Rows**: 154,226 directed recipient interactions across **126,185 unique email files** (`path_email`).
- **Temporal range**: `1998-10-30` to `2002-07-12` (192 distinct weeks, `week` $\in [0, 191]$).
- **Unique entities**: 259 unique `From` addresses; 12,823 unique `To` addresses; 335 unique `id-X-From`; 14,265 unique `id-X-To`; **14,287 unique person IDs** (`0` to `14286`); 27,515 unique directed ID pairs (27,005 unique undirected ID pairs).

| Column | Type | Nulls | Description & Example Values |
| :--- | :--- | ---: | :--- |
| `Unnamed: 0` | `int64` | 0 | Preserved pandas row index from pre-sort DataFrame (e.g., `18383`, `18100`) |
| `path_email` | `str` | 0 | Relative path inside Enron maildir archive (e.g., `maildir/taylor-m/sent/2.`). Folder breakdown: `sent` (70,340), `sent_items` (46,739), `_sent_mail` (36,135), `chris_stokley` (566), `_sent` (278), `deleted_items` (168) |
| `date` | `str` (ISO date) | 0 | Email calendar date `YYYY-MM-DD` (range `1998-10-30` to `2002-07-12`) |
| `day_name` | `int64` | 0 | Encoded day of week: `1`=Sun (3,088), `2`=Mon (31,365), `3`=Tue (32,903), `4`=Wed (31,525), `5`=Thu (29,089), `6`=Fri (25,034), `7`=Sat (1,222) |
| `From` | `str` | 0 | Sender email address (154,218 of 154,226 contain `@enron.com`) |
| `To` | `str` | 0 | Unfolded recipient email address (115,645 of 154,226 contain `@enron.com`) |
| `X-From` | `str` | 13 | Extracted sender display name (unnormalized case/order in this snapshot, e.g., `Mark`, `Shari Stack`) |
| `X-To` | `str` | 14 | Extracted recipient display name (unnormalized case/order in this snapshot) |
| `date_id` | `int64` | 0 | Integer elapsed days since `1998-10-30` (e.g., `0`, `1`) |
| `week` | `int64` | 0 | Integer week index $\lfloor \text{days} / 7 \rfloor$ since `1998-10-30` (`0`–`191`) |
| `id-X-From` | `int64` | 0 | Integer sender identifier mapped from `X-From` |
| `id-X-To` | `int64` | 0 | Integer recipient identifier mapped from `X-To` |

> **Snapshot Lineage Alert**: Comparing the committed `cleaned_data` file against the saved DataFrame previews in `partie_1` Cell 16 and `partie_2` Cell 3 reveals that the committed `cleaned_data` comes from an **earlier preprocessing snapshot** before three later refinements were applied in Google Drive: (1) filtering `To` to `@enron.com` only, (2) removing self-emails (`From == To`; 696 rows remain in committed `cleaned_data`, 605 with `id-X-From == id-X-To`), and (3) lowercasing/alphabetically token-sorting `X-From` and `X-To` (which reduced the vocabulary from 14,287 IDs down to 6,576 IDs in `Q1_1.csv` / `dict_id_name.p`). See [Reproducibility & Limitations](reproducibility_and_limitations.md#28-dataset-snapshot-version-drift) for full details.

---

### 3.2 `Q1_1.csv` (Weekly Activity per Collaborator)

- **Rows**: 6,576 (`id_person` `0` through `6575`).
- **Produced by**: `partie_1` Cells 21–27 (`Q1_1.p`) $\rightarrow$ `partie_2` Cells 8–9 (`to_csv()`).

| Column | Type | Description | Summary Statistics |
| :--- | :--- | :--- | :--- |
| `Unnamed: 0` | `int64` | Default pandas row index (`0`–`6575`) | — |
| `id_person` | `int64` | Collaborator integer ID from `dict_id_name.p` | Range: `0`–`6575` |
| `name_person` | `str` | Canonicalized (lowercased, token-sorted) collaborator name (`id=0` is empty string `""`) | 6,575 non-empty names |
| `mean_of_interlocutors` | `float64` | Estimator $\hat{\mu}_{\text{Q1.1}}(p)$: weekly average interaction-row count across active week span | Mean `1.34`, SD `2.72`, Min `0.02`, Q25 `0.33`, Median `1.00`, Q75 `1.65`, Max `98.87` |

---

### 3.3 `Q1_2.csv` (Frequent *Binômes*)

- **Rows**: 216 unordered collaborator pairs exceeding 5 messages/week.
- **Produced by**: `partie_1` Cells 31–35 (`Q1_2.p`) $\rightarrow$ `partie_2` Cell 10 (`to_csv()`, prior to Cell 8 being later edited for Q2.2).

| Column | Type | Description | Summary Statistics |
| :--- | :--- | :--- | :--- |
| `Unnamed: 0` | `int64` | Default pandas row index (`0`–`215`) | — |
| `id_person_1` | `int64` | First collaborator ID | — |
| `id_person_2` | `int64` | Second collaborator ID | — |
| `name_person_1` | `str` | Canonical name of collaborator 1 | e.g., `kay mann` |
| `name_person_2` | `str` | Canonical name of collaborator 2 | e.g., `greg krause` |
| `binome` | `str` | Stringified 2-tuple of `(name_person_1, name_person_2)` | e.g., `('kay mann', 'greg krause')` |
| `mean_of_message_per_week` | `float64` | Weekly average mutual exchanges $\hat{\mu}_{\text{pair}}(p_1, p_2) > 5$ | Mean `7.94`, SD `3.61`, Min `5.02`, Q25 `6.00`, Median `6.80`, Q75 `8.00`, Max `26.00` |

---

### 3.4 `Q1_2_3_.csv` (Frequent *Trinômes*)

- **Rows**: 291 collaborator triads exceeding 5 internal messages/week.
- **Produced by**: `partie_1` Cells 37–43 (`Q1_3.p`) $\rightarrow$ `partie_2` Cell 12 (`to_csv()`).

| Column | Type | Description | Summary Statistics |
| :--- | :--- | :--- | :--- |
| `Unnamed: 0` | `int64` | Default pandas row index (`0`–`290`) | — |
| `id_person_1`, `id_person_2`, `id_person_3` | `int64` | Sorted member IDs of the triad ($p_1 < p_2 < p_3$) | — |
| `name_person_1`, `name_person_2`, `name_person_3` | `str` | Canonical names corresponding to the three member IDs | — |
| `trinome` | `str` | Stringified 3-tuple of canonical names | e.g., `('evelyn metoyer', 'kate symes', 'kerri thompson')` |
| `mean_of_message_per_week` | `float64` | Weekly average intra-triad exchanges $\hat{\mu}_{\text{group}}(t) > 5$ | Mean `10.19`, SD `4.69`, Min `5.03`, Q25 `6.98`, Median `8.78`, Q75 `11.92`, Max `37.08` |

---

### 3.5 `Q2_1.csv`, `Q2_1_betweenness.csv`, and `Q2_1_betweenness_binome.csv`

- **Rows**: 6,547 nodes (corresponding to a 6,547-node iteration of the communication graph where $\max_v \deg(v) = 562$).
- **File identity verification**: All three files share the exact same SHA-256 cryptographic digest:
  ```text
  2a81ffc9fc4fc8b3734e361845faf0074e6ba483167f86bb8b22cd98a4a8b497
  ```
  Consequently, `Q2_1_betweenness_binome.csv` does **not** contain Q2.2 *binôme* centrality results (see Cell 40 of `partie_2`, which accidentally exported `x_data` and `y_data` from Q2.1).

| CSV Column Header | Type | **Actual Stored Metric** | Summary Statistics |
| :--- | :--- | :--- | :--- |
| `Unnamed: 0` | `int64` | Row index (`0`–`6546`), ordered by `nodes` list | — |
| `betweenness_centrality_normalized` | `float64` | **Min–max normalized node degree $\tilde{d}(v)$** *(swapped header!)* | Mean `0.00836`, SD `0.04539`, Median `0.0`, Q75 `0.00357`, Max `1.0` (3,154 non-zero) |
| `degree_normalized` | `float64` | **Min–max normalized betweenness centrality $\tilde{C}_B(v)$** *(swapped header!)* | Mean `0.00397`, SD `0.03437`, Median `0.0`, Q75 `0.00017`, Max `1.0` (2,352 non-zero) |

#### Algebraic Proof of Swapped Headers
In `partie_2` Cell 27, `x_data` appends `g_degree_normalized[node]` and `y_data` appends `betweenness_centrality_connection_normalized[node]`, yet Cell 30 constructs the DataFrame with `"betweenness_centrality_normalized": x_data` and `"degree_normalized": y_data`. Cross-checking Cell 23's raw degrees ($\max d = 562$, $\min d = 1$) against `Q2_1.csv` confirms the inversion to 6 decimal places:

- Row `4694` (degree `562`): $(562 - 1)/(562 - 1) = 1.000000 \equiv$ `betweenness_centrality_normalized` column.
- Row `4205` (degree `554`): $(554 - 1)/(562 - 1) = 0.985740 \equiv$ `betweenness_centrality_normalized` column.
- Row `2481` (degree `529`): $(529 - 1)/(562 - 1) = 0.941176 \equiv$ `betweenness_centrality_normalized` column.

---

*Previous: [Methodology & Mathematical Formulation](methodology.md) | Next: [Empirical Results & Network Analysis](results_and_analysis.md)*
