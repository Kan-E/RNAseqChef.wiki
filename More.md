## Volcano navi

Volcano navi shows volcano plot.<br> The input format is as follows.

    - The first column is gene name.
    - A file includes columns named "log2FoldChange" and "padj".
    - Other columns do not affect the analysis.

You can use not only RNA-seq data but also other omics data.<br> By selecting genes from the GOI list, only the GOI can be labeled among the points displayed in the volcano plot.<br> The x- and y-axis ranges could be freely changed by operating the slide bar.<br> When the normalized count data are uploaded, the heatmap and boxplot of the genes selected from the GOI list are displayed.<br>
<img src="https://raw.githubusercontent.com/Kan-E/RNAseqChef/main/manual_figure/volcano%20navi.png" width="1000"><br>

------------------------------------------------------------------------

## MSigDB gene set

The gene sets registered with [MSigDB (Molecular Signatures Data Base)](http://www.gsea-msigdb.org/gsea/msigdb/genesets.jsp) can be downloaded in this section.<br>

<img src="https://raw.githubusercontent.com/Kan-E/RNAseqChef/main/manual_figure/MSigDB.png" width="1000"><br>

------------------------------------------------------------------------

## DoRothEA regulon

[DoRothEA (Discriminant Regulon Expression Analysis)](https://saezlab.github.io/dorothea/) allows you to browse the data of DoRothEA.<br> By entering the gene name in "Target name for TF search" and "TF name for target search", bi-directional search of "transcription factor ⇄ target gene" is possible.<br> 
**Confidence** <br>
The official page recommends data with reliable **confidence A-C**.<br>
Enrichment analysis using RNAseqChef uses data with **confidence A-C** to increase the accuracy of transcription factor prediction.<br>

<img src="https://raw.githubusercontent.com/Kan-E/RNAseqChef/main/manual_figure/DoRothEA1.png" width="1000"><br>
<img src="https://raw.githubusercontent.com/Kan-E/RNAseqChef/main/manual_figure/DoRothEA2.png" width="1000"><br>
