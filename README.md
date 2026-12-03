# Consistent Differential Gene Expression (DGE) Analysis Pipeline

## Author Information
**Name:** Kylie Gregory 

**Email:** gkylie@engineering.upenn.edu

**Course:** BIOM 5350 (Fall 2026)

## Description of Consistent DGE Analysis Pipeline 
**Purpose:** The purpose of this program is to identify consistently differentially expressed genes (DEGs) between dilated cardiomyopathy (DCM) and healthy (non-failing donor) groups across two independent RNA-seq datasets. 

**Data:** The two RNA-seq datasets were obtained from the National Center for Biotechnology Information (NCBI) Gene Expression Omnibus (GEO) repository, with GEO accession numbers [GSE141910](https://www.ncbi.nlm.nih.gov/geo/download/?acc=GSE141910) and [GSE116250](https://www.ncbi.nlm.nih.gov/geo/download/?acc=GSE116250). The five files used in this analysis are included in this repository and are listed below:

 1. Dataset 1 Series Matrix file: GSE141910_series_matrix.txt.gz
     - contains condition (DCM vs non-failing donor) associated with each sample 
 2. Dataset 1 Series RNA-seq raw counts matrix: GSE141910.tsv.gz
     - contains raw RNA-seq counts of a given gene ID for each sample 
 3. Dataset 2 Series Matrix file: GSE116250_series_matrix.txt.gz
     - contains condition (DCM vs non-failing donor) associated with each sample
 4. Dataset 2 Series RNA-seq raw counts matrix: GSE116250.tsv.gz
     - contains raw RNA-seq counts of a given gene ID for each sample
 5. Human gene annotation table: Human.GRCh38.p13.annot.tsv.gz
     - contains gene symbols associated with each gene ID
       
**Organization:**
The consistent DEG analysis pipeline is organized into three key steps:
- **Step 1:** Download and filter the raw counts and phenotypic data to include only DCM and non-failing donor samples. At the end of this step, the rows of the phenotypic data table match the columns of the counts data table. Specifically, each row in the counts table represents a gene ID and each column represents a sample ID. Each row in the phenotypic data table represents a sample ID and its singular column represents that sample's associated condition.
 
 - **Step 2:** Run the DESEq pipeline separately on both datasets using each set's counts and phenotypic table as inputs. First, filter to remove low count genes with 10 or less reads across all samples. Then, run DESeq() where DEGs are quantified as those having a |log2-fold change| > 1.5 using an adjusted p-value < 0.05 with the Benjamin-Hochberg correction procedure as the significance level.
 
-  **Step 3:** Run two Fisher's Exact Tests to determine if the set of overlapping downregulated and upregulated genes is significant, given the genomic background. 

**Output:**
1. Two volcano plots, one for each dataset, that illustrate the DESeq results of the 28,742 genes that were tested in both datasets, color-coded according to significance with consistent DEGs labeled.
 
2. Four tables showing the 16 genes found to be upregulated in both datasets and the 7 genes found to be downregulated in both datasets (one table for each dataset and direction combination, that includes the corresponding p-adjusted value and log2-fold change). 

## Executing the Notebook
To execute the notebook, type **git clone git@github.com:gKylie29/final-project-pipeline.git** into your terminal to create a copy of this repository on your local computer. Then, run **consistent-DGE-analysis-pipeline.ipynb** in an R kernel. Four libraries are needed to run the program and are loaded at the top of the notebook: DESeq2, tidyverse, GEOquery, and EnhancedVolcano. If not already installed, [BiocManager (at least version 3.23)](https://bioconductor.org/install/) will need to be installed to use GEOquery and EnhancedVolcano.

