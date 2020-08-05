This tutorial will describe how we used MRQy for quality assessment of a cohort of brain MRIs from the [TCGA-GBM repository](http://doi.org/10.7937/K9/TCIA.2016.RNYFUYE9). A similar process was conducted to generate quality assessment measures for multiple TCIA cohorts, for which the results have been made [publicly available](https://doi.org/10.7937/K9/TCIA.2020.JHZ2-T694).

### Dataset Description
TCGA-GBM is a publicly available cohort of brain MRI data from the Cancer Imaging Archive (TCIA) [3] and comprises scans from n=259 subjects. This study was limited to subjects for whom a post-contrast T1-weighted images in the axial plane was available, resulting in a cohort of n=133 T1-POST MRI scans accrued from 7 different sites. As these MRI scans were acquired under different environmental conditions and using different scanner equipment and imaging protocols, this cohort includes typical data variations and image artifacts that may be observed in a TCIA dataset. All 133 T1-POST studies were downloaded as DICOM files from [TCIA](https://public.cancerimagingarchive.net/nbia-search/). 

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
In our testing, analysis via MRQy took  93.5 minutes to process all 133 datasets in the raw TCGA-GBM cohort (approximately 42 s/dataset). The output of this is a (_results.tsv_) that is stored within the _UserInterface/Data_ folder under the <output_folder_name> specified above. 

### Using MRQy to understand quality assessment results
A specialized front-end HTML interface ({\it{index.html}}) is available within the _UserInterface_ folder, which can be opened in the web browser of choice.

Quality control of the TCGA-GBM cohort via the MRQy front-end interface (Figure 9(a)) revealed the following: 

* _Imaging artifact detection:_ The PC chart of the <img src="https://render.githubusercontent.com/render/math?math=CJV"> measure (Figure 9(b), cohort mean <img src="https://render.githubusercontent.com/render/math?math=CJV= 1.30\pm0.06">)
shows the presence of a distinct outlier (highlighted in orange + orange arrow, <img src="https://render.githubusercontent.com/render/math?math=CJV= 1.64">). Further visualizing representative images (Figure 9(c)) from this dataset depicts a distinct shading artifact compared to a different dataset from the cohort (Figure 9(c), cyan arrow in the PC chart, <img src="https://render.githubusercontent.com/render/math?math=CJV= 1.2">). This is the specific image artifact that the <img src="https://render.githubusercontent.com/render/math?math=CJV"> measure is designed to quantify, which indicates this dataset requires bias correction or intensity normalization prior to computational analysis.

* _Batch effect detection:_ Significant site-specific variations are seen to be present in the embedding scatter plot overlaid with different colored symbols for each site ((Figure 9(e)). Each of the 7 sites appears as a distinct cluster, suggesting batch effects that need to be corrected prior to model development. The accuracy of identifying these batch effects was additionally validated via a clustering experiment (see [MRQy paper](https://arxiv.org/abs/2004.04871) for details)


<p align="center">
  <img width="1200" height="650" src="https://user-images.githubusercontent.com/50635618/88229637-137a2780-cc3f-11ea-990d-4f8c52bfda0c.png">
  <br>
     <em>Figure 9. (a) MRQy front-end interface for interrogating TCGA-GBM cohort. (b) Outlier dataset identified on PC chart for the CJV measure found to exhibit shading artifact on (c) representative images, especially when compared to (d) a different dataset. (e) Scatter plot revealing presence of site-specific batch effects in this cohort. </em>
</p>

For TCGA-GBM rather than the raw dataset, we used the processed version of the above-mentioned cases which were obtained from Bakas et al [9]. The processing pipeline was in the order of 1) re-orientation to the left-posterior-superior coordinate system, 2) co-registration to the T1w anatomical template of SRI24 Multi-Channel Normal Adult Human Brain Atlas via affine registration, 3) resampling to <img src="https://render.githubusercontent.com/render/math?math=1\ mm^3"> voxel resolution, 4) skull-stripping, 5) de-noising using a low-level image processing smoothing filter, and 6) N4ITK-bias correction. The processed images were saved in the NII file format per patient.

Afterward, the same experiment is applied to TCGA-GBM processed data. This experiment was evaluated the MRQy performance in showing how well the processing stage acts. For the current experiment, since the processing pipeline of all the scans in each dataset are the same, all the MRQy IQMs would be in the same range. So, the embedding of them in a 2D plotting space would be randomly clustered, as opposed to co-clustering related to raw data originates from different sites.

In order to compare pre- and post-processing data we generated a figure to show both t-SNE and UMAP plots of the MRQy interface next to each other (see figure 10). 

<p align="center">
  <img width="1200" height="650" src="https://user-images.githubusercontent.com/50635618/88237918-598ab780-cc4e-11ea-8ad4-518b25d4e3b2.png">
  <br>
     <em>Figure 10. Scatter plots of the MRQy interface in different colors for different sites of TCGA-GBM cohort corresponds with Figure 1. Left column shows the results for the raw data and right column illustrates the results after processing data. Top row shows the t-SNE scatter plots and the bottom row shows the UMAP plot. </em>
</p>

As can be seen in Figure 10 the UMAP plot of the IQMs for the pre-processed data reveal site differences while IQMs corresponding to the post-processed data are merged. In other words, the processing stage has functioned well as all the points in the embedding plots are blend together.