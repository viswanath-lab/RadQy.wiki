# Table of Contents
- [Introduction](#Introduction)
- [Properties](#Properties)
- [Format and Usage](#Format-and-Usage)
- [User-Specified Settings](#User-Specified-Settings)
- [How MRQy works](https://github.com/ccipd/MRQy/wiki/An-Example-of-Quality-Control-using-MRQy)
- [Usage example: MRQy for quality assessment of TCIA data](https://github.com/ccipd/MRQy/wiki/An-Example-of-Quality-Control-using-MRQy)

## Introduction
A key aspect to using MR imaging scans obtained from different institutions or scanners for reliable model development and optimization of computational imaging tools is to curate datasets with minimal to no artifacts; to ensure that inherent image quality issues do not impact model performance [1]. Evaluating variations and relative image quality between cohorts could provide critical insights for determining whether a machine learning model or image analysis algorithm that was developed on one cohort will perform reproducibly on a different cohort. 

This wiki describes the usage of MRQy, a new open-source quality control and assurance tool for MR imaging data, which can be used as a pre-analytical step when developing computational pipelines including radiomics, image analysis, and machine learning. 

[![MRQy](https://yt-embed.herokuapp.com/embed?v=SwQqt2iJAPw)](https://www.youtube.com/watch?v=SwQqt2iJAPw "MRQy")

## Properties
MRQy leverages a Python-JavaScript framework and has been specialized for analyzing large-scale MRI cohorts through the following modules: (i) automatic foreground detection for any MR image from any body region, from which it will (ii) extract a series of imaging-specific metadata and quality measures generalized to work with any structural MR sequence, in order to (iii) compute representations that capture relevant MR image quality trends in a data cohort.

These are presented within a specialized HTML5-based front-end which can be easily interrogated by the end-user to identify batch effects and imaging artifacts towards curation of MR imaging cohorts of acceptable quality for model development; as we will demonstrate using a representative large-scale MRI cohort from TCIA.

MRQy works in an unsupervised standalone setting, can be run efficiently on a standard computer, and has a modular design to allow for easy incorporation of additional algorithms and metrics as plugins in the future. MRQy has been developed in an organ-agnostic fashion i.e. it can be used to evaluate image quality of MR scans obtained from any body organ or region. MRQy provides quantitative metrics for benchmarking the quality and consistency of MRI data, as well as to identify batch effects i.e. systematic occurrences of technical variations such as voxel
resolution or fields-of-view. By using MRQy in an active fashion, one could develop a more homogeneous cohort of MRI data that is of consistent quality which could ensure accurate generalizability of computational pipelines and models. 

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
