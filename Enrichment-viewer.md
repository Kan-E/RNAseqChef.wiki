Enrichment viewer determines and visualizes the biological functions of the gene sets of interest.<br> By using the result table data of the Venn diagram and k-means clustering as input files, the functions of the identified gene groups can be compared and visualized. <br><br>

## Setting

<img src="https://raw.githubusercontent.com/Kan-E/RNAseqChef/main/manual_figure/enrich%20set.png" width="700"><br>

------------------------------------------------------------------------

### Input format

## single file upload
The format of the gene list used as input is as follows.<br>

    - The first column is the gene name.
    - The second column is the corresponding group name that matches the gene name in the first column.
    - The third and subsequent columns do not affect the analysis.

There is no problem even if count data is included because the third and subsequent columns do not affect the analysis.<br> The table data obtained by Venn diagram or k-means clustering can be used without changing the format.<br><br>
<img src="https://raw.githubusercontent.com/Kan-E/RNAseqChef/main/www/input_format_enrich.png" width="400"><br>

## multiple files upload
The format of the gene list used as input is as follows.<br>

    - The first column is the gene name.
    - The second and subsequent columns do not affect the analysis.
    - File names are used as group names.
    - File names do not use `.` other than the extension.

This format is the same as the input format of the "Venn diagram" section.

------------------------------------------------------------------------

#### Species

The following analysis is performed by selecting the dataset species.

    - Conversion to gene symbols if the gene name is ENSEMBL ID
    - Enrichment analysis

------------------------------------------------------------------------

#### Most significant pathways

You can change the number of pathways displayed in the graphs. <br>

------------------------------------------------------------------------

## Output

### Input gene list for enrichment analysis

The uploaded gene list is displayed.<br>
<img src="https://raw.githubusercontent.com/Kan-E/RNAseqChef/main/manual_figure/enrich%20input1.png" width="700"><br>

------------------------------------------------------------------------

### Enrichment analysis

Overrepresentation analysis is performed to identify the function of gene sets.<br> The gene set can be selected from the following:<br> [MSigDB hallmark gene](http://www.gsea-msigdb.org/gsea/msigdb/genesets.jsp?collection=H) <br> [KEGG](https://www.kegg.jp) <br> [Reactome](https://reactome.org) <br> [PID (Pathway Interaction Database)](https://maayanlab.cloud/Harmonizome/resource/Pathway+Interaction+Database) <br> [BioCarta](https://maayanlab.cloud/Harmonizome/dataset/Biocarta+Pathways) <br> [WikiPathways](https://www.wikipathways.org/index.php/WikiPathways) <br> [GO (biological process, cellular component, and molecular function)](http://geneontology.org) <br> [Human phenotype ontology](https://hpo.jax.org/app/) <br> [DoRothEA regulon (activator)](https://saezlab.github.io/dorothea/) <br> [DoRothEA regulon (repressor)](https://saezlab.github.io/dorothea/) <br> [Transcription factor targets](http://www.gsea-msigdb.org/gsea/msigdb/genesets.jsp?collection=TFT) <br> [miRNA target](http://www.gsea-msigdb.org/gsea/msigdb/genesets.jsp?collection=MIR) <br>

Dotplots and gene-concept network, cnet, plots are displayed as the result. <br> The group displayed by the cnet plots can be switched by selecting from the "Group" list.<br> Enrichment analysis depends on [ClusterProfiler](https://yulab-smu.top/biomedical-knowledge-mining-book/enrichplot.html). <br> 
<img src="https://raw.githubusercontent.com/Kan-E/RNAseqChef/main/manual_figure/enrich%20enrichment1.png" width="700"><br>
<img src="https://raw.githubusercontent.com/Kan-E/RNAseqChef/main/manual_figure/enrich%20enrichment2.png" width="700"><br>

------------------------------------------------------------------------

### Promoter motif analysis

Promoter motif analysis identifies the DNA-binding motifs that enrich the promoter region of each gene group.<br> Species: human (hg19) or mouse (mm10)<br> 
Upstream: upstream range from the TSS <br> 
Downstream: downstream range from the TSS<br> 
padj: threshold for dotplot<br> 
Press "Start" button to start the analysis.<br><br>

By selecting a motif of interest from the "Motif table", you can display the region where Motif exists (limited to the specified TSS region of the enriched gene group) in the "Motif region".<br> This analysis depends on [monaLisa](https://fmicompbio.github.io/monaLisa/articles/monaLisa.html).<br>

<img src="https://raw.githubusercontent.com/Kan-E/RNAseqChef/main/manual_figure/enrich%20promoter1.png" width="700"><br>
<img src="https://raw.githubusercontent.com/Kan-E/RNAseqChef/main/manual_figure/enrich%20promoter2.png" width="700"><br>
<img src="https://raw.githubusercontent.com/Kan-E/RNAseqChef/main/manual_figure/enrich%20promoter3.png" width="700"><br>
