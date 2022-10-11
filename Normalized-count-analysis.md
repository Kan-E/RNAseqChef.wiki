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

### k-means clustering

k-means clustering is performed.<br> The number of clusters can be changed by operating the slide bar.<br> The table data showing the relationships between genes and clusters are displayed.<br> 
<img src="https://raw.githubusercontent.com/Kan-E/RNAseqChef/main/manual_figure/norm%20kmeans1.png" width="700"><br>
<img src="https://raw.githubusercontent.com/Kan-E/RNAseqChef/main/manual_figure/norm%20kmeans2.png" width="700"><br>
<img src="https://raw.githubusercontent.com/Kan-E/RNAseqChef/main/manual_figure/norm%20kmeans3.png" width="700"><br>