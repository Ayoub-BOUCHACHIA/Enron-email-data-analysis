# Empirical Results & Network Analysis

This document synthesizes the empirical results produced by the project notebooks and committed datasets, providing quantitative summaries and organizational interpretation grounded in Enron's historical corporate structure.

---

## 1. Corpus Temporal Dynamics (`cleaned_data`)

Across the 154,226 directed recipient rows (126,185 unique sent emails) recorded in [`cleaned_data`](../cleaned_data) between `1998-10-30` and `2002-07-12`:

### 1.1 Annual Volume Trajectory

| Year | Directed Interaction Rows | Share of Corpus | Historical Enron Context |
| :---: | ---: | ---: | :--- |
| 1998 | 76 | 0.05% | Archive start (late Oct–Dec 1998) |
| 1999 | 4,573 | 2.97% | Early EnronOnline launch and trading expansion |
| 2000 | 62,643 | 40.62% | Peak growth & California energy crisis escalation |
| 2001 | 79,099 | 51.29% | California crisis climax, executive turnover, Chapter 11 bankruptcy (Dec 2, 2001) |
| 2002 | 7,835 | 5.08% | Post-bankruptcy wind-down and regulatory investigations |
| **Total** | **154,226** | **100.00%** | **192 active weeks (`week` 0–191)** |

Over **91.9%** of all logged email interactions occur during **2000–2001**, aligning with the well-documented peak-coverage window of the FERC Enron collection (Klimt & Yang, 2004).

### 1.2 Weekly Rhythm (Workweek Concentration)

| Day Code | Weekday | Interaction Rows | Share |
| :---: | :--- | ---: | ---: |
| 1 | Sunday | 3,088 | 2.00% |
| 2 | Monday | 31,365 | 20.34% |
| 3 | Tuesday | 32,903 | 21.33% |
| 4 | Wednesday | 31,525 | 20.44% |
| 5 | Thursday | 29,089 | 18.86% |
| 6 | Friday | 25,034 | 16.23% |
| 7 | Saturday | 1,222 | 0.79% |

Exactly **97.21%** of all email traffic (149,916 / 154,226 rows) takes place during the standard Monday–Friday business week, peaking mid-week on Tuesday (21.33%) and tapering modestly on Friday (16.23%). This strongly motivates the 5-messages/week threshold ($\approx 1$ message per business day) adopted in Questions 1.2 and 1.4.

---

## 2. Q1.1 — Individual Weekly Activity Distribution

Across the **6,576 collaborators** in [`Q1_1.csv`](../Q1_1.csv), weekly interaction volume exhibits a classic heavy-tailed organizational communication distribution:

- **Central tendency & spread**: Mean = **1.34**, Median = **1.00**, SD = **2.72**, IQR = **[0.33, 1.65]**, Range = **[0.02, 98.87]**.
- **Tail concentration**:
  - **1,660 collaborators (25.2%)** have a score of exactly `1.0` (predominantly single-week/one-off participants).
  - **176 collaborators (2.68%)** exceed 5 interactions/week.
  - **58 collaborators (0.88%)** exceed 10 interactions/week.
  - **17 collaborators (0.26%)** exceed 20 interactions/week.

### Top 15 Collaborators by Weekly Activity (`Q1_1.csv`)

| Rank | ID | Canonical Name (`name_person`) | Weekly Mean ($\hat{\mu}_{\text{Q1.1}}$) | Known Enron Functional Area |
| :---: | :---: | :--- | ---: | :--- |
| 1 | 4871 | `kay mann` | **98.87** | Enron North America — Legal (Senior Counsel) |
| 2 | 1904 | `chris germany` | **60.98** | Gas Trading & Transportation Desk |
| 3 | 2479 | `dasovich jeff` | **59.74** | Government & Regulatory Affairs (West Coast) |
| 4 | 4212 | `j kaminski vince` | **56.73** | Research Group (Managing Director) |
| 5 | 4840 | `kate symes` | **47.71** | West Power Trading / Real-Time Desk Support |
| 6 | 4698 | `jones tana` | **45.80** | EnronOnline / Financial Trading Legal Specialist |
| 7 | 6292 | `sara shackleton` | **36.43** | Derivatives & Trading Legal (Assistant General Counsel) |
| 8 | 2920 | `drew fossum` | **33.54** | Pipeline / Regulatory Legal (VP & General Counsel, ETS) |
| 9 | 873 | `beck sally` | **30.62** | Energy Operations (Chief Operating Officer) |
| 10 | 827 | `bass eric` | **30.11** | Texas Gas Trading Desk |
| 11 | 2357 | `d james steffes` | **28.79** | Government & Regulatory Affairs (VP) |
| 12 | 5486 | `mark taylor` | **26.80** | Enron Wholesale Services — Legal (VP & General Counsel) |
| 13 | 5329 | `love m phillip` | **26.61** | Risk Management / Gas Trading Operations |
| 14 | 4209 | `j john lavorato` | **25.42** | Enron Americas (President & CEO) |
| 15 | 2512 | `david delainey w` | **24.59** | Enron North America / Energy Services (CEO) |

**Analytical interpretation**: Rather than C-suite executives dominating raw email volume, the highest-throughput communicators are **operational coordinators, legal specialists, regulatory liaisons, and trading-desk support personnel** (Kay Mann, Chris Germany, Jeff Dasovich, Vince Kaminski, Kate Symes, Tana Jones). Note also an inherent corpus sampling bias: only ~150 Enron employees had their full mailboxes archived in the FERC release, so mailbox custodians systematically register much higher sent-email counts than non-custodian employees.

---

## 3. Q1.2 — Frequent Collaborator Pairs (*Binômes*)

Applying the threshold $\hat{\mu}_{\text{pair}} > 5$ messages/week identifies **216 frequent *binômes*** in [`Q1_2.csv`](../Q1_2.csv) (214 in an intermediate pickle snapshot reported in `partie_2` Cell 21):

- **Summary statistics**: Mean = **7.94**, Median = **6.80**, SD = **3.61**, IQR = **[6.00, 8.00]**, Range = **[5.02, 26.00]** messages/week.

### Top 15 Most Intensive *Binômes* (`Q1_2.csv`)

| Rank | IDs | Collaborator 1 | Collaborator 2 | Mean Msg / Week |
| :---: | :---: | :--- | :--- | ---: |
| 1 | (4871, 3743) | `kay mann` | `greg krause` | **26.00** |
| 2 | (6219, 6267) | `robin rodrigue` | `ryan watt` | **26.00** |
| 3 | (4328, 3226) | `jane m tholt` | `evans ted` | **25.00** |
| 4 | (3942, 54) | `hayslett rod` | `a howard kevin` | **22.00** |
| 5 | (924, 2492) | `benjamin rogers` | `dave kristich` | **20.00** |
| 6 | (4871, 6410) | `kay mann` | `stephen thome` | **19.88** |
| 7 | (4840, 3231) | `kate symes` | `evelyn metoyer` | **19.08** |
| 8 | (2985, 6522) | `e michael taylor` | `trevor woods` | **18.00** |
| 9 | (811, 3132) | `baird susan` | `emily sellers` | **18.00** |
| 10 | (4840, 4945) | `kate symes` | `kerri thompson` | **17.92** |
| 11 | (6292, 6506) | `sara shackleton` | `tom doukas` | **16.50** |
| 12 | (6292, 4399) | `sara shackleton` | `jeff nogid` | **16.00** |
| 13 | (4871, 6309) | `kay mann` | `sheila tweed` | **15.70** |
| 14 | (5329, 990) | `love m phillip` | `bharat khanna` | **14.00** |
| 15 | (1904, 1276) | `chris germany` | `brenda h fletcher` | **14.00** |

**Observation**: Many integer-valued scores (e.g., `26.0`, `25.0`, `22.0`, `20.0`, `18.0`) reflect bursty project sprints spanning a short active window ($w_{\max} - w_{\min} = 1$ week or single-week clusters), whereas fractional scores like `kay mann` – `stephen thome` (`19.875`), `kate symes` – `evelyn metoyer` (`19.083`), and `kate symes` – `kerri thompson` (`17.917`) indicate sustained multi-month operational partnerships.

---

## 4. Q1.4 — Frequent Collaborator Triads (*Trinômes*)

Merging frequent *binômes* sharing a common member and filtering at $\hat{\mu}_{\text{group}} > 5$ yields **291 frequent *trinômes*** in [`Q1_2_3_.csv`](../Q1_2_3_.csv):

- **Summary statistics**: Mean = **10.19**, Median = **8.78**, SD = **4.69**, IQR = **[6.98, 11.92]**, Range = **[5.03, 37.08]** messages/week.

### Top 10 Most Intensive *Trinômes* (`Q1_2_3_.csv`)

| Rank | Member IDs | Triad Members (`trinome`) | Mean Msg / Week |
| :---: | :---: | :--- | ---: |
| 1 | (3231, 4840, 4945) | `evelyn metoyer`, `kate symes`, `kerri thompson` | **37.08** |
| 2 | (1705, 3231, 4840) | `cason sharen`, `evelyn metoyer`, `kate symes` | **27.79** |
| 3 | (1705, 4840, 4945) | `cason sharen`, `kate symes`, `kerri thompson` | **26.71** |
| 4 | (3231, 4840, 6049) | `evelyn metoyer`, `kate symes`, `piwetz stephanie` | **26.32** |
| 5 | (4840, 4945, 6049) | `kate symes`, `kerri thompson`, `piwetz stephanie` | **25.28** |
| 6 | (3231, 4144, 4840) | `evelyn metoyer`, `hundl kimberly`, `kate symes` | **25.08** |
| 7 | (54, 2737, 3942) | `a howard kevin`, `desai jayshree`, `hayslett rod` | **24.00** |
| 8 | (4144, 4840, 4945) | `hundl kimberly`, `kate symes`, `kerri thompson` | **24.00** |
| 9 | (54, 2842, 3942) | `a howard kevin`, `donahue jeff`, `hayslett rod` | **23.50** |
| 10 | (2732, 3907, 6195) | `derrick james`, `harris stephanie`, `rob walls` | **22.00** |

**Cluster insight**: Eight of the top ten triads belong to just **two tightly knit operational teams**:
1. **West Power Trading Confirmation & Deal-Entry Desk** (Portland/Houston): anchored by **Kate Symes** (`4840`) coordinating with **Evelyn Metoyer**, **Kerri Thompson**, **Sharen Cason**, **Stephanie Piwetz**, and **Kimberly Hundl** (confirming trade tickets and broker discrepancies in real time).
2. **Enron Transportation Services (ETS) Finance**: **Rod Hayslett** (`3942`, CFO of ETS) and **Kevin A. Howard** (`54`) collaborating with **Jayshree Desai** and **Jeff Donahue**.

---

## 5. Q2.1 — Individual Betweenness Centrality & Degree Correlation

### 5.1 Degree vs. Betweenness Centrality Relationship

In [`partie_2_de_projet_bc_cc.ipynb`](../partie_2_de_projet_bc_cc.ipynb) (Cells 24–30) and [`Q2_1.csv`](../Q2_1.csv) ($|V| = 6{,}547$ nodes, 19,216 directed connections in Cell 20, maximum undirected degree = **562**):

- **Sparsity of brokerage**: **3,154 nodes (48.2%)** have degree $> 1$ (non-zero normalized degree), and only **2,352 nodes (35.9%)** have strictly positive betweenness centrality—the remaining 64.1% are leaf or pendant nodes sitting on no shortest paths between other employees.
- **Strong positive correlation**: Across all 6,547 vertices, min–max normalized degree $\tilde{d}(v)$ and min–max normalized betweenness centrality $\tilde{C}_B(v)$ exhibit a **Pearson correlation of $r = 0.9522$**.

![Normalized Degree vs. Normalized Betweenness Centrality](assets/q2_1_degree_vs_betweenness.png)
*Figure 1: Scatter plot from `partie_2_de_projet_bc_cc.ipynb` (Cell 28) illustrating the strong monotonic scaling between min–max normalized degree ($x$-axis) and min–max normalized betweenness centrality ($y$-axis) across 6,547 network nodes ($r = 0.9522$), with three prominent high-centrality outliers in the upper right.*

### 5.2 Top Structural Brokers (Saved Cell 17 Output)

From the saved `nx.betweenness_centrality(G)` output in `partie_2` Cell 17 (top 15 among the 1,000 entries displayed in IPython's pretty-printed dictionary, cross-referenced with `Q1_1.csv` canonical names):

| Rank | ID | Canonical Name | Betweenness Centrality $C_B(v)$ | Q1.1 Activity Rank | Organizational Role |
| :---: | :---: | :--- | ---: | :---: | :--- |
| 1 | 4212 | `j kaminski vince` | **0.097533** | #4 | Research Group (MD) — bridges trading, risk, and academia/management |
| 2 | 2479 | `dasovich jeff` | **0.097236** | #3 | Government Relations — bridges legal, policy, and regional offices |
| 3 | 4698 | `jones tana` | **0.083991** | #6 | EnronOnline Legal — bridges credit, trading, and legal counsel |
| 4 | 706 | `b richard sanders` | **0.060090** | — | Litigation / Assistant General Counsel |
| 5 | 6292 | `sara shackleton` | **0.055889** | #7 | Derivatives Legal |
| 6 | 1904 | `chris germany` | **0.054890** | #2 | Gas Trading & Logistics |
| 7 | 3585 | `gerald nemec` | **0.054575** | — | Legal Counsel |
| 8 | 873 | `beck sally` | **0.053232** | #9 | COO, Energy Operations |
| 9 | 4871 | `kay mann` | **0.051949** | #1 | Senior Counsel (high local volume, comparatively narrower cross-unit span) |
| 10 | 4215 | `j kean steven` | **0.051309** | — | EVP & Chief of Staff (cross-functional executive hub) |
| 11 | 1700 | `cash michelle` | **0.045743** | — | Employment & HR Legal Counsel |
| 12 | 2920 | `drew fossum` | **0.036224** | #8 | General Counsel, Enron Transportation Services |
| 13 | 2357 | `d james steffes` | **0.036070** | #11 | VP Government Affairs |
| 14 | 4956 | `kevin m presto` | **0.033402** | — | VP East Power Trading |
| 15 | 5329 | `love m phillip` | **0.033231** | #13 | Gas Risk Management |

**Volume vs. Brokerage contrast**: Comparing Q1.1 against Q2.1 highlights a classic SNA distinction. **Kay Mann** ranks **#1 in raw weekly email volume** (`98.87`, over 60% higher than #2), yet ranks **#9 in betweenness centrality** (`0.0519`), whereas **Vince Kaminski** (`0.0975`), **Jeff Dasovich** (`0.0972`), and **Tana Jones** (`0.0840`) achieve nearly double her betweenness centrality. This indicates that Kay Mann's communications were concentrated within a denser, more localized deal-legal circle, while Kaminski, Dasovich, and Jones connected structurally diverse departments across the broader enterprise.

---

## 6. Q2.2 — Higher-Order *Binôme*-Overlap Network & Group Brokerage

Projecting the 216 frequent *binômes* from `Q1_2.csv` into the overlap graph $G_{\text{binôme}}$ (`partie_2`, Cells 35–38) yields a highly fragmented macro-structure:

- **Vertices**: **216** frequent *binômes*.
- **Edges**: **618 non-loop overlap edges** (834 total edges in Cell 35 including 216 self-loops).
- **Connected components**: **59 connected components**, including **31 isolated *binômes*** (size 1) and a largest connected component of **30 *binômes*** (next largest component sizes: 19, 12, 11, 11, 11, 10, 10, 8, 5).
- **Extreme brokerage concentration**: Only **27 of 216 *binômes* (12.5%)** exhibit non-zero betweenness centrality (`partie_2`, Cell 38); the remaining 87.5% sit inside star-cliques around a single hub or isolated dyads.

### Top 15 Bridging *Binômes* by Betweenness Centrality (`partie_2`, Cell 38)

| Rank | Pair IDs | *Binôme* Members | Betweenness Centrality $C_B(b)$ | Structural Role |
| :---: | :---: | :--- | ---: | :--- |
| 1 | (4871, 2721) | `kay mann` — `denton l rhonda` | **0.005999** | Primary bridge connecting Kay Mann's large legal star to Rhonda Denton's contract-admin cluster |
| 2 | (1635, 2721) | `carol clair st` — `denton l rhonda` | **0.005216** | Second leg bridging Carol St. Clair's legal cluster via Rhonda Denton |
| 3 | (2357, 2479) | `d james steffes` — `dasovich jeff` | **0.003086** | Core bridge linking Houston and California Government Affairs clusters |
| 4 | (2357, 1943) | `d james steffes` — `christi l nicolay` | **0.002434** | Connects Government Affairs with FERC regulatory/transmission legal |
| 5 | (4871, 4275) | `kay mann` — `jake thomas` | **0.002347** | Links Kay Mann's legal star to commercial power development |
| 6 | (5369, 1943) | `m scott susan` — `christi l nicolay` | **0.001956** | Bridges pipeline/gas regulatory counsel with FERC transmission |
| 7 | (5491, 4275) | `mark whitt` — `jake thomas` | **0.001217** | Connects West/Rocky Mountain commercial origination via Jake Thomas |
| 8 | (4212, 4151) | `j kaminski vince` — `hunter s shively` | **0.001043** | Bridges Research Group with Central Gas Trading desk |
| 9 | (1904, 3461) | `chris germany` — `gabriel monroy` | **0.000869** | Bridges East Gas Trading with logistics/scheduling |
| 10 | (5549, 4804) | `matt smith` — `kam keiser` | **0.000869** | Links Gas Trading with Risk Management |
| 11 | (5329, 656) | `love m phillip` — `austin c mark` | **0.000782** | Connects Gas Risk Management sub-clusters |
| 12 | (6219, 3461) | `robin rodrigue` — `gabriel monroy` | **0.000782** | Second bridge across Gas Trading/Scheduling via Gabriel Monroy |
| 13 | (3585, 4998) | `gerald nemec` — `kim ward` | **0.000522** | Connects Legal counsel with West Gas Marketing |
| 14 | (1527, 656) | `c darron giron` — `austin c mark` | **0.000435** | Bridges Central Gas Risk desk |
| 15 | (4151, 338) | `hunter s shively` — `amanda huble` | **0.000391** | Connects Central Gas Trading with operations |

**Key takeaway**: Lifting betweenness centrality to the *binôme* level cleanly filters out internal "ego spokes" and surfaces **inter-departmental seams**—for instance, **Rhonda L. Denton** (`2721`) links both Kay Mann and Carol St. Clair's legal teams, **James D. Steffes** (`2357`) couples Jeff Dasovich's West Coast affairs hub with Christi Nicolay's regulatory group, and **Vince Kaminski – Hunter Shively** (`4212`, `4151`) links Research directly to Central Gas Trading.

---

*Previous: [Data Dictionary & Artifact Lineage](data_dictionary.md) | Next: [Reproducibility, Code Audit & Limitations](reproducibility_and_limitations.md)*
