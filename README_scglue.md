# Task 6 — Single Cell Analysis

> Understand NGS technology, h5ad format, and analyze real PBMC data

---

## 🔬 Background Technology

### Illumina Sequencing (NGS)
```
DNA/RNA → cut into small pieces (150 letters each)
       → millions read simultaneously by machine
       → A=green, T=red, G=blue, C=yellow light
Result: millions of short reads (FASTQ file)
```

### 10X Genomics Single Cell Technology
```
Problem: Normal sequencing mixes all cells!
         Cannot tell which RNA = which cell!

Solution: 10X uses tiny oil DROPLETS
→ ONE cell + ONE bead (unique barcode) per droplet
→ Cell breaks open, RNA sticks to barcode
→ Illumina reads all RNA
→ Computer uses barcodes to separate cells!
```

### 10X Multiome (Your Data!)
| Feature | Details |
|---|---|
| Measures | RNA + ATAC in SAME cell |
| RNA | Which genes are active |
| ATAC | Which DNA regions are open |

### Complete Data Journey:
```
Human blood → 10X Multiome chip
           → Each cell gets unique barcode
           → Illumina reads RNA + ATAC
           → Cell Ranger software processes
           → h5ad file created
           → YOU analyzed with Scanpy! ✅
```

---

## 🧬 What is Single Cell Analysis?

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
| PCA | Reduce 2000 genes to 30 | X_pca in obsm |
| Neighbors | Find similar cells | connectivities in obsp |
| UMAP | Visualize in 2D | X_umap in obsm |

---

## 📈 Visualization

### UMAP — Cell Types and Quality Check
![PBMC UMAP](results/pbmc/umap_pbmc.png)

**Left:** Each color = one immune cell type

**Right:** Red = high mitochondrial % (dying cells)

---

## 💡 Key Findings
- 19 distinct immune cell types identified
- CD14 Monocytes most abundant (2,554 cells = 26%)
- Only 17 HSPC stem cells (rare but make all blood cells!)
- Good data quality (most cells low mitochondrial %)
- Pipeline ready for scGLUE multi-omics analysis

---

## 🔗 Connection to Real Project

```
This PBMC data → scGLUE (connects RNA + ATAC)
             → HGT model (professor's research)
             → Predict which TF regulates which gene!
```
