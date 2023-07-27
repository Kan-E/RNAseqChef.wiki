Venn diagram detects and visualizes the overlap between DEGs from multiple datasets.<br> By combining it with the count data, the count data of each intersection can be extracted, and a heatmap can be created.<br><br>

## Setting

<img src="https://raw.githubusercontent.com/Kan-E/RNAseqChef/main/manual_figure/venn setting.png" width="700"><br>

------------------------------------------------------------------------

### Input format

#### Gene list

The format of the gene list used as input is as follows.

    - The first column is gene name.
    - The second and subsequent columns do not affect the analysis.
    - The maximum number of uploads is seven.
    - File names do not use "." other than the extension.

There is no problem even if count data are included, because the second and subsequent columns do not affect the analysis.<br> Venn diagram analysis of **up to seven files** is performed, and the gene list, including each intersection of the Venn diagram, can be obtained.<br><br> 
<img src="https://raw.githubusercontent.com/Kan-E/RNAseqChef/main/www/venn_input.png" width="500">


#### Multiple count files（for integrated heatmap）

Multiple count data are integrated, and then the expression of the gene set identified by the Venn diagram is visualized.<br> The count data must fulfill the following conditions.

    - Use normalized count files, not raw count files.
    - File names do not use "." other than the extension.

<img src="https://raw.githubusercontent.com/Kan-E/RNAseqChef/main/www/input_format1.png" width="400"><br>

------------------------------------------------------------------------

#### Option: pre-zscoring

If true, each count data is z-scored before integrating multiple count data.<br> <br> 
<img src="https://raw.githubusercontent.com/Kan-E/RNAseqChef/main/www/pre-zscoring.png" width="700"><br>

------------------------------------------------------------------------

## Output

### Input gene list

A Venn diagram created from the uploaded gene list is shown.<br> For all genes included in the uploaded list, the group to which the Venn diagram belongs is displayed.<br> **How to read the gene list**<br> The group displayed in the Venn diagram is created based on the file name of the uploaded gene list (in the case of the below, day0.txt, day1.txt, and day5.txt are uploaded).<br> The common part is represented by a colon ":" (in the case of below, **day0:day1:day5** = "common part of day0, day1, day5", **day0:day1** = "common part of day0 and day1, but not day5", and **day0** = "unique part of day0".） <br> 
<img src="https://raw.githubusercontent.com/Kan-E/RNAseqChef/main/manual_figure/venn%20venn%20diagram1.png" width="700"><br>
<img src="https://raw.githubusercontent.com/Kan-E/RNAseqChef/main/manual_figure/venn%20venn%20diagram2.png" width="700"><br>

------------------------------------------------------------------------

### Integrated heatmap

Multiple count data are integrated, and then genes of the intersection of the Venn diagram are visualized by a heatmap.<br> The intersection to be visualized can be switched by selecting from "gene list".<br> Two types of integrated count tables are used as outputs.<br> The integrated normalized count is the result of combining multiple count data without the z-scoring.<br> The integrated z-scored normalized count represents the z-scored count data. If pre-z-scoring is TRUE, it will be z-scored before combining multiple data, and if pre-z-scoring is FALSE, it will be z-scored after combining the data.<br> By selecting the 'not selected' from the "gene list", it is also possible to obtain the integrated count data that contains all genes. <br> ![venn integrated heatmap](manual_figure/venn integrated heatmap.png){.class width="80%"}<br> ![venn integrated heatmap](manual_figure/venn integrated heatmap1.png){.class width="80%"}<br> ![venn integrated heatmap](manual_figure/venn integrated heatmap2.png){.class width="80%"}<br>
<img src="https://raw.githubusercontent.com/Kan-E/RNAseqChef/main/manual_figure/venn%20integrated%20heatmap.png" width="700"><br>
<img src="https://raw.githubusercontent.com/Kan-E/RNAseqChef/main/manual_figure/venn%20integrated%20heatmap1.png" width="700"><br>
<img src="https://raw.githubusercontent.com/Kan-E/RNAseqChef/main/manual_figure/venn%20integrated%20heatmap2.png" width="700"><br>

------------------------------------------------------------------------

### Enrichment analysis

Overrepresentation analysis is performed to identify the function of each cluster.<br> The gene set can be selected from the following: <br>[MSigDB hallmark gene](http://www.gsea-msigdb.org/gsea/msigdb/genesets.jsp?collection=H) <br> [KEGG](https://www.kegg.jp) <br> [Reactome](https://reactome.org) <br> [PID (Pathway Interaction Database)](https://maayanlab.cloud/Harmonizome/resource/Pathway+Interaction+Database) <br> [BioCarta](https://maayanlab.cloud/Harmonizome/dataset/Biocarta+Pathways) <br> [WikiPathways](https://www.wikipathways.org/index.php/WikiPathways) <br> [GO (biological process, cellular component, and molecular function)](http://geneontology.org) <br> [Human phenotype ontology](https://hpo.jax.org/app/) <br> [DoRothEA regulon (activator)](https://saezlab.github.io/dorothea/) <br> [DoRothEA regulon (repressor)](https://saezlab.github.io/dorothea/) <br> [Transcription factor targets](http://www.gsea-msigdb.org/gsea/msigdb/genesets.jsp?collection=TFT) <br> [miRNA target](http://www.gsea-msigdb.org/gsea/msigdb/genesets.jsp?collection=MIR) <br>

Dotplots and gene-concept network, cnet, plots are displayed as the result. <br> The group displayed by the cnet plots can be switched by selecting from the "Group" list.<br> Enrichment analysis depends on [ClusterProfiler](https://yulab-smu.top/biomedical-knowledge-mining-book/enrichplot.html). <br><br> 
<img src="https://raw.githubusercontent.com/Kan-E/RNAseqChef/main/manual_figure/venn%20enrichment1.png" width="700"><br>
<img src="https://raw.githubusercontent.com/Kan-E/RNAseqChef/main/manual_figure/venn%20enrichment.png" width="700"><br>