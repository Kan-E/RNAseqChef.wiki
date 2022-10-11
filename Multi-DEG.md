Multi DEG detects and visualizes differentially expressed genes by LRT(likelihood ratio test) DESeq2.<br>

## Setting

<img src="https://raw.githubusercontent.com/Kan-E/RNAseqChef/main/manual_figure/multi%20set.png" width="700"><br>

------------------------------------------------------------------------

### Input format

Two types of raw count data formats can be used as input.<br>

#### 1. **raw count data** <br>

The analysis can only be performed with raw count data if the following conditions are fulfilled:

    - The replication number is represented by the underline “_”.
    - Do not use the underline "_" for anything else. 

<img src="https://raw.githubusercontent.com/Kan-E/RNAseqChef/main/www/input_format1.png" width="400"><br>

------------------------------------------------------------------------

#### 2. **raw count data + metadata** <br>

In this format, the results of a two-factor multiple comparison can be visualized. Metadata must contain the following information:

    - The first column is the sample name used in the raw count data.
    - In the first column, the replication number is represented by the underline “_”.
    - The second column is the corresponding first condition name that matches the sample name in the first column. 
    - The third is the corresponding second condition name that matches the sample name in the first column. 

<img src="https://raw.githubusercontent.com/Kan-E/RNAseqChef/main/www/input_format_multi.png" width="400"><br>

------------------------------------------------------------------------

#### FDR, False Discovery Rate, method

The following three types of FDR methods can be selected if the DEG analysis method is DESeq2 or edgeR.

-   BH, Benjamini-Hochberg method (default)
-   Qvalue, Storey method
-   [IHW, Independent Hypothesis Weighting](https://www.nature.com/articles/nmeth.3885) <br>

#### Species

The following analysis is performed by selecting the dataset species.

    - Conversion to gene symbols if the gene name is ENSEMBL ID
    - Enrichment analysis

#### Cut-off conditions

Three types of thresholds can be set: **fold change**, **FDR**, and **base mean**. <br>

#### Option: normalized count input

The base mean cut-off can be set using the uploaded normalized count data, such as TPM counts.<br> The y-axis of the boxplot can be displayed using the uploaded normalized count data.<br>Note: Uploading raw count data is not unnecessary. <br> 

------------------------------------------------------------------------

## Output

### Input Data

The uploaded raw count data are displayed.<br> In the case of the "Raw count data + metadata" format, the raw count data that is re-defined using the uploaded metadata. <br><br> 
<img src="https://raw.githubusercontent.com/Kan-E/RNAseqChef/main/manual_figure/multi%20input1.png" width="700"><br>
<img src="https://raw.githubusercontent.com/Kan-E/RNAseqChef/main/manual_figure/multi%20input2.png" width="700"><br>

------------------------------------------------------------------------

### Result overview

Four types of clustering analyses are performed: principal component analysis (PCA), multidimensional scaling (MDS), hierarchical clustering with ward.D2, and UMAP (uniform manifold approximation and projection).<br> The result table data of the DEG analysis are displayed.<br><br>

n_neighbors in UMAP control how UMAP balances the local versus global structure in the data.<br> Low values of n_neighbors force UMAP to concentrate on very local structures, whereas large values push UMAP to look at the larger neighborhoods of each point.<br>  In the case of a small number of samples, n_neighbors should be small.<br><br> 
<img src="https://raw.githubusercontent.com/Kan-E/RNAseqChef/main/manual_figure/multi%20overview1.png" width="700"><br>
<img src="https://raw.githubusercontent.com/Kan-E/RNAseqChef/main/manual_figure/multi%20overview2.png" width="700"><br>

------------------------------------------------------------------------

### Divisive clustering

Hierarchical clustering is performed using a top-down clustering approach.<br> The cluster number is automatically determined.<br> Boxplots showing the gene expression patterns of each cluster are shown.<br> The result table data showing the relationships between genes and clusters are displayed.<br> Overrepresentation analysis is performed to identify the function of each cluster.<br> The gene set can be selected from the following: <br>[MSigDB hallmark gene](http://www.gsea-msigdb.org/gsea/msigdb/genesets.jsp?collection=H) <br> [KEGG](https://www.kegg.jp) <br> [Reactome](https://reactome.org) <br> [PID (Pathway Interaction Database)](https://maayanlab.cloud/Harmonizome/resource/Pathway+Interaction+Database) <br> [BioCarta](https://maayanlab.cloud/Harmonizome/dataset/Biocarta+Pathways) <br> [WikiPathways](https://www.wikipathways.org/index.php/WikiPathways) <br> [GO (biological process, cellular component, and molecular function)](http://geneontology.org) <br> [Human phenotype ontology](https://hpo.jax.org/app/) <br> [DoRothEA regulon (activator)](https://saezlab.github.io/dorothea/) <br> [DoRothEA regulon (repressor)](https://saezlab.github.io/dorothea/) <br> [Transcription factor targets](http://www.gsea-msigdb.org/gsea/msigdb/genesets.jsp?collection=TFT) <br> [miRNA target](http://www.gsea-msigdb.org/gsea/msigdb/genesets.jsp?collection=MIR) <br>

Dotplots and gene-concept network, cnet, plots are displayed as the result. <br> The group displayed by the cnet plot can be switched by selecting from the "Group" list.<br> Enrichment analysis depends on [ClusterProfiler](https://yulab-smu.top/biomedical-knowledge-mining-book/enrichplot.html). <br><br>

**Select a pair for fold change cut-off**<br> The fold change between the two groups is subject to “the cut-off condition” in the setting panel<br> This function is effective for extracting genes that change remarkably between specific groups.<br>

**Most significant genes**<br> The DEGs after cut-off are extracted in ascending order of FDR, and clustering analysis is performed.<br> If there are too many DEGs after the cut-off, there is a risk of freezing due to server memory, thus narrowing down the genes to be analyzed.<br>

<img src="https://raw.githubusercontent.com/Kan-E/RNAseqChef/main/manual_figure/multi%20divisive.png" width="700"><br>
<img src="https://raw.githubusercontent.com/Kan-E/RNAseqChef/main/manual_figure/multi%20divisive1.png" width="700"><br>
<img src="https://raw.githubusercontent.com/Kan-E/RNAseqChef/main/manual_figure/multi%20divisive2.png" width="700"><br>
<img src="https://raw.githubusercontent.com/Kan-E/RNAseqChef/main/manual_figure/multi%20divisive3.png" width="700"><br>
<img src="https://raw.githubusercontent.com/Kan-E/RNAseqChef/main/manual_figure/multi%20divisive4.png" width="700"><br>
<img src="https://raw.githubusercontent.com/Kan-E/RNAseqChef/main/manual_figure/multi%20divisive5.png" width="700"><br>

------------------------------------------------------------------------

### k-means clustering

k-means clustering is performed.<br> The number of clusters can be changed by operating a slide bar.<br> Boxplots showing the gene expression patterns of each cluster are shown.<br> The result table data showing the relationships between genes and clusters are displayed.<br>

Overrepresentation analysis is performed to identify the function of each cluster.<br>

**Select a pair for fold change cut-off**<br> The fold change between the two groups is subject to “the cut-off condition” in the setting panel<br> This function is effective for extracting genes that change remarkably between specific groups.<br>

**Most significant genes**<br> The DEGs after cut-off are extracted in ascending order of FDR, and clustering analysis is performed.<br> If there are too many DEGs after the cut-off, there is a risk of freezing due to server memory, thus narrowing down the genes to be analyzed.<br>

<img src="https://raw.githubusercontent.com/Kan-E/RNAseqChef/main/manual_figure/multi%20kmeans1.png" width="700"><br>
<img src="https://raw.githubusercontent.com/Kan-E/RNAseqChef/main/manual_figure/multi%20kmeans2.png" width="700"><br>
<img src="https://raw.githubusercontent.com/Kan-E/RNAseqChef/main/manual_figure/multi%20kmeans3.png" width="700"><br>
<img src="https://raw.githubusercontent.com/Kan-E/RNAseqChef/main/manual_figure/multi%20kmeans4.png" width="700"><br>
<img src="https://raw.githubusercontent.com/Kan-E/RNAseqChef/main/manual_figure/multi%20kmeans5.png" width="700"><br>
<img src="https://raw.githubusercontent.com/Kan-E/RNAseqChef/main/manual_figure/multi%20kmeans6.png" width="700"><br>

------------------------------------------------------------------------

### GSEA

GSEA (gene set enrichment analysis) is performed to identify the function of each cluster.<br> The gene set can be selected from the following: <br>[MSigDB hallmark gene](http://www.gsea-msigdb.org/gsea/msigdb/genesets.jsp?collection=H) <br> [KEGG](https://www.kegg.jp) <br> [Reactome](https://reactome.org) <br> [PID (Pathway Interaction Database)](https://maayanlab.cloud/Harmonizome/resource/Pathway+Interaction+Database) <br> [BioCarta](https://maayanlab.cloud/Harmonizome/dataset/Biocarta+Pathways) <br> [WikiPathways](https://www.wikipathways.org/index.php/WikiPathways) <br> [GO (biological process, cellular component, and molecular function)](http://geneontology.org) <br> [Human phenotype ontology](https://hpo.jax.org/app/) <br> [DoRothEA regulon (activator)](https://saezlab.github.io/dorothea/) <br> [DoRothEA regulon (repressor)](https://saezlab.github.io/dorothea/) <br> [Transcription factor targets](http://www.gsea-msigdb.org/gsea/msigdb/genesets.jsp?collection=TFT) <br> [miRNA target](http://www.gsea-msigdb.org/gsea/msigdb/genesets.jsp?collection=MIR) <br>

Enrichment analysis depends on [ClusterProfiler](https://yulab-smu.top/biomedical-knowledge-mining-book/enrichplot.html). <br><br>

<img src="https://raw.githubusercontent.com/Kan-E/RNAseqChef/main/manual_figure/multi%20GSEA.png" width="700"><br>
