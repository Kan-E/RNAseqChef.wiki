Normalized count analysis identifies similar samples and gene expression patterns using clustering methods.<br> By uploading the gene list, you can extract only the count data of the gene of interest and then perform clustering analysis.<br> k-means clustering identifies the gene groups that show similar expression patterns. <br>

## Setting

<img src="https://raw.githubusercontent.com/Kan-E/RNAseqChef/main/manual_figure/norm%20set.png" width="700"><br>

------------------------------------------------------------------------

### Input format

The input format for normalized count analysis is the same as for pair-wise DEG and 3 conditions DEG.<br> If you have read the description of pair-wise DEG or 3 conditions DEG, you do not need to read the below.<br><br>

#### 1. **raw count data** <br>

The analysis can only be performed with raw count data if the following conditions are fulfilled:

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

#### Species

The following analysis is performed by selecting the dataset species.

    - Conversion to gene symbols if the gene name is ENSEMBL ID

#### Filter option 1

When the gene list was uploaded, clustering analysis of the normalized count data is performed after gene extraction with the gene list. <br> 

#### Filter option 2

The base mean threshold can be set. <br> 

------------------------------------------------------------------------

## Output

### Input Normalized Count Data

The uploaded files are displayed.<br> In the case that metadata and gene list are uploaded, it also show the normalized count data that is re-defined with metadata and gene list. <br> 
<img src="https://raw.githubusercontent.com/Kan-E/RNAseqChef/main/manual_figure/norm%20input.png" width="700"><br>

------------------------------------------------------------------------

### Clustering

Four types of clustering analyses are performed: principal component analysis (PCA), multidimensional scaling (MDS), hierarchical clustering with ward.D2, and UMAP (uniform manifold approximation and projection).<br>

n_neighbors in UMAP control how UMAP balances the local versus global structure in the data.<br> Low values of n_neighbors force UMAP to concentrate on very local structures, whereas large values push UMAP to look at the larger neighborhoods of each point.<br>  In the case of a small number of samples, n_neighbors should be small.<br><br>

<img src="https://raw.githubusercontent.com/Kan-E/RNAseqChef/main/manual_figure/norm%20overview1.png" width="700"><br>
<img src="https://raw.githubusercontent.com/Kan-E/RNAseqChef/main/manual_figure/norm%20overview2.png" width="700"><br>

------------------------------------------------------------------------

### GOI (Genes of interest) profiling

The heatmap and boxplot of the genes selected from the GOI list are displayed.<br><br>

<img src="https://raw.githubusercontent.com/Kan-E/RNAseqChef/main/manual_figure/norm%20goi1.png" width="700"><br>
<img src="https://raw.githubusercontent.com/Kan-E/RNAseqChef/main/manual_figure/norm%20goi2.png" width="700"><br>

------------------------------------------------------------------------

### Correlation plot

Correlation analysis is performed.<br>
There are two modes available.<br>

#### Selected pair

This mode displays a correlation plot for two genes of interest. You can select genes from both **Select GOI** and **Select GOI (y_axis)**. The color of the dots can be chosen from the **Color** option. If 'Sample name' is selected, the dots will be colored by groups. If 'Gene name' is chosen, they will be colored based on the expression levels of the selected genes, with blue representing low expression and red indicating high expression.

You can also choose between 'Spearman’s rank correlation analysis' and 'Pearson’s correlation analysis' as the method for Correlation analysis from the **Statistics**.<br>
<img src="https://raw.githubusercontent.com/Kan-E/RNAseqChef/main/manual_figure/norm%20corr1.png" width="700"><br>

#### Screening

This function calculates the correlation coefficients between genes of interest and all parameters present in the count data.

- Select the gene of interest (Bait) from **Select GOI**.
- Click **Start** to execute the analysis.
As a result, you will obtain a correlation rank plot where the vertical axis represents correlation coefficients, and the horizontal axis represents the rank of correlations (in descending order). Genes showing positive and negative correlations will be identified based on the **padj (or pval) cut-off** value. The padj value is calculated using the BH method.

Clicking on a gene of interest in the table data will display a correlation plot with the selected gene as the Bait. While it's not possible to display correlation plots for all selected genes within the browser, you can obtain all the graphs by clicking **Download correlation plot (all genes from 'select GOI')**.<br>
<img src="https://raw.githubusercontent.com/Kan-E/RNAseqChef/main/manual_figure/norm%20corr2.png" width="700"><br>

Furthermore, you can select multiple prey genes at once by enclosing the area of interest with a rectangle on the correlation rank plot. To obtain all the graphs simultaneously, simply click on **Download correlation plot (all genes from 'select GOI')**.<br>
<img src="https://raw.githubusercontent.com/Kan-E/RNAseqChef/main/manual_figure/norm%20corr3.png" width="700"><br>

------------------------------------------------------------------------

### k-means clustering

k-means clustering is performed.<br> 
**Select a pair for fold change cut-off**: You can choose the condition pair for which you want to apply the Cut-off based on Fold Change.<br>
**The number of clusters**: You can adjust the number of clusters using the slider.<br>
To optimize server memory usage, the analysis is limited to a specific number of genes, focusing on the **Most variable genes**. If you want to analyze all genes after the FoldChange cut-off, please specify a number higher than what is displayed in **The number of genes after the filtration** under **Most variable genes**.
The results of the k-means clustering is presented in the **k-means clustering result** panel, including a table showing the correspondence between genes and clusters.<br>
Clicking on genes of interest will display their positions on the heatmap, along with a box plot for the selected genes.<br>
Additionally, you can modify the order of clusters on the heatmap by using the **Order of clusters on heatmap** control.<br><br>
<img src="https://raw.githubusercontent.com/Kan-E/RNAseqChef/main/manual_figure/norm%20k-means%202.png" width="700"><br>
<img src="https://raw.githubusercontent.com/Kan-E/RNAseqChef/main/manual_figure/norm%20kmeans2.png" width="700"><br>
<img src="https://raw.githubusercontent.com/Kan-E/RNAseqChef/main/manual_figure/norm%20kmeans3.png" width="700"><br>