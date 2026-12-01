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
       
Organization:

Output:

## Executing the Program

