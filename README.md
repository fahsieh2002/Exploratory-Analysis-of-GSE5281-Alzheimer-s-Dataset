# Exploratory-Analysis-of-GSE5281-Alzheimer's-Dataset
Exploratory analysis and gene differential expression analysis of the GSE5281 dataset using R and the Limma package.


## Overview

This project explores gene expression differences between Alzheimer's disease and normal brain tissue using the GSE5281 dataset from the Gene Expression Omnibus (GEO).

The analysis uses R to perform exploratory data analysis, principal component analysis (PCA), and differential gene expression analysis.

## Dataset

- Dataset: GSE5281

- Source: NCBI Gene Expression Omnibus

- Platform: Affymetrix Human Genome U133 Plus 2.0 Array

- Samples: 161

- Groups: Alzheimer's disease and normal controls

## Methods

Data acquisition and preprocessing using GEOquery

Exploratory data analysis and PCA

Differential gene expression analysis using limma

Visualization using ggplot2 and pheatmap

Heatmap analysis of highly variable and differentially expressed probes

## Repository Contents

Multi-Omics-Limma.Rmd: Main R Markdown analysis

figures/: Figures generated during the analysis

data/: Documentation about the dataset and data access

results/: Additional analysis outputs

## Requirements

The analysis uses R and the following packages:

tidyverse

GEOquery

limma

AnnotationDbi

glmnet

pROC

pheatmap

ggokabeito

## Reproducibility

The GEO dataset can be downloaded directly from NCBI using GEOquery. Run the R Markdown file in RStudio to reproduce the analysis.
