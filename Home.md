# Welcome to the MRQy wiki!


# Table of Contents
- [I. Introduction](#Introduction)
- [II. Properties](#Properties)
- [III. Methods](#Methods)
  * [III.A. Input](#Input)
  * [III.B. Backend Processing](#BackendProcessing)
    * [III.B.1. Foreground Detection](#ForegroundDetection)


## I. Introduction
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

## II. Properties
MRQy builds on the Python-JavaScript framework and has been specialized for analyzing large-scale MRI cohorts through the following modules: (i) automatic foreground detection for any MR image from any body region, from which it will (ii) extract a series of imaging-specific metadata and quality measures generalized to work with any structural MR sequence, in order to (iii) compute representations that capture relevant MR image quality trends in a data cohort.

These are presented within a specialized HTML5-based front-end which can be easily interrogated by the end-user to identify batch effects and imaging artifacts towards curation of MR imaging cohorts of acceptable quality for model development; as we will demonstrate using a representative large-scale MRI cohort from TCIA as well as an in-house rectal dataset.
MRQy works in an unsupervised standalone setting run efficiently on a standard computer and has a modular design to allow for easy incorporation of additional algorithms and metrics as plugins in the future. The compatibility of MRQy with multi-organs makes it unique along with other similar tools. This feature increases the application of the tool to assess the individual as well as whole-body parts. MRQy can provide quantitative metrics for benchmarking the quality and consistency of MRI data.

## III. Methods
The major components of the MRQy tool are illustrated in Figure 2, which can be sub-divided into three specific modules: Input, Backend Processing, and Front-end Visualization. 

<p align="center">
  <img width="750" height="350" src="https://user-images.githubusercontent.com/50635618/88086388-4c3dd200-cb55-11ea-8008-e09d9851e140.PNG">
  <br>
     <em>Figure 2. Schematic for overall MRQy workflow and major components. </em>
</p>

### III.A. Input 
To ensure MRQy supported popular file formats for storing radiographic data (e.g. _.dcm_, _.nii_, _.mha_, and _.ima_), the packages _medpy_ and _pydicom_ libraries [7] were used. MRQy iteratively parses either a single directory input (containing files) or resources through a directory of directories, in order to read in the image volume as well as parse image metadata.

### III.B. Backend Processing
#### III.B.1 Foreground Detection
As the MRI volume input to MRQy could be acquired from any body region, it is crucial to first identify the primary area within the volume from which quality measures are calculated. An in-house image processing algorithm was developed to efficiently and automatically extract and separate the background (outside the body) from the foreground (primary region of interest), as illustrated in Figure 3.

<p align="center">
  <img width="750" height="300" src="https://user-images.githubusercontent.com/50635618/88126981-b29c1200-cba0-11ea-83a2-97d16b52ea54.PNG">
  <br>
     <em>Figure 2. Schematic of the foreground detection algorithm. </em>
</p>






























## References
[1] A. Basu, D. Warzel, A. Eftekhari, J. S. Kirby, J. Freymann, J. Knable, A. Sharma, and P. Jacobs, Call for Data Standardization:  Lessons Learned and Recommendations in an Imaging Study,  JCO Clinical Cancer Informatics, 1–11 (2019).

[2] T.  Leek,  R.  B.  Scharpf,  H.  C.  Bravo,  D.  Simcha,  B.  Langmead,  W.  E.  Johnson, D. Geman, K. Baggerly, and R. A. Irizarry, Tackling the widespread and critical impact of batch effects in high-throughput data,  Nature Reviews Genetics, 733–739 (2010).

[3] L. Scarpace, T. Mikkelsen, S. Cha, S. Rao, S. Tekchandani, D. Gutman, J. Saltz, B. Erickson, N. Pedano, A. Flanders, J. Barnholtz-Sloan, Q. Ostrom, D. Barboriak, and L. Pierce, Radiology Data from The Cancer Genome Atlas Glioblastoma Multiforme [TCGA-GBM] collection, The Cancer Imaging Archive, http://doi.org/10.7937/K9/TCIA.2016.RNYFUYE9.

[4] E. A. Gardner, J. H. Ellis, R. J. Hyde, A. M. Aisen, D. J. Quint, and P. L. Carson, Detection of degradation of magnetic resonance (MR) images: comparison of an automated MR image-quality analysis system with trained human observers, Academic Radiology 2, 277--281 (1995).

[5] O. Ieremeiev, V. Lukin, N. Ponomarenko, and K. Egiazarian, Robust linearized combined metrics of image visual quality, Electronic Imaging 2018, 260--1--260--6 (2018).

[6] J. P. Woodard and M. P. Carley-Spencer, No-reference image quality metrics for structural MRI, Neuroinformatics 4, 243--262 (2006).

[7] P. S. Foundation, The Python Package Index (PyPI), https://pypi.org/.

