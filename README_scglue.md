# Task 6 — Single Cell Analysis (Scanpy + AnnData)

> **Goal:** Understand h5ad format and run single cell analysis pipeline
> similar to Cao-2020 human fetal cell atlas dataset

---

## 🧬 Background

### What is Single Cell Analysis?
Traditional biology measured average expression of thousands of cells together.
Single cell analysis measures **each cell individually**!

```
Traditional:  [Cell1 + Cell2 + Cell3] → average signal
Single cell:   Cell1 → signal1
               Cell2 → signal2  (each cell separately!)
               Cell3 → signal3
```

### What is Cao-2020?
| Parameter | Details |
|---|---|
| Paper | A human cell atlas of fetal gene expression |
| Journal | Science (2020) |
| Cells | ~4 million human fetal cells |
| Organs | 15 different human organs |
| Technology | sci-RNA-seq3 |

### What is h5ad Format?
```
h5ad = HDF5 + AnnData file format
Special file format designed for single cell data

Structure:
         Gene1  Gene2  Gene3  Gene4
Cell1  [   5      0      3      1  ]  → Neuron, Brain
Cell2  [   0      2      1      4  ]  → Hepatocyte, Liver
Cell3  [   4      1      0      2  ]  → T_cell, Blood

adata.X   = expression matrix (numbers above)
adata.obs = cell information (Neuron, Brain etc)
adata.var = gene information (gene names, IDs)
adata.obsm = results (PCA, UMAP coordinates)
```

### What is AnnData?
Python library to work with h5ad files
Like pandas but specifically designed for single cell biology!

### What is Scanpy?
Analysis tool built on top of AnnData
Performs complete single cell analysis pipeline

---

## 📊 Practice Dataset

Since Cao-2020 (19GB) is too large for local analysis,
we created a practice dataset with same structure:

| Parameter | Practice Dataset | Real Cao-2020 |
|---|---|---|
| Cells | 2,000 | 4,000,000 |
| Genes | 1,000 | 20,000+ |
| Cell types | 15 | 100+ |
| Organs | 6 | 15 |
| File size | 15.5 MB | 19 GB |
| Analysis time | seconds | hours (needs server) |

### Cell Types Included:
| Organ | Cell Types |
|---|---|
| Brain | Neuron, Astrocyte, Microglia |
| Liver | Hepatocyte, Cholangiocyte |
| Heart | Cardiomyocyte, Smooth_muscle |
| Blood | T_cell, B_cell, NK_cell, Macrophage, Endothelial, Erythrocyte |
| Skin | Fibroblast |
| Kidney | Epithelial |

---

## 🔬 Analysis Pipeline

```
Raw Data (2000 cells x 1000 genes)
         ↓
Step 1: Normalize
        Make each cell sum to 10,000
        (fair comparison between cells)
         ↓
Step 2: Log Transform
        Reduce extreme values
         ↓
Step 3: Select Variable Genes (top 200)
        Keep only informative genes
         ↓
Step 4: PCA (30 components)
        Reduce dimensions
         ↓
Step 5: Build Neighbor Graph
        Find similar cells
         ↓
Step 6: UMAP
        Visualize cells in 2D
         ↓
Step 7: Leiden Clustering
        Group similar cells
         ↓
Result: 15 clusters found!
        Each = exactly one cell type!
```

### Why Each Step?
| Step | Why needed? |
|---|---|
| Normalize | Each cell has different total counts — not fair to compare directly |
| Log transform | Gene expression ranges from 1 to 10000 — log makes it 0 to 4 |
| Variable genes | Most genes dont change — keep only informative ones |
| PCA | 1000 genes is too many dimensions — reduce to 30 |
| Neighbors | Build graph of similar cells for clustering |
| UMAP | Visualize 30D data in 2D — similar cells cluster together |
| Leiden | Automatic grouping of similar cells into clusters |

---

## 📈 Results

| Metric | Value |
|---|---|
| Total cells analyzed | 2,000 |
| Variable genes used | 200 |
| PCA components | 30 |
| Clusters found | 15 |
| Clustering accuracy | 100% |

### Cluster Mapping (Perfect Separation!):
| Cluster | Cell Type | Count | Organ |
|---|---|---|---|
| 0 | Astrocyte | 134 | Brain |
| 1 | Cholangiocyte | 134 | Liver |
| 2 | Neuron | 134 | Brain |
| 3 | Microglia | 134 | Brain |
| 4 | Hepatocyte | 134 | Liver |
| 5 | Endothelial | 133 | Blood |
| 6 | Smooth_muscle | 133 | Heart |
| 7 | Cardiomyocyte | 133 | Heart |
| 8 | Fibroblast | 133 | Skin |
| 9 | Epithelial | 133 | Kidney |
| 10 | B_cell | 133 | Blood |
| 11 | Erythrocyte | 133 | Blood |
| 12 | NK_cell | 133 | Blood |
| 13 | T_cell | 133 | Blood |
| 14 | Macrophage | 133 | Blood |

---

## 🖼️ Visualizations

### UMAP Plot — Cell Types
Each dot = one cell
Each color = one cell type
Same colors cluster together = similar gene expression!

![UMAP](results/scglue/umap_cao2020.png)

**Reading the UMAP:**
```
Clusters far apart = very different cell types
Clusters close together = similar cell types

Example:
Brain cells (Neuron, Astrocyte, Microglia)
→ cluster near each other!
Blood cells (T_cell, B_cell, NK_cell)
→ cluster near each other!
```

---

## 🔗 Connection to Real Project

```
This practice pipeline → Real Cao-2020 on lab server
                      → Input to scGLUE tool
                      → Input to HGT model

scGLUE connects:
RNA data (Cao-2020) + ATAC data (Domcke-2020)
Using graph neural network!

HGT model (professor's research):
Uses same single cell data
To predict TF → Gene regulation!
```

---

## 📁 Key Files
| File | Description |
|---|---|
| data/scglue/Cao-2020-practice.h5ad | Practice dataset (15.5 MB) |
| results/scglue/umap_cao2020.png | UMAP visualization |

## 🛠️ Scripts
| Script | Purpose |
|---|---|
| create_practice_data.py | Creates h5ad practice dataset |
| scanpy_analysis.py | Full Scanpy analysis pipeline |

---

## 💡 Biological Conclusions
1. **15 distinct cell types** successfully identified by clustering
2. **Perfect separation** — each cluster = exactly one cell type
3. **UMAP shows** similar cells cluster together (brain vs blood vs liver)
4. **Same pipeline** works on real Cao-2020 (needs server for 19GB file)
5. **Foundation** for scGLUE and HGT model analysis!
