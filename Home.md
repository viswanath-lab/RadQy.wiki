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
  * [Computational Tools](#Computational-Tools)
- [Format and Usage](#Format-and-Usage)
- [User-Specified Settings](#User-Specified-Settings)
- [An Example of Quality Control Through MRQy](#An-Example-of-Quality-Control-Through-MRQy)
  * [Dataset Description](#Dataset-Description)
  * [Results](#Results)
- [Final Notes](#Final-Notes)
- [References](#References)

## Introduction
Quality control (QC) is a basic step in the analysis of Magnetic Resonance Imaging (MRI) data through a machine learning standard pipeline. Individual datasets usually have too many imaging scans obtained from different centers and using a variety of scanner equipment.  A key aspect of utilizing these cohorts for reliable model development and optimization of computational imaging tools is to curate datasets with minimal to no artifacts; implying they are relatively homogeneous in appearance [1]. 

Quantitative assessment of variations or artifacts known to exist in MRI data can also provide _a priori_ cues regarding the generalizability of computational imaging models to unseen datasets, by helping identify:

* _Site- and scanner-specific variations_ which cause poor reproducibility of machine learning models between cohorts and sites. Beyond just differences in image acquisition parameters such as echo and repetition times, there may also be systematic occurrences of technical variations (e.g. voxel
resolution or fields-of-view) in subsets of a cohort i.e. _batch effects_ [2]. These are exemplified by distinctive variations in image and voxel dimensions both within as well as across 7 distinct sites within The Cancer Genome Atlas Glioblastoma Multiforme (TCGA-GBM) collection [3]; shown in Figure 1. 

* _Presence of imaging artifacts_ that adversely affect the relative quality of clinical MR imaging scans within a cohort and significantly degrade model performance. Issues such as magnetic field inhomogeneity, aliasing, motion, ringing, or noise can cause individual datasets to deviate significantly from the remainder of the cohort; and need to be identified and corrected prior to analysis.


<p align="center">
  <img width="860" height="500" src="https://user-images.githubusercontent.com/50635618/88064269-0d9a1e80-cb39-11ea-9048-76426bcd7de6.png">
  <br>
     <em>Figure 1. Variations in MRI scan metadata illustrating batch effects within the TCGA-GBM cohort across 133 post-contrast T1-weighted images curated from 7 different sites (in different colors) where each point corresponds to a unique subject. VRX, VRY, and VRZ correspond to voxel resolutions in-plane (x, y) and through-plane (z) respectively. ROWS and COLS represent in-plane scan size and the NUM is the number of images in each volume. All information was directly extracted from DICOM metadata of each MRI dataset, as downloaded from TCIA. </em>
</p>

Evaluating variations and relative image quality between cohorts is thus critical to determine whether a machine learning model that was trained on one cohort will perform reproducibly on a different cohort. While these issues may be identifiable via expert image quality assessment of individual MRI datasets, visual inspection is not very sensitive to subtle variations between MR images [4]. 
Subjective quality ratings are also not precise enough to rigorously curate MRI cohorts, due to inter-rater variability as well as the infeasibility of laboriously assessing the increasing volume of data in public repositories such as TCIA.
This underscores the need for automated quality control tools for MRI scans that can work with minimal to no user intervention, in order to reliably curate artifact-free and congruent data cohorts for further computational analysis and model development.

Efforts towards automated quality control of MRI datasets have led to the development of different Image Quality Metrics (IQMs) [5]. However, most studies evaluating IQMs (e.g. noise ratios, energy ratios, entropy values) have focused on supervised prediction of whether a brain MRI should be _accepted_ or _excluded_, as defined by experts [6].

By considering all of the above-mentioned limitations, developing automatic QC tools in a machine learning-based procedure of MRI data is inevitable. There are different QC tools available in this regard, however, none of these tools are readily generalizable to MRIs of other body regions, or provide an interactive front-end that can be used to easily: (a) interrogate trends in per-site and per-scanner variations in a multi-site setting, (b) identify which specific image artifacts are present in which MRI scans in a data cohort, and (c) curate together cohorts of MRI datasets which are consistent and of sufficient image quality for computational model development. MRQy is a new open-source quality control tool for MR imaging data which has the above properties as well as others.

## Properties
MRQy builds on the Python-JavaScript framework and has been specialized for analyzing large-scale MRI cohorts through the following modules: (i) automatic foreground detection for any MR image from any body region, from which it will (ii) extract a series of imaging-specific metadata and quality measures generalized to work with any structural MR sequence, in order to (iii) compute representations that capture relevant MR image quality trends in a data cohort.

These are presented within a specialized HTML5-based front-end which can be easily interrogated by the end-user to identify batch effects and imaging artifacts towards curation of MR imaging cohorts of acceptable quality for model development; as we will demonstrate using a representative large-scale MRI cohort from TCIA as well as an in-house rectal dataset.
MRQy works in an unsupervised standalone setting run efficiently on a standard computer and has a modular design to allow for easy incorporation of additional algorithms and metrics as plugins in the future. The compatibility of MRQy with multi-organs makes it unique along with other similar tools. This feature increases the application of the tool to assess the individual as well as whole-body parts. MRQy can provide quantitative metrics for benchmarking the quality and consistency of MRI data.

## Methods
The major components of the MRQy tool are illustrated in Figure 2, which can be sub-divided into three specific modules: Input, Backend Processing, and Front-end Visualization. 

<p align="center">
  <img width="750" height="350" src="https://user-images.githubusercontent.com/50635618/88086388-4c3dd200-cb55-11ea-8008-e09d9851e140.PNG">
  <br>
     <em>Figure 2. Schematic for overall MRQy workflow and major components. </em>
</p>

### Input
To ensure MRQy supported popular file formats for storing radiographic data (e.g. _.dcm_, _.nii_, _.mha_, and _.ima_), the packages _medpy_ and _pydicom_ libraries [7] were used. MRQy iteratively parses either a single directory input (containing files) or resources through a directory of directories, in order to read in the image volume as well as parse image metadata.

### Backend Processing
#### Foreground Detection
As the MRI volume input to MRQy could be acquired from any body region, it is crucial to first identify the primary area within the volume from which quality measures are calculated. An in-house image processing algorithm was developed to efficiently and automatically extract and separate the background (outside the body) from the foreground (primary region of interest), as illustrated in Figure 3.

<p align="center">
  <img width="730" height="300" src="https://user-images.githubusercontent.com/50635618/88126981-b29c1200-cba0-11ea-83a2-97d16b52ea54.PNG">
  <br>
     <em>Figure 3. Schematic of the foreground detection algorithm. </em>
</p>

Otsu thresholding is typically proposed as an efficient approach to quickly identify both these regions in an MRI volume, but common shadowing/shading artifacts that are present in MRI volumes are known to significantly affect its performance. In contrast, histogram equalization could help articulate details in the MRI volume even with shading or shadow artifacts but is known to also intensify the appearance of noise.
In order to take advantage of both methods simultaneously, a weighted combination of the original MRI volume and its histogram equalized version was used as an input to Otsu thresholding. The weights were defined automatically to ensure a completely unsupervised method. A convex hull operation was then used to enclose the foreground based on the mask output from Otsu thresholding. These steps were implemented using the _scikit-image_ python package [8]. 

It is worth mentioning that, in the case of zoomed MRI acquisitions or acquisitions with sufficient phase oversampling, the proposed foreground detection algorithm works fine. Because the algorithm is designed based on the intensity values of each image not the body parts/organ location. In such cases, the portions of the objects from the image peripheral regions still will be contributed to the foreground mask.

Moreover, the final stage of our foreground detection algorithm computes the convex hull of all objects in each image since we are looking at the whole body prat as the foreground region. This approach is also reasonable for scans with more than one connected component with the surrounding background. For example, all of the elements in an abdominal MRI scan analysis is usually maintained as the region of interest in terms of quality control. In the case of images with multiple connected components, the method can determine individual foreground objects as well (see Section Format and Usage for details). This option is useful in scans with separate elements without the surrounding background (e.g. axial slices over both legs).

#### Information Extraction
Two major types of information were extracted from each MRI volume, broadly categorized as _Metadata_ and _Measurements_ (summarized in a Table [here](https://user-images.githubusercontent.com/50635618/76733243-cb9a3f80-6736-11ea-8100-a1bdb6f60d3f.png)). These were saved into a tab-separated file for further analysis.

* _Metadata:_
This information was directly extracted from file headers, such as voxel resolution or MRI volume dimensions (summarized in [Table](https://user-images.githubusercontent.com/50635618/76733243-cb9a3f80-6736-11ea-8100-a1bdb6f60d3f.png), number 1-10). 

* _Measurements:_
These were selected from a survey of the medical imaging literature for detecting specific artifacts in MRI scans. 
This list included statistical measures (e.g. range, variance, %CV) as well as second-order statistics and filter-based measures (e.g. contrast per pixel (CPP), entropy focus criterion (EFC), signal-to-noise ratios of different regions). [Table](https://user-images.githubusercontent.com/50635618/76733243-cb9a3f80-6736-11ea-8100-a1bdb6f60d3f.png) (number 13-23) summarizes the measures extracted by MRQy, their mathematical formulation, and what type of artifact they were each intended to quantify.

### Front-end Visualization
The interactive user-interface of MRQy was built as a locally hosted HTML5/Javascript (compatible with the most popular web browser (such as Google Chrome, Firefox, and Chromium) file specifically designed for real-time analytics, data filtering, and interactive visualization by the end-user. The goal was to allow end-users to easily investigate trends in site or scanner variations within an MRI cohort, as well as identify those scans that require additional processing due to the presence of artifacts. The MRQy interface splits into 3 major sections, all of which are inter-connected. Any individual section can also be disabled or re-enabled by the end-user to provide a fully customizable interface.

#### Tables
Extracted metadata and measures appear in separate tables within the interface. Each table has sortable columns to easily view outliers in numeric values. Any incomplete metadata values are displayed as "NA" (as well as being ignored in subsequent visualizations). Information can easily be copied out of the tables, which are also fully configurable including allowing for removal of specific subjects or specific columns. Figure 4 shows the MRQy both tables.
<p align="center">
  <img width="1100" height="370" src="https://user-images.githubusercontent.com/50635618/88191985-02fb8a00-cc0a-11ea-8156-fe541da06915.PNG">
  <br>
     <em>Figure 4. A snapshot of both metadata and measures tables of the MRQy front-end. The selected row related to the patient ID TCGA-76-6663 is highlighted.  </em>
</p>


#### Charts
* _Parallel Coordinate (PC):_
This is a multivariate visualization tool that has been shown to be effective for understanding trends within multi-variate datasets. For each MRI volume, a polyline is plotted (i.e. an unbroken line segment) which connected vertices of patient measurements on the parallel axes; i.e the vertex position on each axis corresponds to the value of the point for that specific metadata field or measure. The PC chart offered a visual approach to check variations in each measure as they related to the rest of the cohort as well as aided in the identification of outliers. If all the patients were consistent in all the measures, a series of straight lines would be plotted across all of the axes. A sample PCP is shown in Figure 5.

<p align="center">
  <img width="1100" height="230" src="https://user-images.githubusercontent.com/50635618/88192322-64bbf400-cc0a-11ea-922b-93a7f0d2cfe7.PNG">
  <br>
     <em>Figure 5. A snapshot of the PC chart. The yellow highlighted line corresponds to the selected row in Figure 4.</em>
</p>

* _Bar:_
A single bar is plotted per MRI volume for a selected variable (either metadata or measures). This provides an alternative approach to evaluating individual variables, where outliers would be markedly taller or shorter than the remainder of the cohort. A sample bar chart is shown in Figure 6.

<p align="center">
  <img width="1100" height="230" src="https://user-images.githubusercontent.com/50635618/88197409-7607ff00-cc10-11ea-9de9-c2c283df2a91.PNG">
  <br>
     <em>Figure 6. A snapshot of the Bar chart. By clicking on the Bar Chart button in Figure 5 this plot will be shown. The yellow highlighted bar corresponds to the selected subject in Figures 4 and 5.</em>
</p>

* _Images:_

This part displayes all the slices on the picked patient. By glancing the images in this section, the user has more ability to control the data quality (see Figure 7).

<p align="center">
  <img width="1100" height="170" src="https://user-images.githubusercontent.com/50635618/88200320-0136c400-cc14-11ea-8ce5-a705eb1ec65f.PNG">
  <br>
     <em>Figure 7. A snapshot of the Image section fron-end.</em>
</p>

#### Scatter Plots

To examine how the MRI volumes in a cohort relate to one another as well as to examine site- or scanner-specific trends, 2 different "embedding" were computed based on the t-SNE and UMAP algorithms within the Python backend.
Both these algorithms take as input all 23 measures for each patient and output a 2-dimensional embedding space (visualized as a scatter plot) where similarities between patients are preserved. While t-SNE yields a relatively robust representation of overall cohort structure, UMAP additionally provides a topological data structure that has been shown to be more accurate than t-SNE in some settings.
t-SNE was implemented using the  _sklearn.manifold_ Python package [7] with default parameters (e.g. _n_components = 2, perplexity = 30, random_state = 0_), while UMAP utilized the _umap-learn_ Python package [7] in the backend with default parameters (_n_components = 1, n_neighbors= 15, min_dist= 0.1, metric = "euclidean"_). Representative t-SNE and UMAP plots are visualized in Figure 8.
These scatter plots are visualize based on the [Plotly](https://plotly.com/) popular framework. Each panel has basic plot control functions (see Figure 8 zoomed red boxes).
<p align="center">
  <img width="900" height="350" src="https://user-images.githubusercontent.com/50635618/88205381-ad7ba900-cc1a-11ea-825f-ad873b27b249.png">
  <br>
     <em>Figure 8. Scatter plots and control tools. Higligted nodes corespond to the selected patient.</em>
</p>

### Computational Tools
MRQy has been made publicly accessible as an open-source project through GitHub ([https://github.com/ccipd/MRQy](https://github.com/ccipd/MRQy)), and can be downloaded as well as contributed to freely by any end-user.
For our analysis, Python 3.7.4 was used for backend processing and Google Chrome 80.0.3987.149 for interacting with the front-end on a PC with Intel(R) Core(TM) i7 CPU 930 (3.60 GHz) and 32 GB RAM on a 64 bit Windows 10 operating system.
Specific package dependencies for MRQy have included in the GitHub documentation [page](https://github.com/ccipd/MRQy).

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

## Final Notes

We have presented a technical overview of a novel open-source quality control tool for MR imaging data; called MRQy.
Using cohorts from 2 different body regions (brain MRIs from TCIA, in-house rectal MRIs), we demonstrated that MRQy can quantify and evaluate (a) site- or scanner-specific variations within an MRI cohort, as well as (b) imaging artifacts that compromise relative image quality of MRI datasets; which require further correction. 

Quality control of MR imaging has long been a topic of active research, but a majority of the resulting tools have been specifically developed for brain MRIs in order to identify acceptable scans via supervised learning (based on subjective expert quality ratings).

By contrast, MRQy represents a unique solution for quality control of MRI datasets that has been designed to work with scans of any body region while running in an efficient and unsupervised fashion. Unlike existing approaches for MRI quality control, MRQy also includes a specialized interactive front-end which can help quickly identify what relative imaging artifacts and batch effects are present in a cohort. 
While the current work has been limited to demonstrating detection of 2 specific artifacts (shading, noise) via MRQy, we believe this approach will generalize to other artifacts due to the extensive list of extracted quality measures that have been previously validated for this purpose [10].

The recent focus on the reproducibility of radiomics and deep learning across sites implies a need to interrogate cohort differences which can cause models trained on one site to fail to generalize on another. 
To enable this, we have released the results of our QC analysis of MRI studies from the TCGA-GBM collection which could help researchers in addressing these questions for a popular multi-site cohort from TCIA.
We envision using MRQy as a pre-analytic step in any computational imaging pipeline to determine (a) what site- or scanner-specific variations need to be accounted for to accurately characterize "true" biological differences, as well as (b) which corrections should be applied to curate datasets of acceptable relative quality (i.e. minimal or no outliers); prior to model development or validation.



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