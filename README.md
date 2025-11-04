Examination of Gene Expression by IRIS-EDA: A Reproducibility Study
Overview

This project replicates and evaluates the analytical workflow of IRIS-EDA, an integrated platform for RNA-Seq data analysis. By applying IRIS-EDA’s exploratory and differential gene expression (DGE) methods to human embryonic transcriptomic data, the study examines its reproducibility, accessibility, and biological relevance.

Objectives

Reproduce IRIS-EDA’s main exploratory data analysis (EDA) pipeline.

Perform PCA, correlation, clustering, and DGE on embryonic RNA-Seq data.

Assess the platform’s reproducibility and ease of use.

Identify genes and transcriptional patterns across developmental stages.

Dataset

Source: Yan et al., Nature Structural & Molecular Biology (2013)

Description: Single-cell RNA-Seq data from 124 human embryonic and stem cells.

Organism: Homo sapiens

Methods

Quality control and normalization of bulk RNA-Seq data.

Gene filtering and expression distribution analysis.

Correlation heatmaps and hierarchical clustering.

Principal Component Analysis (PCA).

Differential Gene Expression (DGE) analysis.

Key Findings

Distinct clustering of early (oocyte, zygote) and late (morula, hESC) stages.

Identification of key differentially expressed genes (e.g., TPRXL, GDF9, PDE8B).

Validation of IRIS-EDA as an efficient, reproducible, and accessible RNA-Seq analysis framework.

Technologies

R / Bioconductor

IRIS-EDA

DESeq2, edgeR, limma

ggplot2, pheatmap

Citation

Monier et al. (2019). IRIS-EDA: An Integrated RNA-Seq Interpretation System for Gene Expression Data Analysis. PLoS Comput Biol 15(2): e1006792.
