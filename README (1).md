# Blue Light Card — Knowledge Graph Member Segmentation

MSc dissertation project, in collaboration with Blue Light Card (BLC).

| # | Notebook |
|---|---|
| 01 | `01_data_sampling.ipynb` |
| 02 | `02_exploratory_analysis.ipynb` |
| 03 | `03_graph_construction.ipynb` — builds graph, Louvain v1 |
| 04 | `04_graph_visualisation.ipynb` |
| 05 | `05_kmeans_baseline_comparison.ipynb` |
| 06 | `06_interactive_viz_and_data_quality.ipynb` — pyvis export + keystroke/promoted-term investigation |
| 07 | `07_graph_refinement_and_validation.ipynb` — cleaned graph (v2), modularity 0.707, validated vs v1 (ARI/NMI) |

**Schema:** Nodes — `Member`, `SearchTerm`, `Company`, `CategoryIntent`. Edges — `SEARCHED`, `MAPS_TO`, `BELONGS_TO`, derived `CO_OCCURS_WITH`.

Paths currently point to local `/Users/charles/Downloads/...` — swap for BLC's environment as needed.
