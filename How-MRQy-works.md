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

The major components of the MRQy tool are illustrated in the Figure below, which can be sub-divided into three specific modules: Input, Backend Processing, and Front-end Visualization. 

<p align="center">
  <img width="750" height="350" src="https://user-images.githubusercontent.com/50635618/88086388-4c3dd200-cb55-11ea-8008-e09d9851e140.PNG">
  <br>
     <em>Figure. Schematic for overall MRQy workflow and major components. </em>
</p>

### Input
To ensure MRQy supported popular file formats for storing radiographic data (e.g. _.dcm_, _.nii_, _.mha_, and _.ima_), the packages _medpy_ and _pydicom_ libraries [7] were used. MRQy iteratively parses either a single directory input (containing files) or resources through a directory of directories, in order to read in the image volume as well as parse image metadata.

### Backend Processing
#### Foreground Detection
As the MRI volume input to MRQy could be acquired from any body region, it is crucial to first identify the primary area within the volume from which quality measures are calculated. An in-house image processing algorithm was developed to efficiently and automatically extract and separate the background (outside the body) from the foreground (primary region of interest).

#### Information Extraction
Two major types of information were extracted from each MRI volume, broadly categorized as _Metadata_ and _Measurements_ (summarized in the  Table below). These were saved into a tab-separated file for further analysis.

* _Metadata:_
This information was directly extracted from file headers, such as voxel resolution or MRI volume dimensions (summarized in Rows 1-10). 

* _Measurements:_
These were selected from a survey of the medical imaging literature for detecting specific artifacts in MRI scans. 
This list included statistical measures (e.g. range, variance, %CV) as well as second-order statistics and filter-based measures (e.g. contrast per pixel (CPP), entropy focus criterion (EFC), signal-to-noise ratios of different regions). Rows 13-23 summarizes the measures extracted by MRQy, their mathematical formulation, and what type of artifact they were each intended to quantify.

<p align="center">
  <img width="750" src="https://user-images.githubusercontent.com/50635618/76733243-cb9a3f80-6736-11ea-8100-a1bdb6f60d3f.png">
  <br>
     <em>Table of metadata and measurements extracted. </em>
</p>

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

This part displays all the slices on the picked patient. By glancing the images in this section, the user has more ability to control the data quality (see Figure 7).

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

### User-Specified Settings
By default, MRQy extracts a series of metadata information as well as image quality measures. Additional tag fields or private metadata can also be pulled on each scan based on specifying them in a _.txt_ file input as follows:
```
python QC.py output_folder_name "input directory" -t "tags .txt address"
```

In addition, the user can supply a configuration for the foreground detection algorithm.  By using the following command, the tool computes the foreground region for each image object separately:
```
python QC.py output_folder_name "input directory" -c "True"
```
The default value for the -c flag is _False_ in which the whole body part is considered as the foreground mask.