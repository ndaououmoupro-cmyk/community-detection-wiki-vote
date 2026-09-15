# 🕸️ Community Detection in Real-World Networks

> **Uncovering hidden voting blocks among 7,000+ Wikipedia users through graph mining**

A comparative study of two community-detection algorithms — **Louvain** and **Girvan–Newman** — applied to a real-world social graph of Wikipedia administrator elections.

![Python](https://img.shields.io/badge/Python-3.11-blue?logo=python&logoColor=white)
![NetworkX](https://img.shields.io/badge/NetworkX-3.x-orange)
![Status](https://img.shields.io/badge/status-completed-success)
![License](https://img.shields.io/badge/license-MIT-lightgrey)

---

## 🎯 Problem statement

In any social network, users self-organise into **communities** — groups that interact more with each other than with the outside. These groups are not labelled in the data; they have to be **discovered from the graph structure alone**.

This project answers two questions:

1. **What does the community structure of Wikipedia voters look like?**
2. **Which algorithm — Louvain or Girvan–Newman — better recovers it, and at what cost?**

---

## 📦 Dataset

[`soc-wiki-Vote`](https://snap.stanford.edu/data/wiki-Vote.html) — public network from Stanford SNAP.

Each node is a Wikipedia user; each edge represents a vote cast during an administrator election. The graph is sparse, scale-free, and exhibits the small-world property — making it a textbook example for community detection.

| Property | Value |
|---|---|
| Nodes | 7,115 users |
| Edges | 100,762 votes |
| Largest connected component | 7,066 nodes (99.3%) |
| Average degree | 28.32 |
| Max degree | 1,065 |
| Density | 0.004 |
| Average shortest path | ≈ 3.2 |

---

## 🧪 Methodology

```
                    ┌─────────────────────┐
                    │  soc-wiki-Vote.txt  │
                    └──────────┬──────────┘
                               │
              ┌────────────────┴────────────────┐
              │     Graph preparation           │
              │     (NetworkX, LCC extraction)  │
              └────────────────┬────────────────┘
                               │
              ┌────────────────┴────────────────┐
              │     Structural analysis         │
              │     (centralities, clustering,  │
              │      shortest paths, hubs)      │
              └────────────────┬────────────────┘
                               │
                ┌──────────────┴──────────────┐
                │                             │
        ┌───────┴────────┐         ┌──────────┴──────────┐
        │    Louvain     │         │    Girvan–Newman    │
        │  (bottom-up)   │         │     (top-down)       │
        └───────┬────────┘         └──────────┬──────────┘
                │                             │
                └──────────────┬──────────────┘
                               │
                ┌──────────────┴──────────────┐
                │  Comparative analysis        │
                │  Modularity · Sizes · Time  │
                └─────────────────────────────┘
```

### Why these two algorithms?

| | Louvain | Girvan–Newman |
|---|---|---|
| **Strategy** | Bottom-up: greedy merging of nodes that improve modularity | Top-down: iteratively cut high-betweenness edges |
| **Complexity** | ~O(m) per pass — near-linear | O(m²·n) — quadratic in edges |
| **Output** | Auto-determined number of communities | Exact control over k |
| **Best for** | Large networks, scalable analysis | Small networks, didactic visualisation |

They are deliberately **opposite philosophies**, which makes the comparison meaningful.

---

## 📊 Key results

### Network structure

- **Scale-free**: power-law degree distribution — ~70% of users have ≤ 10 votes, while a single super-hub (node 2565) has 1,065
- **Small world**: any two users connected in ≈ 3.2 hops — the famous "six degrees of separation"
- **Bimodal clustering**: many isolated voters coexist with dense cliques of active users
- **Node 2565 dominates** three of four centrality measures — likely a structurally central senior admin

### Algorithm comparison

Run on the same 66-node random subgraph for a fair comparison:

| Metric | Louvain | Girvan–Newman |
|---|---|---|
| Communities found | 8 | 4 (k = 4) |
| **Modularity** | **0.6879** ✅ | 0.6521 |
| Compute time (subgraph) | 0.07 s | 0.08 s |
| Compute time (full graph, 7,066 nodes) | **17.8 s** ✅ | Not feasible (>>hours) |
| Community sizes | [11, 11, 10, 9, 7, 6, 6, 6] | [21, 18, 17, 10] |
| Scalability | Excellent | Poor |

> **Verdict:** Louvain wins on this dataset on every dimension that matters — higher modularity, finer community structure, and orders-of-magnitude better scalability. Girvan–Newman remains useful when the network is small and an exact k is required.

---

## 🛠️ Tech stack

| Layer | Tools |
|---|---|
| Graph engine | `networkx` |
| Community detection | `python-louvain` · `networkx.algorithms.community.girvan_newman` |
| Numerical | `numpy` · `scipy` · `pandas` |
| Visualisation | `matplotlib` |
| Environment | Python 3.11 · Jupyter · VS Code |

---

## ▶️ Reproduce

```bash
# 1. Clone
git clone https://github.com/<your-username>/community-detection-wiki-vote.git
cd community-detection-wiki-vote

# 2. Install dependencies
pip install -r requirements.txt

# 3. Run the notebook
jupyter notebook community_detection.ipynb
```

The dataset downloads automatically on first run.


---

## 🧠 What I learned

- **Graph theory in practice** — translating concepts (centrality, modularity, betweenness) into actionable analysis
- **Algorithmic trade-offs** — why an O(m²n) algorithm is theoretically elegant but practically blocked at ~hundreds of nodes
- **Sampling for scale** — running Girvan–Newman on a representative subgraph after the full graph proved infeasible
- **Visualisation as analysis** — spring layouts that reveal community structure that bare numbers don't convey
- **The signature of real social networks** — scale-free degree distribution + small-world paths + community structure

---

## 📚 References

- Blondel, V. D., Guillaume, J.-L., Lambiotte, R., & Lefebvre, E. (2008). *Fast unfolding of communities in large networks.* Journal of Statistical Mechanics: Theory and Experiment, P10008.
- Girvan, M., & Newman, M. E. J. (2002). *Community structure in social and biological networks.* PNAS, 99(12), 7821–7826.
- Newman, M. E. J. (2006). *Modularity and community structure in networks.* PNAS, 103(23), 8577–8582.
- Leskovec, J., Huttenlocher, D., & Kleinberg, J. (2010). *Signed networks in social media.* CHI '10. (Wiki-Vote dataset)
- Rossi, R. A., & Ahmed, N. K. (2015). *The Network Data Repository with Interactive Graph Analytics and Visualization.* AAAI.

---

## 👩🏿‍💻 Author

**Oumou N'DAOU** — Master 2 PIDA · Aspiring Data Scientist

📍 Currently exchange student at UKM FTSM, Malaysia
🎓 Interested in graph mining, network science, and applied machine learning

---

<div align="center">

*Built with curiosity, debugged with patience, and presented with care.*

</div>
