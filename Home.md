# Welcome to the MRQy wiki!


# Table of Contents
- [Introduction](#Introduction)
- [Properties](#Properties)
- [Methods](#Methods)
  * [Input](#Input)
  * [Backend Processing](#Backend-Processing)
    * [Foreground Detection](#Foreground-Detection)
    * [Information Extraction](#Information-Extraction)
  * [Front-end Visualization](#Front-end-Visualization)
    * [Tables](#Tables)
    * [Charts](#Charts)
    * [Scatter Plots](#Scatter-Plots)
- [Format and Usage](#Format-and-Usage)
- [User-Specified Settings](#User-Specified-Settings)
- [An Example of Quality Control Through MRQy](#An-Example-of-Quality-Control-Through-MRQy)
  * [Dataset Description](#Dataset-Description)
  * [Results](#Results)
- [References](#References)

## Introduction
Quality control (QC) is a basic step in the analysis of Magnetic Resonance Imaging (MRI) data through a machine learning standard pipeline. Individual datasets usually have too many imaging scans obtained from different centers and using a variety of scanner equipment.  A key aspect of utilizing these cohorts for reliable model development and optimization of computational imaging tools is to curate datasets with minimal to no artifacts; implying they are relatively homogeneous in appearance [1]. Evaluating variations and relative image quality between cohorts is thus critical to determine whether a machine learning model that was trained on one cohort will perform reproducibly on a different cohort. 

This wiki describes the usage of MRQy, a new open-source quality control tool for MR imaging data.

## Properties
MRQy builds on the Python-JavaScript framework and has been specialized for analyzing large-scale MRI cohorts through the following modules: (i) automatic foreground detection for any MR image from any body region, from which it will (ii) extract a series of imaging-specific metadata and quality measures generalized to work with any structural MR sequence, in order to (iii) compute representations that capture relevant MR image quality trends in a data cohort.

These are presented within a specialized HTML5-based front-end which can be easily interrogated by the end-user to identify batch effects and imaging artifacts towards curation of MR imaging cohorts of acceptable quality for model development; as we will demonstrate using a representative large-scale MRI cohort from TCIA as well as an in-house rectal dataset.

MRQy works in an unsupervised standalone setting run efficiently on a standard computer and has a modular design to allow for easy incorporation of additional algorithms and metrics as plugins in the future. The compatibility of MRQy with multi-organs makes it unique along with other similar tools. This feature increases the application of the tool to assess the individual as well as whole-body parts. MRQy can provide quantitative metrics for benchmarking the quality and consistency of MRI data.
## Format and Usage
After the installation of all the prerequisite Python packages (specified in the installation instructions), MRQy can be run on a directory containing files for a given cohort via the command: 
```
python QC.py output_folder_name "input directory address" 
```
No additional configuration files need to be specified. This results in the following steps being executed:

* Thumbnail images are generated for all 2D sections in each MRI dataset and saved as _.png_ files within the _UserInterface/Data_ folder.
* Each dataset is processed to detect the foreground and background region.
* _Metadata_ are extracted from file headers for each dataset. _Measurements_ are computed based on the detected foreground region for each dataset.
* Both metadata and measurements are saved for each dataset within a tab-separated file (_results.tsv_) that is stored within the _UserInterface/Data_ folder.
* For a given cohort, a single UMAP and a single t-SNE embedding are computed for all the datasets based on the 23 measures (after whitening). The embedding coordinates are also saved into the _results.tsv_ file.

Further interrogation of cohort variations and artifact trends may be done reading _results.tsv_ into any common data analytic tool (e.g. MATLAB or R). A specialized front-end HTML interface ({\it{index.html}}) is available within the _UserInterface_ folder designed for real-time manipulation and visualization. Quality control can be performed via multiple pathways:

* Using sorting arrows available on each table column to re-order measures and examine numeric trends. Users can further annotate rows or remove non-informative patients.
* As the different interface components are synchronized, if a patient row is highlighted in either Table, a corresponding highlight appears on a line within the PC chart, on a bar in the bar chart, as well as shading the patient-specific bubble in the embedding plots. Thumbnail images for this patient volume are shown in the interface. 
* Using the PC and bar charts to directly compare a specific measure across all the subject scans. This can help quickly determine which of the metadata or measures are consistent across the entire cohort as well as identify outliers. The PC chart can also be used to evaluate positive or negative relationships between different measures and thus determine the trade-off in processing for specific artifacts. 
* Using embedding plots (t-SNE and UMAP) to track specific site- or scanner-specific trends within the cohort. By visualizing the 2D space into which the entire cohort has been mapped, any clusters that can be identified typically correspond to site- and scanner-specific variations. The overall distribution of points in space also provides an indication of the variability within the entire cohort. 

## User-Specified Settings
MRQy extracts basic metadata that provides general information from the input data. For example, for a _.dcm _file input, the metadata contains 10 standard tags as shown in [Table](https://user-images.githubusercontent.com/50635618/76733243-cb9a3f80-6736-11ea-8100-a1bdb6f60d3f.png).
As designed, additional tag fields or private metadata can also be pulled on each scan. The user easily saves the desire metadata names in a _.txt_ file and calls the command 
```
python QC.py output_folder_name "input directory" -t "tags .txt address"
```

In addition, the user can supply a configuration for the foreground detection algorithm.  By using the following command, the tool computes the foreground region for each image objects separately:
```
python QC.py output_folder_name "input directory" -c "True"
```
The default value for the -c flag is _False_ in which the whole body part is considered as the foreground mask.

## An Example of Quality Control Through MRQy
Here we explain the real implementation of the MRQy and its QC results. 
### Dataset Description
TCGA-GBM is the largest available dataset of brain MRI data from the Cancer Imaging Archive (TCIA) [3] and comprises scans from n=259 subjects. This study was limited to subjects for whom a post-contrast T1-weighted images in the axial plane was available, resulting in a cohort of n=133 T1-POST MRI scans accrued from 7 different sites (also visualized in Figure 1). As these MRI scans were acquired under different environmental conditions and using different scanner equipment and imaging protocols, this cohort includes typical data variations and image artifacts that may be observed in a TCIA dataset. All 133 T1-POST studies were downloaded as DICOM files from [TCIA](https://public.cancerimagingarchive.net/nbia-search/). 

For TCGA-GBM rather than the raw dataset, we used the processed version of the above-mentioned cases which were obtained from Bakas et al [9]. The processing pipeline was in the order of 1) re-orientation to the left-posterior-superior coordinate system, 2) co-registration to the T1w anatomical template of SRI24 Multi-Channel Normal Adult Human Brain Atlas via affine registration, 3) resampling to <img src="https://render.githubusercontent.com/render/math?math=1\ mm^3"> voxel resolution, 4) skull-stripping, 5) de-noising using a low-level image processing smoothing filter, and 6) N4ITK-bias correction. The processed images were saved in the NII file format per patient.

### Results
Analysis via MRQy took  93.5 minutes to process all 133 datasets in the raw TCGA-GBM cohort (approximately 42 s/dataset) and 101.6 minutes (approximately 46 s/dataset) for processed data.
Quality control of the TCGA-GBM cohort via the MRQy front-end interface (Figure 9(a)) revealed the following: 

* _Imaging artifact detection:_ The PC chart of the <img src="https://render.githubusercontent.com/render/math?math=CJV"> measure (Figure 9(b), cohort mean <img src="https://render.githubusercontent.com/render/math?math=CJV= 1.30\pm0.06">)
shows the presence of a distinct outlier (highlighted in orange + orange arrow, <img src="https://render.githubusercontent.com/render/math?math=CJV= 1.64">). Further visualizing representative images (Figure 9(c)) from this dataset depicts a distinct shading artifact compared to a different dataset from the cohort (Figure 9(c), cyan arrow in the PC chart, <img src="https://render.githubusercontent.com/render/math?math=CJV= 1.2">). This is the specific image artifact that the <img src="https://render.githubusercontent.com/render/math?math=CJV"> measure is designed to quantify, which indicates this dataset requires bias correction or intensity normalization prior to computational analysis.

* _Batch effect detection:_ Significant site-specific variations are seen to be present in the embedding scatter plot overlaid with different colored symbols for each site ((Figure 9(e)). Each of the 7 sites appears as a distinct cluster, suggesting batch effects that need to be corrected prior to model development. The accuracy of identifying these batch effects was additionally validated via a clustering experiment (see [MRQy paper](https://arxiv.org/abs/2004.04871) for details)


<p align="center">
  <img width="1200" height="650" src="https://user-images.githubusercontent.com/50635618/88229637-137a2780-cc3f-11ea-990d-4f8c52bfda0c.png">
  <br>
     <em>Figure 9. (a) MRQy front-end interface for interrogating TCGA-GBM cohort. (b) Outlier dataset identified on PC chart for the CJV measure found to exhibit shading artifact on (c) representative images, especially when compared to (d) a different dataset. (e) Scatter plot revealing presence of site-specific batch effects in this cohort. </em>
</p>

Afterward, the same experiment is applied to TCGA-GBM processed data. This experiment was evaluated the MRQy performance in showing how well the processing stage acts. For the current experiment, since the processing pipeline of all the scans in each dataset are the same, all the MRQy IQMs would be in the same range. So, the embedding of them in a 2D plotting space would be randomly clustered, as opposed to co-clustering related to raw data originates from different sites.

In order to compare pre- and post-processing data we generated a figure to show both t-SNE and UMAP plots of the MRQy interface next to each other (see figure 10). 

<p align="center">
  <img width="1200" height="650" src="https://user-images.githubusercontent.com/50635618/88237918-598ab780-cc4e-11ea-8ad4-518b25d4e3b2.png">
  <br>
     <em>Figure 10. Scatter plots of the MRQy interface in different colors for different sites of TCGA-GBM cohort corresponds with Figure 1. Left column shows the results for the raw data and right column illustrates the results after processing data. Top row shows the t-SNE scatter plots and the bottom row shows the UMAP plot. </em>
</p>

As can be seen in Figure 10 the UMAP plot of the IQMs for the pre-processed data reveal site differences while IQMs corresponding to the post-processed data are merged. In other words, the processing stage has functioned well as all the points in the embedding plots are blend together.
## References
[1] A. Basu, D. Warzel, A. Eftekhari, J. S. Kirby, J. Freymann, J. Knable, A. Sharma, and P. Jacobs, Call for Data Standardization:  Lessons Learned and Recommendations in an Imaging Study,  JCO Clinical Cancer Informatics, 1–11 (2019).

[2] T.  Leek,  R.  B.  Scharpf,  H.  C.  Bravo,  D.  Simcha,  B.  Langmead,  W.  E.  Johnson, D. Geman, K. Baggerly, and R. A. Irizarry, Tackling the widespread and critical impact of batch effects in high-throughput data,  Nature Reviews Genetics, 733–739 (2010).

[3] L. Scarpace, T. Mikkelsen, S. Cha, S. Rao, S. Tekchandani, D. Gutman, J. Saltz, B. Erickson, N. Pedano, A. Flanders, J. Barnholtz-Sloan, Q. Ostrom, D. Barboriak, and L. Pierce, Radiology Data from The Cancer Genome Atlas Glioblastoma Multiforme [TCGA-GBM] collection, The Cancer Imaging Archive, http://doi.org/10.7937/K9/TCIA.2016.RNYFUYE9.

[4] E. A. Gardner, J. H. Ellis, R. J. Hyde, A. M. Aisen, D. J. Quint, and P. L. Carson, Detection of degradation of magnetic resonance (MR) images: comparison of an automated MR image-quality analysis system with trained human observers, Academic Radiology 2, 277--281 (1995).

[5] O. Ieremeiev, V. Lukin, N. Ponomarenko, and K. Egiazarian, Robust linearized combined metrics of image visual quality, Electronic Imaging 2018, 260--1--260--6 (2018).

[6] J. P. Woodard and M. P. Carley-Spencer, No-reference image quality metrics for structural MRI, Neuroinformatics 4, 243--262 (2006).

[7] P. S. Foundation, The Python Package Index (PyPI), https://pypi.org/.

[8] S. van der Walt, J. L. Schonberger, J. Nunez-Iglesias, F.  Boulogne, J. D. Warner, N. Yager, E. Gouillart, T. Yu, and the scikit-image contributors, scikit-image: image processing in Python, PeerJ 2, e453 (2014).

[9] S. Bakas, H. Akbari, A. Sotiras, M. Bilello, M. Rozycki, J. S. Kirby, J. B. Freymann, K. Farahani, and C. Davatzikos, Advancing the cancer genome atlas glioma MRI collections with expert segmentation labels and radiomic features, Scientific data 4, 170117 (2017).

[10] O. Esteban, D. Birman, M. Schaer, O. O. Koyejo, R. A. Poldrack, and K. J. Gorgolewski, MRIQC: Advancing the automatic prediction of image quality in MRI from unseen sites, PloS one (2017).