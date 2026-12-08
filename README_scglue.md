# Task 6 — Single Cell Analysis (Scanpy + AnnData)

> Understand h5ad format and run single cell analysis on real PBMC data

---

## 🧬 What is This Task?

Single cell analysis measures gene activity in each cell individually.
We used real human blood (PBMC) data from 10x Multiome platform.

---

## 📊 Dataset

| Parameter | Value |
|---|---|
| File | 10x-Multiome-Pbmc10k-RNA-Highly.h5ad |
| Cells | 9,631 real human blood cells |
| Genes | 2,000 highly variable genes |
| Data type | RNA + ATAC (Multi-omics) |
| Cell types | 19 immune cell types |

### Cell Types Found:
| Cell Type | Count | Function |
|---|---|---|
| CD14 Mono | 2,554 | Eat bacteria (most common!) |
| CD4 Naive | 1,382 | Helper T cell (new) |
| CD8 Naive | 1,354 | Killer T cell (new) |
| CD4 TCM | 1,113 | Helper T cell (memory) |
| NK | 403 | Natural killer cell |
| Memory B | 298 | Remembers past infections |
| HSPC | 17 | Stem cells (make all blood cells!) |

---

## 🔬 AnnData Structure (h5ad format)

```
adata.X    = expression matrix (9631 cells x 2000 genes)
adata.obs  = cell info (cell_type, nCount_RNA, percent.mt)
adata.var  = gene info (gene_name, gene_type, highly_variable)
adata.obsm = analysis results (X_pca, X_umap)
adata.obsp = cell connections (distances, connectivities)
adata.varm = gene loadings (PCs)
adata.uns  = extra info (pca, neighbors, umap settings)
```

---

## ⚙️ Analysis Pipeline

| Step | Purpose | Result |
|---|---|---|
| Normalize | Make cells comparable | Each cell sums to 10,000 |
| Log transform | Reduce extreme values | Stable values |
| PCA | Reduce 2000 genes to 30 components | X_pca in obsm |
| Neighbors | Find similar cells | connectivities in obsp |
| UMAP | Visualize in 2D | X_umap in obsm |

---

## 📈 Visualization

### UMAP — Cell Types and Quality Check
![PBMC UMAP](results/pbmc/umap_pbmc.png)

**Left:** Each color = one immune cell type

**Right:** Red = high mitochondrial % (dying cells)

---

## 🔗 Connection to Real Project

```
This PBMC data → scGLUE tool
scGLUE connects RNA + ATAC data
Using graph neural network!

Same approach as professor's HGT model!
```

---

## 💡 Key Findings
- 19 distinct immune cell types identified
- CD14 Monocytes are most abundant (26%)
- T cells form largest group overall
- HSPC stem cells rare but important (17 cells)
- Pipeline ready for scGLUE multi-omics analysis
