

# Table of Contents
- [Input](#Input)
- [Backend Processing](#Backend-Processing)
  * [Foreground Detection](#Foreground-Detection)
  * [Information Extraction](#Information-Extraction)
- [Front-end Visualization](#Front-End-Visualization)
  * [Tables](#Tables)
  * [Charts](#Charts)
  * [Scatter Plots](#Scatter-Plots)
- [User-specified Settings](#User-Specified-Settings)

RadQy consists of three main components: input, backend processing, and frontend visualization. The Python backend reads imaging data, extracts available metadata, selects slices, computes foreground/background masks and image quality measurements, and exports results. The browser-based frontend supports interactive review of these results through tables, charts, UMAP, and image views, with additional tools for cohort exploration and optional AI-assisted reporting.

<p align="center">
  <img width="2400" height="1510" alt="download" src="https://github.com/user-attachments/assets/85c3b1e4-83f1-4878-8bd7-212e70007c87" />
  <br>
     <em>Figure 1. RadQy workflow showing imaging inputs, backend processing, and interactive frontend visualization. Dashed arrows indicate optional mask export and AI-assisted reporting.
</em>
</p>

### Input

RadQy recursively searches the directory supplied through `--inputdir` for supported imaging files.

Supported inputs include:

- **DICOM:** Image files read using pydicom, including files with `.dcm` or `.dicom` extensions and other files identified by a DICOM header.
- **NIfTI:** Scalar 2D or 3D images with `.nii` or `.nii.gz` extensions, read using SimpleITK. Four-dimensional NIfTI images are not currently supported.
- **Optional JSON sidecars:** NIfTI files may have a matching JSON file containing additional metadata. For example, `scan.nii.gz` may be accompanied by `scan.json`. Available matching fields supplement the geometry information read from the NIfTI header.

Use `--scantype mri` or `--scantype ct` to select the corresponding metadata configuration.

For processing and output, RadQy groups slices by the top-level folder within the input directory, the immediate parent folder, and the patient ID. For NIfTI inputs, the patient ID is obtained from supported sidecar fields when available; otherwise, the filename is used. Keep different scan series in separate folders to avoid combining them into one participant group.

The input directory’s name determines the output dataset folder:

```text
frontend/Data/<dataset_name>/
```

### Backend Processing
#### Foreground Detection
As the MRI volume input to MRQy could be acquired from any body region, it is crucial to first identify the primary area within the volume from which quality measures are calculated. An in-house image processing algorithm was developed to efficiently and automatically extract and separate the background (outside the body) from the foreground (primary region of interest).

#### Information Extraction
Two major types of information are extracted from each MRI volume, broadly categorized as _Metadata_ and _Measurements_ (summarized in the  Table below). These are saved into a tab-separated file for further analysis.

* _Metadata:_
This information is directly extracted from file headers, such as voxel resolution or MRI volume dimensions (summarized in Rows 1-10). In addition to a default set of tags, additional metadata can be extracted from file header [based on user specifications](#User-Specified-Settings).

* _Measurements:_
These were selected from a survey of the medical imaging literature for detecting specific artifacts in MRI scans. 
This list includes statistical measures (e.g. range, variance, %CV) as well as second-order statistics and filter-based measures (e.g. contrast per pixel (CPP), entropy focus criterion (EFC), signal-to-noise ratios of different regions). Rows 13-23 summarizes the measures extracted by MRQy, their mathematical formulation, and what type of artifact they are each intended to quantify.

<p align="center">
  <img width="750" src="https://user-images.githubusercontent.com/50635618/76733243-cb9a3f80-6736-11ea-8100-a1bdb6f60d3f.png">
  <br>
     <em>Table of metadata and measurements extracted. </em>
</p>

### Front-end Visualization
The interactive user-interface of MRQy is built as a locally hosted HTML5/Javascript file (compatible with most popular web browsers such as Google Chrome, Firefox, and Chromium) that is specifically designed to enable real-time analytics, data filtering, and interactive visualization by the end-user. The goal is to allow end-users to easily investigate trends in site- or scanner-variations within an MRI cohort, as well as identify those scans that require additional processing due to the presence of artifacts. The MRQy interface splits into 3 major sections, all of which are inter-connected. Any individual section can also be disabled or re-enabled by the end-user to provide a fully customizable interface.

#### Tables
Extracted metadata and measures appear in separate tables within the interface. Each table has sortable columns to easily view outliers in numeric values. Any incomplete metadata values are displayed as "NA" (as well as being ignored in subsequent visualizations). Information can easily be copied out of the tables, which are also fully configurable including allowing for removal of specific subjects or specific columns. 
<p align="center">
  <img width="1100" height="370" src="https://user-images.githubusercontent.com/50635618/88191985-02fb8a00-cc0a-11ea-8156-fe541da06915.PNG">
  <br>
     <em>Figure 2. Snapshot of both metadata and measures tables of the MRQy front-end. The highlighted row for patient ID TCGA-76-6663 is selected in both tables.  </em>
</p>


#### Charts
* _Parallel Coordinate (PC):_
This is a multivariate visualization tool that has been shown to be effective for understanding trends within multi-variate datasets. For each MRI volume, a polyline is plotted (i.e. an unbroken line segment) which connects vertices of patient measurements on the parallel axes; i.e the vertex position on each axis corresponds to the value of the point for that specific metadata field or measure. The PC chart offers a visual approach to check variations in each measure as they related to the rest of the cohort as well as aid in the identification of outliers. If all the patients are consistent in all the measures, a series of straight lines would be plotted across all of the axes. 
<p align="center">
  <img width="1100" height="230" src="https://user-images.githubusercontent.com/50635618/88192322-64bbf400-cc0a-11ea-922b-93a7f0d2cfe7.PNG">
  <br>
     <em>Figure 3. A snapshot of the PC chart. The yellow highlighted line corresponds to the selected row in Figure 2.</em>
</p>

* _Bar:_
A single bar is plotted per MRI volume for a selected variable (either metadata or measures). This provides an alternative approach to evaluating individual variables, where outliers would be markedly taller or shorter than the remainder of the cohort. 

<p align="center">
  <img width="1100" height="230" src="https://user-images.githubusercontent.com/50635618/88197409-7607ff00-cc10-11ea-9de9-c2c283df2a91.PNG">
  <br>
     <em>Figure 4. A snapshot of the bar chart. By clicking on the bar chart button in Figure 3 this plot will be shown. The yellow highlighted bar corresponds to the selected subject in Figures 2 and 3.</em>
</p>

* _Images:_
All the slices for a given patient volume are shown. Any outlier datasets can be quickly visually evaluated for obvious artifacts or issues.

<p align="center">
  <img width="1100" height="170" src="https://user-images.githubusercontent.com/50635618/88200320-0136c400-cc14-11ea-8ce5-a705eb1ec65f.PNG">
  <br>
     <em>Figure 5. A snapshot of the image section front-end.</em>
</p>

#### Scatter Plots

To examine how the MRI volumes in a cohort relate to one another as well as to examine site- or scanner-specific trends, 2 different "embeddings" were computed based on the t-SNE and UMAP algorithms within the Python backend.
Both these algorithms take as input all 23 measures for each patient and output a 2-dimensional embedding space (visualized as a scatter plot) where similarities between patients are preserved. While t-SNE yields a relatively robust representation of overall cohort structure, UMAP additionally provides a topological data structure for the cohort.
t-SNE was implemented using the  _sklearn.manifold_ Python package with default parameters (e.g. _n_components = 2, perplexity = 30, random_state = 0_), while UMAP utilized the _umap-learn_ Python package in the backend with default parameters (_n_components = 1, n_neighbors= 15, min_dist= 0.1, metric = "euclidean"_). 
These scatter plots are visualized based on the [Plotly](https://plotly.com/) popular framework. Each panel has basic plot control functions.
<p align="center">
  <img width="900" height="350" src="https://user-images.githubusercontent.com/50635618/88205381-ad7ba900-cc1a-11ea-825f-ad873b27b249.png">
  <br>
     <em>Figure 6. Scatter plots and control tools. Highlighted nodes correspond to the selected patient from the Figures above.</em>
</p>

### User-Specified Settings
By default, MRQy extracts a series of metadata information as well as image quality measures, as described above. Additional tag fields or private metadata can also be pulled from each scan based on specifying them via a _.txt_ file input as follows:
```
python QC.py output_folder_name "input directory" -t "tags .txt address"
```

In addition, the user can supply a configuration for the foreground detection algorithm - either to detect objects separately or as a single object.  By using the following command, the tool computes the foreground region for each image object separately:
```
python QC.py output_folder_name "input directory" -c "True"
```
The default value for the -c flag is _False_ in which the whole body part is considered as the foreground mask.

Moreover, the user can specify if the foreground masks are needed to be saved or not by:

```
python QC.py output_folder_name "input directory" -s "True"
```
The default value for the -s flag is _False_ in which the foreground mask won't save in the output directory. 

The user can also work with the input folder names as the subject's ID. This functionality may be useful for the same subjects with different series of scans (e.g. in DICOM files). The syntax for this option is as follows:
```
python QC.py output_folder_name "input directory" -f "True"
```
The default value for the -f flag is _False_.

In some experiments applying a QC action over a fraction of the whole volume is needed. By the following command, one can force MRQy to analyze  *desired_value percent* of the middle of the volume scans. 
```
python QC.py output_folder_name "input directory" -u  desired_value_percent
```
The default value for the -n flag is _100%_ in which the whole volume is considered as the input. 

In order to have quick QC results, the user can run MRQy over some samples of the scans instead of all scans through the bellow command: 
```
python QC.py output_folder_name "input directory" -b  sample_size
```
The default value for the -b flag is sample_size = 1 in which all the scans are considered as the input samples. 