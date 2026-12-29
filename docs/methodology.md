# Methodology & Mathematical Formulation

This document specifies the exact preprocessing pipeline, mathematical estimators, graph constructions, and computational complexity of the algorithms implemented across [`partie_1_projet_bc_cc.ipynb`](../partie_1_projet_bc_cc.ipynb) and [`partie_2_de_projet_bc_cc.ipynb`](../partie_2_de_projet_bc_cc.ipynb). Where the implemented estimator deviates slightly from the literal wording of the research question, both are explicitly distinguished.

---

## 1. Data Ingestion & Preprocessing Pipeline

### 1.1 Source Archive & Folder Selection
- **Input archive**: `enron_mail_20150507.tar.gz` (CMU May 7, 2015 release of the Enron maildir corpus), read sequentially via Python's `tarfile` module (`partie_1`, Cells 1 & 4).
- **Sent-folder restriction**: Only archive members whose directory path contains one of:
  $$\mathcal{F}_{\text{sent}} = \{\texttt{\_sent},\; \texttt{\_sent\_mail},\; \texttt{sent},\; \texttt{sent\_items}\}$$
  are parsed. Restricting ingestion to sent folders prevents the same email from being ingested repeatedly across recipients' `inbox`, `all_documents`, or `discussion_threads` folders.

### 1.2 Header Extraction & Multi-Recipient Unfolding
Each email is truncated before the `X-FileName:` header line (discarding message body text) and parsed line-by-line using regular expressions (`partie_1`, Cell 4):

| Header Field(s) | Extraction Pattern / Rule | Purpose |
| :--- | :--- | :--- |
| `Date` | Day-of-week regex `Sun\|Mon\|Tue\|Wed\|Thu\|Fri\|Sat` and date regex `\d{1,2}\s\w{3}\s\d{4}` parsed via `strptime(..., '%d %b %Y')` | Calendar date and weekday indexing |
| `From` | Email regex `[\w\-.]+@[\w\-.]+\.\w{2,3}` | Sender address |
| `X-From` | Capitalized name regex `[A-Z][a-z]+([,\s]*[A-Z][a-z]*)*` | Sender display name |
| `To`, `Cc`, `Bcc` | Comma-separated split; email regex applied to each recipient (`CC_CONTENT = True`, `BCC_CONTENT = True`) | Recipient addresses |
| `X-To`, `X-cc`, `X-bcc` | Delimiter heuristic (`>, `, double space `"  "`, or `", "`), capitalized name regex with `.title()` and email fallback | Recipient display names |

In Cell 6, each multi-recipient email $m$ with sender $s$ and recipient list $R(m) = \text{To}(m) \cup \text{Cc}(m) \cup \text{Bcc}(m)$ is unfolded into $|R(m)|$ directed interaction rows $(m, t_m, s, r)$ for each $r \in R(m)$. *(Note: due to a case-sensitivity bug `'bcc'` vs. `'Bcc'` in Cell 6, `Bcc` recipients are omitted during unfolding; see [Limitations](reproducibility_and_limitations.md).)*

### 1.3 Temporal Indexing
Using the reference epoch $t_0 = \text{1998-10-30}$ (earliest message date in the corpus):

- **Day-of-week code**: $\text{day\_name} \in \{1, 2, 3, 4, 5, 6, 7\}$ mapping $\text{Sun} \mapsto 1,\; \text{Mon} \mapsto 2,\; \dots,\; \text{Sat} \mapsto 7$.
- **Elapsed days**: $\text{date\_id}(m) = t_m - t_0$ (timedelta in days).
- **Week index**:
  $$w(m) = \left\lfloor \frac{(t_m - t_0)_{\text{days}}}{7} \right\rfloor \in \{0, 1, \dots, 191\}$$

### 1.4 Filtering, Entity Canonicalization & Integer Indexing
1. **Internal domain filtering (`partie_1`, Cell 9)**: Retains only rows where both `From` and `To` contain `@enron.com`.
2. **Self-email removal (`partie_1`, Cell 11)**: Drops self-addressed records where $\texttt{From} = \texttt{To}$.
3. **Order-invariant name canonicalization (`partie_1`, Cell 6)**: To reconcile `"Last, First"` and `"First Last"` display-name formats (e.g., `"Bass, Eric"` and `"Eric Bass"`), each name string $x$ is transformed by:
   $$\phi(x) = \text{join}_{\text{space}}\!\left(\text{sort}\!\left(\text{split}_{\text{space}}\!\left(\text{lower}\!\left(\text{remove\_commas}(x)\right)\right)\right)\right)$$
   yielding canonical keys such as `"bass eric"`, `"kay mann"`, and `"j kaminski vince"`.
4. **Missing-name modal imputation (`partie_1`, Cell 13)**: For any row with empty `X-To`, the missing name is imputed using:
   1. the statistical mode of `X-To` observed for the same `To` email address;
   2. failing that, the mode of `X-From` where `From == To`;
   3. failing both, the raw `To` email address itself.
5. **Dense integer encoding (`partie_1`, Cell 15)**: All distinct canonical names across `X-From` and `X-To` are sorted lexicographically and assigned dense integer identifiers $0, 1, \dots, |V|-1$, stored in `id-X-From`, `id-X-To`, and serialized to `dict_id_name.p`.

---

## 2. Part 1 Estimators: Activity & Subgroup Mining

Let $\mathcal{D}$ denote the preprocessed table of unfolded directed interaction rows $e = (u_e, v_e, w_e)$, where $u_e = \texttt{id-X-From}$, $v_e = \texttt{id-X-To}$, and $w_e = \texttt{week}$.

### 2.1 Question 1.1 — Weekly Activity Estimator per Collaborator
For each collaborator $p \in V$, let the subset of incident interaction rows be:
$$\mathcal{D}(p) = \{e \in \mathcal{D} : u_e = p \;\lor\; v_e = p\}$$
Grouping $\mathcal{D}(p)$ by week index $w$ produces active weeks $W(p) = \{w_1 < w_2 < \dots < w_k\}$ with weekly row counts $c_p(w) = |\{e \in \mathcal{D}(p) : w_e = w\}|$.

The implemented estimator `mean(person_id, dataFrame)` (`partie_1`, Cell 21) computes:
$$\hat{\mu}_{\text{Q1.1}}(p) = \begin{cases} \operatorname{round}\!\left(\dfrac{\sum_{w \in W(p)} c_p(w)}{w_{\max}(p) - w_{\min}(p)},\; 2\right), & \text{if } |W(p)| > 1, \\[12pt] \sum_{w \in W(p)} c_p(w), & \text{if } |W(p)| = 1. \end{cases}$$

> **Methodological distinction**: Although Q1.1 asks for the average number of *interlocutors* per workweek, `.groupby(['week']).size()` counts total incident message-recipient rows (including repeated emails to the same colleague within the same week), and the span denominator is $w_{\max} - w_{\min}$ (rather than $w_{\max} - w_{\min} + 1$ or $|W(p)|$). Consequently, $\hat{\mu}_{\text{Q1.1}}(p)$ measures **average weekly directed interaction volume across $p$'s active calendar span**.

### 2.2 Question 1.2 — Frequent Collaborator Pairs (*Binômes*)
For each unordered collaborator pair $b = \{p_1, p_2\}$ observed in $\mathcal{D}$, define the set of mutual exchanges:
$$\mathcal{D}(p_1, p_2) = \{e \in \mathcal{D} : (u_e = p_1 \land v_e = p_2) \;\lor\; (u_e = p_2 \land v_e = p_1)\}$$
with active weeks $W(p_1, p_2)$. The function `messages_mean_binome(binome, dataFrame)` (`partie_1`, Cell 31) computes:
$$\hat{\mu}_{\text{pair}}(p_1, p_2) = \begin{cases} \dfrac{|\mathcal{D}(p_1, p_2)|}{w_{\max}(p_1, p_2) - w_{\min}(p_1, p_2)}, & \text{if } |W(p_1, p_2)| > 1, \\[12pt] |\mathcal{D}(p_1, p_2)|, & \text{if } |W(p_1, p_2)| = 1. \end{cases}$$

A pair is classified as a **frequent *binôme*** if its weekly intensity exceeds the threshold $\tau = 5$ messages/week (approximately one message per workday in a 5-day workweek):
$$\mathcal{B} = \left\{\{p_1, p_2\} : \hat{\mu}_{\text{pair}}(p_1, p_2) > 5\right\}$$

### 2.3 Question 1.4 — Frequent Collaborator Triads (*Trinômes*)
To avoid $\binom{|V|}{3}$ brute-force enumeration across thousands of employees, the notebook uses an **Apriori-inspired downward-closure candidate generator** (`partie_1`, Cell 39):

1. **Candidate generation**: Every pair of distinct frequent binômes $b_1, b_2 \in \mathcal{B}$ sharing exactly one collaborator ($|b_1 \cap b_2| = 1$) generates a candidate triad $t = \operatorname{sort}(b_1 \cup b_2)$ of size 3.
   - *Note*: Unlike strict 3-clique mining (which requires all 3 constituent pairs to be in $\mathcal{B}$), joining on a shared member generates **open wedges (2-paths in $\mathcal{B}$)** as well as closed triangles, allowing hubs connected to two frequent partners to form candidate trinômes.
2. **Triad intensity evaluation**: For each unique candidate $t = \{p_1, p_2, p_3\}$, define all intra-group exchanges:
   $$\mathcal{D}(t) = \{e \in \mathcal{D} : u_e \in t \;\land\; v_e \in t\}$$
   The function `messages_mean_Nnome(n_nome, dataFrame)` (`partie_1`, Cell 37) computes the identical span-normalized weekly average $\hat{\mu}_{\text{group}}(t)$ over $W(t)$ and retains frequent *trinômes* satisfying:
   $$\mathcal{T} = \left\{t : \hat{\mu}_{\text{group}}(t) > 5\right\}$$

---

## 3. Part 2 Formulations: Graph Centrality & Structural Similarity

### 3.1 Corporate Communication Graph Construction
In [`partie_2_de_projet_bc_cc.ipynb`](../partie_2_de_projet_bc_cc.ipynb) (Cells 13–16), the preprocessed dataset is projected into a **static, undirected, unweighted graph** $G = (V, E)$ via NetworkX (`nx.Graph()`), where:
- $V$ is the set of unique collaborator IDs appearing in `id-X-From` or `id-X-To`.
- $\{u, v\} \in E$ if and only if at least one email was sent between $u$ and $v$ during the observation period.

### 3.2 Question 2.1 — Betweenness Centrality, Degree Normalization & SimRank

#### Betweenness Centrality
For each vertex $v \in V$, NetworkX computes normalized betweenness centrality (Freeman, 1977; Brandes, 2001):
$$C_B(v) = \frac{2}{(|V|-1)(|V|-2)} \sum_{\substack{s, t \in V \\ s \neq v \neq t}} \frac{\sigma_{st}(v)}{\sigma_{st}}$$
where $\sigma_{st}$ is the total number of shortest paths between vertices $s$ and $t$ in $G$, and $\sigma_{st}(v)$ is the number of those shortest paths passing through $v$. High $C_B(v)$ identifies employees acting as **information brokers** or bridges connecting otherwise weakly linked corporate units.

#### Min–Max Scaling & Degree Correlation
To compare node connectivity against structural brokerage on a common $[0, 1]$ scale (`partie_2`, Cells 24–28), both node degree $d(v) = \deg_G(v)$ and betweenness centrality $C_B(v)$ are min–max normalized:
$$\tilde{d}(v) = \frac{d(v) - \min_{u \in V} d(u)}{\max_{u \in V} d(u) - \min_{u \in V} d(u)}, \qquad \tilde{C}_B(v) = \frac{C_B(v) - \min_{u \in V} C_B(u)}{\max_{u \in V} C_B(u) - \min_{u \in V} C_B(u)}$$
The notebook plots $\tilde{d}(v)$ ($x$-axis) against $\tilde{C}_B(v)$ ($y$-axis) to evaluate whether high-degree hubs also serve as primary shortest-path brokers.

#### SimRank Structural Similarity
In Cells 31–33, `nx.simrank_similarity(G)` computes the recursive pairwise **SimRank** score (Jeh & Widom, 2002):
$$s(u, v) = \begin{cases} 1, & \text{if } u = v, \\[8pt] \dfrac{C}{|N(u)|\,|N(v)|} \sum_{a \in N(u)} \sum_{b \in N(v)} s(a, b), & \text{if } u \neq v, \end{cases}$$
with decay factor $C \in (0, 1)$ (NetworkX default `importance_factor = 0.9`), capturing the principle that *"two collaborators are structurally similar if they communicate with similar collaborators."* Results are serialized to `simrank_similarity.p` and `simrank_similarity.json`.

### 3.3 Question 2.2 — Higher-Order *Binôme*-Overlap Graph
To generalize betweenness centrality from individuals to collaborator pairs (`partie_2`, Cells 34–38), the project constructs a **pair-overlap graph** (equivalent to the line graph of the subgraph induced by frequent binômes) $G_{\text{binôme}} = (V_B, E_B)$:

- **Vertex set**: $V_B = \mathcal{B}$ (each vertex is a frequent binôme $b = (u, v)$ from Q1.2).
- **Edge set**: Two binômes $b_1, b_2 \in V_B$ are connected if they share at least one member:
  $$\{b_1, b_2\} \in E_B \iff b_1 \cap b_2 \neq \emptyset$$
  *(Implementation note: Cell 35 does not exclude $b_1 = b_2$, introducing $|V_B|$ self-loops; however, NetworkX's `nx.betweenness_centrality` excludes self-loops from shortest-path calculations, so centrality scores are unaffected.)*

Betweenness centrality $C_B(b)$ is then computed on $G_{\text{binôme}}$ using `nx.betweenness_centrality(G)`. In this lifted representation:
- Pairs embedded solely inside a star around a single hub (e.g., all partners of Kay Mann who share no other frequent pairs) form a **clique** in $G_{\text{binôme}}$ and therefore have $C_B(b) = 0$.
- A pair $b = (u, v)$ attains **strictly positive $C_B(b) > 0$** if and only if *both* $u$ and $v$ participate in distinct frequent-pair neighborhoods, making $b$ an **inter-cluster bridge** linking two separate operational cliques.

---

## 4. Computational Complexity Summary

Let $M = |\mathcal{D}|$ be the number of unfolded interaction rows, $|V|$ the number of collaborators, $|E|$ the number of unique undirected edges, $|\mathcal{B}|$ the number of frequent binômes, and $|\mathcal{T}|$ the number of candidate trinômes.

| Stage | Notebook & Cells | Implemented Time Complexity | Notes / Bottlenecks |
| :--- | :--- | :--- | :--- |
| Tarball parsing & regex extraction | `partie_1` (Cell 4) | $O(N_{\text{files}} \cdot L_{\text{header}})$ | I/O-bound over `enron_mail_20150507.tar.gz` |
| Missing `X-To` imputation & ID mapping | `partie_1` (Cells 13, 15) | $O(M^2)$ worst-case (imputation), $O(M)$ (mapping) | Uses Python `.iterrows()` and per-row DataFrame filtering |
| Q1.1 weekly intensity | `partie_1` (Cells 21–22) | $O(|V| \cdot M)$ | Scans full DataFrame once per collaborator (vectorizable to $O(M \log M)$) |
| Q1.2 frequent *binômes* | `partie_1` (Cells 31–33) | $O(|E| \cdot M)$ | Scans full DataFrame once per unique pair |
| Q1.4 *trinôme* generation & scoring | `partie_1` (Cells 39–41) | $O(|\mathcal{B}|^2 + |\mathcal{T}| \cdot M)$ | Candidate join is fast since $|\mathcal{B}| = 216$ |
| Q2.1 betweenness centrality | `partie_2` (Cell 17) | $O(|V| \cdot |E|)$ | Brandes' algorithm for unweighted graphs ($\approx 6{,}576 \times 19{,}216$) |
| Q2.1 SimRank similarity | `partie_2` (Cell 31) | $O(K \cdot |V|^4)$ naive / $O(K \cdot |V|^2 \bar{d}^2)$ | Memory- and compute-intensive ($|V| \times |V|$ dense dict output) |
| Q2.2 *binôme*-overlap betweenness | `partie_2` (Cells 35–38) | $O(|\mathcal{B}|^2 \cdot |E_B| + |\mathcal{B}| \cdot |E_B|)$ | Fast in practice ($|\mathcal{B}| = 216$, $|E_B| = 618$ non-loop edges) |

---

*Previous: [Problem Statement](problem_statement.md) | Next: [Data Dictionary & Artifact Lineage](data_dictionary.md)*
