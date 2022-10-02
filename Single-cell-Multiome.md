## Introduction

Single-cell multimode is another exciting technological advance using which we
can measure the transcriptome and epigenome from the same cell.  While the
quality of each modality is marginally lower than performing these
experiments on separate cells, the ability to measure transcriptome + epigenome
in the same cells provides an fantastic resolution for analysis and modeling.
The 10X description is available
[here](https://www.10xgenomics.com/products/single-cell-multiome-atac-plus-gene-expression).
Plate based technique, Share-seq is described
[here](https://www.nature.com/articles/s41576-020-00308-6). An important thing
to remember is that in mulitome-seq, nuclear RNA and not cellular RNA is
measured.

## Analysis

The analysis for the most part follows the same procedure for performing analysis of scRNA and scATAC separately with a few additions:
* Filtering cells: Cells are filtered based on RNA fragments, mitochondrial fractions and ATAC fraction of reads in peaks.
* ATAC analysis is performed using the subset cells from the RNA analysis
* Comparisons to check clustering and diffusion maps are consistent across the different data modalities.


## Notebooks
We will use the [10X PBMC dataset](https://support.10xgenomics.com/single-cell-multiome-atac-gex/datasets/1.0.0/pbmc_unsorted_10k) as a case study for analysis notebooks
* RNA modality notebook is [here](https://github.com/settylab/single-cell-primers/blob/main/notebooks/PBMC-multiome-RNA.ipynb)
* ATAC modality notebook is [here](https://github.com/settylab/single-cell-primers/blob/main/notebooks/PBMC-multiome-ATAC.ipynb)
* Comparative analysis notebook is [here](https://github.com/settylab/single-cell-primers/blob/main/notebooks/PBMC-multiome-RNA-ATAC-comparative-analysis.ipynb)


## Multi-sample analysis
To analyze multiple sample simultaneously, follow the RNA notebook [here](https://github.com/settylab/single-cell-primers/blob/main/notebooks/BM-multisample-multiome-RNA.ipynb) and the ArchR script [here](https://github.com/settylab/single-cell-primers/blob/main/scripts/BM-multisample-multiome-ATAC-ArchR-preprocessing.R). ATAC modality notebook can be adopted from the single sample notebook.  
