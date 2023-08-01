**Pair-wise DEG** detects and visualizes differentially expressed genes. This function executes a series of pairwise DEG analyses such as “DEG (differentially expressed gene) detection”, “clustering analysis”, and “enrichment analysis”.

## Setting

<img src="https://raw.githubusercontent.com/Kan-E/RNAseqChef/main/manual_figure/pair-wise%20set.png" width="700"><br>

------------------------------------------------------------------------

### Input format

Three types of raw count data format can be used as inputs.<br> The upload format can be switched by clicking a button, as shown below.<br> <img src="https://raw.githubusercontent.com/Kan-E/RNAseqChef/main/manual_figure/input%20switch.png" width="1000"><br>

#### 1. **raw count data** <br>

The analysis can only be performed with raw count data if the following conditions are fulfilled:

    - A file consists of only two groups of data to be analyzed.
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

#### 3. **raw count data (Batch mode)** <br>

Batch processing can only be performed with raw count data if the following conditions are satisfied.

    - A file consists of only two groups of data to be analyzed. 
    - The replication number is represented by the underline "_". 
    - Do not use the underline "_" for anything else. In this batch mode, the resulting data can not be displayed in the output panel.

    
The zip files can be obtained, including clustering, MA_plot, DEG_result, DEG count data (up and down), and normalized count data, by clicking the download button. <br>
<img src="https://raw.githubusercontent.com/Kan-E/RNAseqChef/main/www/input_format1.png" width="400"><br>

------------------------------------------------------------------------

#### DEG analysis method

The following three types of DEG analysis can be selected.

-   [DESeq2](https://genomebiology.biomedcentral.com/articles/10.1186/s13059-014-0550-8)
-   [edgeR](https://academic.oup.com/bioinformatics/article/26/1/139/182458)
-   [EBSeq](https://academic.oup.com/bioinformatics/article/29/8/1035/228913) <br>

#### FDR, False Discovery Rate, method

The following three types of FDR methods can be selected if the DEG analysis method is DESeq2 or edgeR.

-   BH, Benjamini-Hochberg method (default)
-   Qvalue, Storey method
-   [IHW, Independent Hypothesis Weighting](https://www.nature.com/articles/nmeth.3885) <br>

#### Species

The following analysis is performed by selecting the dataset species.

    - Conversion to gene symbols if the gene name is ENSEMBL ID
    - Enrichment analysis
<br>

#### Cut-off conditions

Three types of thresholds can be set: **fold change**, **FDR**, and **base mean**. <br>

#### Option: normalized count input

The base mean cut-off can be set using the uploaded normalized count data, such as TPM counts.<br> The y-axis of the boxplot can be displayed using the uploaded normalized count data.<br>Note: Uploading raw count data is not unnecessary. <br> <br>

------------------------------------------------------------------------

## Output

### Input Data

The uploaded raw count data are displayed.<br> In the case of the "Raw count data + metadata" format, it also displays the raw count data that is re-defined using the uploaded metadata. <br><br>
<img src="https://raw.githubusercontent.com/Kan-E/RNAseqChef/main/manual_figure/pair-wise%20input.png" width="600"><br>

------------------------------------------------------------------------

### Result overview

Three types of clustering analyses are performed: principal component analysis (PCA), multidimensional scaling (MDS), and hierarchical clustering with the ward.D2.<br> The DEG analysis that is selected in the setting panel is performed to detect DEGs.  The MA plot and heatmap are displayed as a result of DEG analysis.<br> The result table data of the DEG analysis are displayed.<br><br> 
<img src="https://raw.githubusercontent.com/Kan-E/RNAseqChef/main/manual_figure/pair_result_overview.png" width="600"><br>

------------------------------------------------------------------------

### GOI (Genes of interest) profiling

Volcano plot is shown.<br> By selecting genes from the GOI list, only the GOI can be labeled among the points displayed in the volcano plot.<br> The x- and y-axis ranges could be freely changed by operating the slide bar.<br> A heatmap and boxplot of the genes selected from the GOI list are displayed.<br><br> 
<img src="https://raw.githubusercontent.com/Kan-E/RNAseqChef/main/manual_figure/pair-wise GOI profiling1.png" width="600"><br>
<img src="https://raw.githubusercontent.com/Kan-E/RNAseqChef/main/manual_figure/pair-wise GOI profiling2.png" width="600"><br><br> 

You can also select genes by drawing the box on the volcano plot.<br><br> 
<img src="https://raw.githubusercontent.com/Kan-E/RNAseqChef/main/manual_figure/pair-wise GOI profiling3.png" width="600"><br>

------------------------------------------------------------------------

### Enrichment analysis

Over-representation analysis and GSEA (gene set enrichment analysis), are performed to identify the function of DEGs.<br> The gene set can be selected from the following: <br>[MSigDB hallmark gene](http://www.gsea-msigdb.org/gsea/msigdb/genesets.jsp?collection=H) <br> [KEGG](https://www.kegg.jp) <br> [Reactome](https://reactome.org) <br> [PID (Pathway Interaction Database)](https://maayanlab.cloud/Harmonizome/resource/Pathway+Interaction+Database) <br> [BioCarta](https://maayanlab.cloud/Harmonizome/dataset/Biocarta+Pathways) <br> [WikiPathways](https://www.wikipathways.org/index.php/WikiPathways) <br> [GO (biological process, cellular component, and molecular function)](http://geneontology.org) <br> [Human phenotype ontology](https://hpo.jax.org/app/) <br> [DoRothEA regulon (activator)](https://saezlab.github.io/dorothea/) <br> [DoRothEA regulon (repressor)](https://saezlab.github.io/dorothea/) <br> [Transcription factor targets](http://www.gsea-msigdb.org/gsea/msigdb/genesets.jsp?collection=TFT) <br> [miRNA target](http://www.gsea-msigdb.org/gsea/msigdb/genesets.jsp?collection=MIR) <br>

Dotplots, GSEA plots, and gene-concept network, cnet, plots are displayed as the result. <br> Enrichment analysis depends on [ClusterProfiler](https://yulab-smu.top/biomedical-knowledge-mining-book/enrichplot.html). <br> 
<img src="https://raw.githubusercontent.com/Kan-E/RNAseqChef/main/manual_figure/pair-wise enrichment analysis.png" width="600"><br>