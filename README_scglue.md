# Task 6 — Single Cell Analysis (Scanpy + AnnData)

> Understand NGS technology, h5ad format, and run single cell analysis on real PBMC data

---

## 🔬 Background Technology

### Illumina Sequencing (NGS)
```
DNA/RNA → cut into small pieces (150 letters each)
       → millions read simultaneously by machine
       → colored light flashes for each letter:
          A=green, T=red, G=blue, C=yellow
       → computer converts colors to sequence
Result: millions of short DNA/RNA reads (FASTQ file)
```

### 10X Genomics Single Cell Technology
```
Problem: Normal sequencing mixes all cells together
         Cannot tell which RNA came from which cell!

Solution: 10X uses tiny oil DROPLETS
Each droplet contains:
→ ONE cell
→ ONE bead with unique BARCODE (ID label)

Cell breaks open inside droplet
RNA sticks to barcode
Illumina reads all RNA
Computer uses barcodes to separate cells!
```

### 10X Multiome (Your Data!)
| Feature | Details |
|---|---|
| Measures | RNA + ATAC in SAME cell |
| RNA | Which genes are active |
| ATAC | Which DNA regions are open |
| Result | Complete picture of each cell |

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
---

## 🧪 CRISPRa Dataset Analysis (Norman 2019)

### What is CRISPRa?
- **CRISPRi** = turns gene OFF (silencing)
- **CRISPRa** = turns gene ON (activation)
- Norman 2019 uses **CRISPRa** to activate genes
- Goal: What happens to cell when gene X is activated?

### Dataset:
| Parameter | Value |
|---|---|
| Source | HuggingFace (Angione-Lab/scFATE-datasets) |
| Cells | 108,497 human K562 cells |
| Genes | 5,397 genes |
| Perturbations | 241 unique (single + combo) |

### Perturbation Types:
| Type | Example | Cells |
|---|---|---|
| Control | NegCtrl0 | 8,907 |
| Single gene | KLF1, BAK1 | 66,409 |
| Combo (2 genes) | KLF1+MAP2K6 | 42,088 |

### Pipeline:
| Step | Result |
|---|---|
| Load h5ad | 108,497 x 5,397 matrix |
| Normalize + Log | Each cell = 10,000 counts |
| PCA (30) | Reduce dimensions |
| Neighbors + UMAP | 2D visualization |

### UMAP:
![CRISPR UMAP](results/crispr/umap_crispr.png)

- **Left:** Green = Control, Red = Perturbed cells
- **Right:** Each color = different gene activated
- Different perturbations move cells to different UMAP regions

---

## 🧪 CRISPRa Dataset Analysis (Norman 2019)

### What is CRISPRa?
- **CRISPRi** = turns gene OFF (silencing)
- **CRISPRa** = turns gene ON (activation)
- Norman 2019 uses **CRISPRa** to activate genes
- Goal: What happens to cell when gene X is activated?

### Dataset:
| Parameter | Value |
|---|---|
| Source | HuggingFace (Angione-Lab/scFATE-datasets) |
| Cells | 108,497 human K562 cells |
| Genes | 5,397 genes |
| Perturbations | 241 unique (single + combo) |

### Perturbation Types:
| Type | Example | Cells |
|---|---|---|
| Control | NegCtrl0 | 8,907 |
| Single gene | KLF1, BAK1 | 66,409 |
| Combo (2 genes) | KLF1+MAP2K6 | 42,088 |

### Pipeline:
| Step | Result |
|---|---|
| Load h5ad | 108,497 x 5,397 matrix |
| Normalize + Log | Each cell = 10,000 counts |
| PCA (30) | Reduce dimensions |
| Neighbors + UMAP | 2D visualization |

### UMAP:
![CRISPR UMAP](results/crispr/umap_crispr.png)

- **Left:** Green = Control, Red = Perturbed cells
- **Right:** Each color = different gene activated
- Different perturbations move cells to different UMAP regions

---

## 🧪 CRISPRa Dataset Analysis (Norman 2019)

### What is CRISPRa?
- **CRISPRi** = turns gene OFF (silencing)
- **CRISPRa** = turns gene ON (activation)
- Norman 2019 uses **CRISPRa** to activate genes
- Goal: What happens to cell when gene X is activated?

### Dataset:
| Parameter | Value |
|---|---|
| Source | HuggingFace (Angione-Lab/scFATE-datasets) |
| Cells | 108,497 human K562 cells |
| Genes | 5,397 genes |
| Perturbations | 241 unique (single + combo) |

### Perturbation Types:
| Type | Example | Cells |
|---|---|---|
| Control | NegCtrl0 | 8,907 |
| Single gene | KLF1, BAK1 | 66,409 |
| Combo (2 genes) | KLF1+MAP2K6 | 42,088 |

### Pipeline:
| Step | Result |
|---|---|
| Load h5ad | 108,497 x 5,397 matrix |
| Normalize + Log | Each cell = 10,000 counts |
| PCA (30) | Reduce dimensions |
| Neighbors + UMAP | 2D visualization |

### UMAP:
![CRISPR UMAP](results/crispr/umap_crispr.png)

- **Left:** Green = Control, Red = Perturbed cells
- **Right:** Each color = different gene activated
- Different perturbations move cells to different UMAP regions

