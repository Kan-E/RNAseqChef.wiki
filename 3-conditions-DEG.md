3 conditions DEG detects and visualizes differentially expressed genes by EBSeq multi-comparison analysis.<br> Note: Multiple comparison analysis takes 5-10 minutes.

## Setting

<img src="https://raw.githubusercontent.com/Kan-E/RNAseqChef/main/manual_figure/cond%203%20set.png" width="800"><br>

------------------------------------------------------------------------

### Input format

The input format and settings for the "3 conditions DEG" are the same as for pair-wise DEG.<br> If you have read the description of pair-wise DEG, you do not need to read the below.<br><br>

Two types of raw count data formats can be used as input.<br>

#### 1. **raw count data** <br>

The analysis can only be performed with raw count data if the following conditions are fulfilled:

    - A file consists of only three groups of data to be analyzed.
    - The replication number is represented by the underline “_”.
    - Do not use the underline "_" for anything else. 

<img src="https://raw.githubusercontent.com/Kan-E/RNAseqChef/main/www/input_format1.png" width="400"><br>

------------------------------------------------------------------------

#### 2. **raw count data + metadata** <br>

This format can be used if the above conditions are not fulfilled, for example, if the sample name is an accession number, or if the raw count data contain extra information that is not the subject of analysis.<br> Metadata must contain the following information:

    - The first column is the sample names used in the raw count data.（e.g., accession number）
    - The second column is the corresponding sample name that matches the sample name in the first column. (e.g. Control_1)
    - The third and subsequent columns do not affect the analysis.

<img src="https://raw.githubusercontent.com/Kan-E/RNAseqChef/main/www/input_format2.png" width="400"><br>

------------------------------------------------------------------------

#### 3. **Recode.Rdata** <br>

When you previously performed 3 conditions DEG and obtained "Recode.Rdata" file by clicking the 'Download summary' button, you can use this option to skip the time-consuming EBSeq analysis.

------------------------------------------------------------------------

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
<img src="https://raw.githubusercontent.com/Kan-E/RNAseqChef/main/manual_figure/cond 3 input.png" width="700"><br>

------------------------------------------------------------------------

### Result overview

Three types of clustering analyses are performed: principal component analysis (PCA), multidimensional scaling (MDS), and hierarchical clustering with the ward.D2.<br> An EBSeq multi-comparison analysis is performed to detect the DEGs. Scatter plots and heatmaps are displayed as a result of the DEG analysis.<br> By visualizing DEGs under all three conditions, the characteristics of gene expression under each condition were extracted.<br> The result table data of the DEG analysis are displayed.<br><br>

<img src="https://raw.githubusercontent.com/Kan-E/RNAseqChef/main/manual_figure/cond%203%20overview1.png" width="700"><br>
<img src="https://raw.githubusercontent.com/Kan-E/RNAseqChef/main/manual_figure/cond%203%20overview2.png" width="700"><br>
<img src="https://raw.githubusercontent.com/Kan-E/RNAseqChef/main/manual_figure/cond%203%20overview3.png" width="700"><br>

------------------------------------------------------------------------

### GOI (Genes of interest) profiling

Scatter plot is shown.<br> By selecting genes from the GOI list, only the GOI can be labeled among the points displayed in the volcano plot.<br> The x- and y-axis ranges could be freely changed by operating the slide bar.<br> A heatmap and boxplot of the genes selected from the GOI list are displayed.<br><br> 
<img src="https://raw.githubusercontent.com/Kan-E/RNAseqChef/main/manual_figure/cond%203%20goi1.png" width="700"><br>
<img src="https://raw.githubusercontent.com/Kan-E/RNAseqChef/main/manual_figure/cond%203%20goi2.png" width="700"><br><br> 

You can also select genes by drawing the box on the scatter plot.<br><br> 
<img src="https://raw.githubusercontent.com/Kan-E/RNAseqChef/main/manual_figure/cond%203%20goi3.png" width="700"><br> 

------------------------------------------------------------------------

### Enrichment analysis

Overrepresentation analysis is performed to identify the function of DEGs.<br> The gene set can be selected from the following: <br>[MSigDB hallmark gene](http://www.gsea-msigdb.org/gsea/msigdb/genesets.jsp?collection=H) <br> [KEGG](https://www.kegg.jp) <br> [Reactome](https://reactome.org) <br> [PID (Pathway Interaction Database)](https://maayanlab.cloud/Harmonizome/resource/Pathway+Interaction+Database) <br> [BioCarta](https://maayanlab.cloud/Harmonizome/dataset/Biocarta+Pathways) <br> [WikiPathways](https://www.wikipathways.org/index.php/WikiPathways) <br> [GO (biological process, cellular component, and molecular function)](http://geneontology.org) <br> [Human phenotype ontology](https://hpo.jax.org/app/) <br> [DoRothEA regulon (activator)](https://saezlab.github.io/dorothea/) <br> [DoRothEA regulon (repressor)](https://saezlab.github.io/dorothea/) <br> [Transcription factor targets](http://www.gsea-msigdb.org/gsea/msigdb/genesets.jsp?collection=TFT) <br> [miRNA target](http://www.gsea-msigdb.org/gsea/msigdb/genesets.jsp?collection=MIR) <br>

Dotplots and gene-concept network, cnet, plots are displayed as the result. <br> Enrichment analysis depends on [ClusterProfiler](https://yulab-smu.top/biomedical-knowledge-mining-book/enrichplot.html). <br> 
<img src="https://raw.githubusercontent.com/Kan-E/RNAseqChef/main/manual_figure/cond%203%20enrichment1.png" width="700"><br>


