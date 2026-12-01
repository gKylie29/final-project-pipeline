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
The DEG analysis pipeline consists is organized into three key steps. 
- **Step 1:** Download and filter the raw counts and phenotypic data to   include only DCM and non-failing donor samples. At the end of this step, the rows of the phenotypic data table match the columns of the counts data table. Specifically, each row in the counts table represents a gene ID and each column represents a sample ID. Each row in the phenotypic data table represents a sample ID and its singular column represents that sample's associated condition.
 
 - **Step 2:** Run the DESEq pipeline separately on both datasets using each set's counts and phenotypic table as inputs. First, filter to remove low count genes with less than 10 reads across all samples. Then, run DESeq() where DEGs are quantified as those having a |log2-fold change| >1.5 using an adjusted p-value < 0.05 with the Benjamin-Hochberg correction procedure as the significance level.
 
-  **Step 3**

**Output:**
1. Two volcano plots, one for each dataset, illustrating the results from DESeq. The plots show the same 28742 genes that were tested in both datasets, color-coded according to significance. For dataset 1, the 23 genes consistently differentially expressed are labeled and colored in red, the 198 genes found to be differentially expressed only in dataset 1 are colored in blue, and the 28521 genes found to be non-significant are colored in gold. For dataset 2, the same 23 consistently differentially expressed genes are labeled and colored in red, the 18 genes found to be differentially expressed only in dataset 2 are colored in blue, and the 28701 genes found to be non-significant are colored in gold.

2. Four tables:
- 16 by 8 table showing the 16 genes found to be upregulated in both datasets, with their corresponding adjusted p-value from the DESeq results on dataset 1.
- 16 by 8 table showing the 16 genes found to be upregulated in both datasets, with their corresponding adjusted p-value from the DESeq results on dataset 2.
- 7 by 8 table showing the 7 genes found to be downregulated in both datasets, with their corresponding adjusted p-value from the DESeq results on dataset 1.
- 7 by 8 table showing the 16 genes found to be downregulated in both datasets, with their corresponding adjusted p-value from the DESeq results on dataset 2.


## Executing the Program

