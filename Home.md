[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.7095217.svg)](https://doi.org/10.5281/zenodo.7095217)<br>

# Outline

<img src="https://raw.githubusercontent.com/Kan-E/RNAseqChef/main/manual_figure/graphical%20abstract_ver2.png" width="800"><br><br>
RNAseqChef, RNA-seq data controller highlighting gene expression features, a web-based platform of systematic transcriptome analysis which can automatically detect, integrate, and visualize the differentially expressed genes and their biological function without bioinformatics skills. Furthermore, Users can analyze not only a single dataset but also integrate and evaluate multiple datasets.<br> 
Publication-ready high-resolution figures (PDF files that can be edited by Illustrator) can be downloaded.<br><br>

RNAseqChef can be used in the following way:<br> 
1. Access the [web page](https://imeg-ku.shinyapps.io/RNAseqChef/), [mirror 1](https://imeg-ku.shinyapps.io/RNAseqChef_mirror1/), or [mirror 2](https://imeg-ku.shinyapps.io/RNAseqChef_mirror2/). <br> 
If you cannot access the web page, please use the mirror pages.<br>
2. Execute the code described in the [Local installation](https://github.com/Kan-E/RNAseqChef#local-installation) of the [source code page](https://github.com/Kan-E/RNAseqChef). <br>
If you need help, please create an issue on [Github](https://github.com/Kan-E/RNAseqChef/issues) or [contact us](mailto:kaneto@kumamoto-u.ac.jp). <br>


RNAseqChef consists of the following sections:<br>

-   **[Pair-wise DEG](https://github.com/Kan-E/RNAseqChef/wiki/Pair-wise-DEG)** (Differential expression analysis for pair-wise comparison)

-   **[3 conditions DEG](https://github.com/Kan-E/RNAseqChef/wiki/3-conditions-DEG)** (Differential expression analysis for 3 conditions multiple comparison)

-   **[Multi DEG](https://github.com/Kan-E/RNAseqChef/wiki/Multi-DEG)** (Differential expression analysis for multiple comparison by likelihood ratio test)

-   **[Venn diagram](https://github.com/Kan-E/RNAseqChef/wiki/Venn-diagram)** (Visualization of the intersections of gene lists)

-   **[Normalized count analysis](https://github.com/Kan-E/RNAseqChef/wiki/Normalized-count-analysis)** (Clustering analysis for normalized count data)

-   **[Enrichment viewer](https://github.com/Kan-E/RNAseqChef/wiki/Enrichment-viewer)** (Functional analysis of gene cluster list)

-   **[More](https://github.com/Kan-E/RNAseqChef/wiki/More)**（Other useful functions, Reference, etc）

To establish the versatility of RNAseqChef, we divided its core functions into six sections, which enabled us to handle various types of input files. <br>
The user-interface consists of **Menu**, **Setting panel**, **Tab panel**.<br> Each section can be moved by clicking on a menu button.<br> The input files can be uploaded to the setting panel.<br> RNA-seq analysis was started automatically by clicking the tab panel in the output panel.<br> Please explore the app’s features using example data by clicking the **example button** on the setting panel.<br><br> 
<img src="https://raw.githubusercontent.com/Kan-E/RNAseqChef/main/manual_figure/panel.png" width="800"><br>

------------------------------------------------------------------------

# Common rules and important notice for input file

### File extension

Tab-separated txt (.txt), comma-separated csv (.csv), and Excel (.xlsx) files are accepted.<br>

### Duplication of gene names

Be careful with the auto-correct function of Excel, which causes gene name errors.<br> Depending on the version of Excel, **gene name conversion/duplication occurs only by opening the file** (for example, March1 → 1-Mar, Marc1 → 1-Mar).<br> RNAseqChef cannot handle files that contain duplicate gene names.<br> If you edit the file in Excel, ensure no misconversions in the gene names.<br><br>

------------------------------------------------------------------------

# Common rules and important notice for output file

### Saving data

The table data and graphs were saved by pressing the download button. The table data are saved as a tab-separated txt file (. txt), and the graphs are saved as a PDF file that can be edited by Adobe Illustrator.<br> Multiple files are saved in zip format only in the batch mode of the pair-wise DEG.<br>
You can use "**Download summary**" buttons in the setting panel for "Pair-wise DEG", "3 conditions DEG", and "Multi conditions DEG". <br>
This button enables users to download all of the result files with just one click, making the tool even more user-friendly.

### Adjusting the plot size

You can change the figure size by adjusting “Output plot size setting for pdf” in the Setting panel.<br> The parameters can be adjusted when adjacent characters overlap in the graph or when the margins of the graph are too large.<br> If the value of the parameter is zero, it is saved at the default size.<br> The default size depends on the type of graph. For details, please refer to the pop-up in the application.<br><br>

