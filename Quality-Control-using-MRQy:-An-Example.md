This tutorial will describe how we used MRQy for quality assessment of a cohort of brain MRIs from the [TCGA-GBM repository](http://doi.org/10.7937/K9/TCIA.2016.RNYFUYE9), both before and and after processing. A similar process was conducted to generate quality assessment measures for multiple TCIA cohorts, for which the results have been made [publicly available](https://doi.org/10.7937/K9/TCIA.2020.JHZ2-T694).

### Dataset Description
TCGA-GBM is a publicly available cohort of brain MRI data from the Cancer Imaging Archive (TCIA) [3] and comprises scans from n=259 subjects. This study was limited to subjects for whom a post-contrast T1-weighted images in the axial plane was available, resulting in a cohort of n=133 T1-POST MRI scans accrued from 7 different institutions. As these MRI scans were acquired under different environmental conditions and using different scanner equipment and imaging protocols, this cohort includes typical data variations and image artifacts that may be observed in a TCIA dataset. All 133 T1-POST studies were downloaded as DICOM files from TCIA. 

### Accessing the data from TCIA
The manifest file to access the specific studies and sequences in this tutorial is available from [TCIA](https://doi.org/10.7937/K9/TCIA.2020.JHZ2-T694) (bottom of page, "Detailed Description" tab, available for all TCIA cohorts). Detailed instructions for downloading a TCIA cohort using a manifest file [are available](https://wiki.cancerimagingarchive.net/display/NBIA/Cancer+Imaging+Archive+User%27s+Guide#CancerImagingArchiveUser'sGuide-DownloadingStudyData), which we briefly summarize below:
1. Download and install [NBIA Data Retreiver](https://wiki.cancerimagingarchive.net/display/NBIA/Cancer+Imaging+Archive+User%27s+Guide#CancerImagingArchiveUser'sGuide-InstallingtheNBIADataRetriever).
2. Download the [TCGA-GBM manifest file](https://wiki.cancerimagingarchive.net/download/attachments/70223538/TCGA_GBM_MRQy.tcia?version=1&modificationDate=1594905743837&api=v2) for this cohort.
3. This manifest file should open in the NBIA Data Retreiver tool, which should list all the studies used to be downloaded and allow you to specify the directory where the downloaded files should be stored. 

### Running MRQy
Assuming you have downloaded or pulled MRQy from the repo, it can be run as explained earlier:
```
python QC.py output_folder_name "<directory of downloaded DICOM files>" 
```
In our testing, analysis via MRQy took  93.5 minutes to process all 133 datasets in the original TCGA-GBM cohort (approximately 42 s/dataset). The output of this is a (_results.tsv_) that is stored within the _UserInterface/Data_ folder under the <output_folder_name> specified above. This can be interrogated via a specialized front-end HTML interface (_index.html_) that is available within the _UserInterface_ folder, which can be opened in any web browser of choice (shown in Figure 1(a) below).

### Using MRQy to understand quality issues in the raw MRI data

<p align="center">
  <img width="1200" height="650" src="https://user-images.githubusercontent.com/50635618/88229637-137a2780-cc3f-11ea-990d-4f8c52bfda0c.png">
  <br>
     <em>Figure 1. (a) MRQy front-end interface for interrogating TCGA-GBM cohort. (b) Outlier dataset identified on PC chart for the CJV (coefficient of joint variation, see <a href="https://user-images.githubusercontent.com/50635618/76733243-cb9a3f80-6736-11ea-8100-a1bdb6f60d3f.png">Table</a>) measure is seen to exhibit a shading artifact on (c) representative images, especially when compared to (d) a different dataset. (e) Scatter plot revealing presence of institution-specific batch effects. </em>
</p>

Examples of 2 quality issues in the original data (as downloaded from TCIA) that can be determined from this interface are as follows:

* _Imaging artifact detection (Figure 1(b)):_ The PC chart of the <img src="https://render.githubusercontent.com/render/math?math=CJV"> measure is shown, where each line is a different subject from the TCGA-GBM cohort. A distinct outlier is highlighted in orange + orange arrow on the PC chart (<img src="https://render.githubusercontent.com/render/math?math=CJV= 1.64">, compare to cohort mean <img src="https://render.githubusercontent.com/render/math?math=CJV= 1.30\pm0.06">). Clicking on this outlier and visualizing the images for this subject depicts a distinct shading artifact being present in the MRI scan (Figure 1(c)). For comparison, we have shown images for a different dataset from the cohort (Figure 1(d), cyan arrow in the PC chart, <img src="https://render.githubusercontent.com/render/math?math=CJV= 1.2">). Note that this is the specific type of image artifact that the <img src="https://render.githubusercontent.com/render/math?math=CJV"> measure is designed to quantify, such that a high <img src="https://render.githubusercontent.com/render/math?math=CJV"> values indicates a dataset that requires bias correction or intensity normalization prior to computational analysis. Similar outlier datasets and and MRI scans with issues can be identified by examining the PC or bar charts for the other IQMs being extracted via MRQy (see [table](https://user-images.githubusercontent.com/50635618/76733243-cb9a3f80-6736-11ea-8100-a1bdb6f60d3f.png) for full list).

* _Batch effect detection (Figure 1(e)):_ The embedding calculated via t-SNE is visualized as a 2D scatter plot. To better illustrate the institution-specific batch effects observed, this plot has been overlaid with a different colored symbol per institution. Each of the 7 institutions appears as a distinct cluster, suggesting that there are institution-specific variations present in the cohort and need to be corrected prior to model development. The accuracy of identifying these batch effects was additionally validated via a clustering experiment (see [paper](https://arxiv.org/abs/2004.04871) for details).

### Using MRQy to evaluate how well MRI data has been processed

MRQy can be used in an "active" fashion to understand how well the MRI data has been processed for artifacts or batch effects as well. MRI datasets can be processed via one or more "corrective" operations, after which the processed datasets can be re-run through MRQy to understand if any outliers or errors are still present.

We demonstrate this by comparing the MRQy output between pre-processed MRI datasets and the post-processed MRI datasets. Briefly, the processing steps included: (1) re-orientation to the left-posterior-superior coordinate system, (2) co-registration to the T1w anatomical template of SRI24 Multi-Channel Normal Adult Human Brain Atlas via affine registration, (3) resampling to <img src="https://render.githubusercontent.com/render/math?math=1\ mm^3"> voxel resolution, (4) skull-stripping, (5) de-noising using a low-level image processing smoothing filter in place of N4ITK-bias correction, (6) intensity standardization to correct for "intensity drift" between scanners and institutions. The processed images are available via Bakas et al [9] ([Set 1](https://doi.org/10.7937/K9/TCIA.2017.KLXWJJ1Q), [Set 2](https://doi.org/10.7937/K9/TCIA.2017.GJQ7R0EF)) in the NII file format from TCIA.

MRQy was then re-run on the post-processed TCGA-GBM datasets in order to evaluate the impact of these steps in minimizing batch effects in the cohort (note MRQy natively supports NII files). For instance, if the batch effects in the cohort have been minimized, institution-specific clusters should no longer be present in the embedding plots generated in the MRQy interface. The figure below shows both t-SNE (top row) and UMAP (bottom row) plots from the MRQy interface, with results from the unprocessed cohort on the left and the processed cohort on the right. Note that for ease of visualization, datasets from different institutions are overlaid with different colored symbols.  

<p align="center">
  <img width="1200" height="650" src="https://user-images.githubusercontent.com/50635618/88237918-598ab780-cc4e-11ea-8ad4-518b25d4e3b2.png">
  <br>
     <em>Figure 2. 2D Scatter plots from the MRQy interface, based on t-SNE (top row) and UMAP (bottom row) embeddings of extracted IQMs.  Note that different colored symbols are used to denote datasets from each institution in the cohort, as indicated in the legend.  </em>
</p>

Note that in Figure 2, both the t-SNE and UMAP plots of the unprocessed MRI dataset reveal institution-specific clusters (indicating batch effects and site differences). By comparison, t-SNE and UMAP plots corresponding to the processed MRI datasets reveal a largely merged cohort, with no clearly demarcated institution-specific clusters. In other words, MRQy suggests that the processing steps may have largely minimixed the impact of batch effects and site variations in the TCGA-GBM cohort.

A similar process can be undertaken to evaluate how well specific artifacts have been corrected in a cohort, including comparison of the PC and bar charts before and after processing to confirm that there are no outliers or errors remaining in the cohort.