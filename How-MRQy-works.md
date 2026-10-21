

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
  <img width="1200" alt="download" src="https://github.com/user-attachments/assets/85c3b1e4-83f1-4878-8bd7-212e70007c87" />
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
#### Foreground and Background Segmentation

RadQy separates each selected image slice into foreground and background regions used to calculate image quality measurements.

Users can choose among three segmentation methods using `--segmenter`: `otsuhull` (default), `adaptiveborder`, and `unet`. The U-Net method requires a trained model checkpoint at `backend/seg/mri/models/unet.pt`.

Masks are computed during quality assessment even when they are not saved. Include `--save-fgbg` to export foreground and background masks as PNG files for visual inspection.

#### Information Extraction

RadQy extracts two main categories of information: **Metadata** and **Quality Measurements**. These are saved for each participant group in a tab-separated file, `results.tsv`.

- **Metadata:** Available information describing the scan and its acquisition, such as manufacturer, magnetic field strength, image dimensions, pixel spacing, and slice thickness. DICOM metadata fields are configured in `backend/config/mri-tags.yaml` or `backend/config/ct-tags.yaml`, selected through `--scantype`. For NIfTI inputs, geometry is read from the image header, while optional JSON sidecars can supply additional metadata. Fields unavailable across the selected input are omitted from the output.

- **Quality Measurements:** Measurements describing image intensity distributions, variation, contrast, and signal-to-noise characteristics. RadQy computes measurements for each selected slice and averages the finite results independently for each participant group. If a measurement has no finite results, its participant-level value is left missing and displayed as `NA` in the frontend.

The output also includes the selected slice count (`NSL`) and `FAIL_FRAC`, which currently counts non-finite metric results across slices. Despite its name, `FAIL_FRAC` is a count rather than a normalized fraction and does not include every type of processing failure.

Results are stored in `frontend/Data/<dataset_name>/results.tsv` for further analysis and interactive review.

<html>
<body>
<!--StartFragment--><html><head></head><body><h4><span>Metadata and Quality Measurement Reference</span></h4><p><span>The following tables describe the default MRI metadata fields and the quality measurements registered in RadQy. Metadata availability depends on the input format and configuration. CT metadata fields are configured separately in </span><code><span>backend/config/ct-tags.yaml</span></code><span>.</span></p><p><strong><span>Metadata</span></strong></p>

| Field | Description | Units |
| --- | --- | --- |
| `NSL` | Number of selected slices in the participant group | Count |
| `MFR` | Scanner manufacturer | Text |
| `B0` | Magnetic field strength | T |
| `TR` | Repetition time | Source metadata units |
| `TE` | Echo time | Source metadata units |
| `ROW` | Number of image rows | Pixels |
| `COL` | Number of image columns | Pixels |
| `VRX` | First in-plane spacing component | mm |
| `VRY` | Second in-plane spacing component | mm |
| `VRZ` | DICOM slice thickness or NIfTI through-plane spacing | mm |


<p><strong><span>Aggregation and implementation notes</span></strong></p><ul><li><p><span>Finite per-slice measurements are averaged independently for each participant group. Missing results appear as </span><code><span>NA</span></code><span> in the frontend.</span></p></li><li><p><code><span>SNR1</span></code><span>, </span><code><span>SNR2</span></code><span>, </span><code><span>SNR4</span></code><span>, </span><code><span>CNR</span></code><span>, </span><code><span>CJV</span></code><span>, and </span><code><span>FBER</span></code><span> use </span><code><span>μF / σF</span></code><span> as a fallback when their background-dependent calculation is unavailable or invalid.</span></p></li><li><p><code><span>CVP</span></code><span> currently uses all supplied foreground values rather than a separately sampled foreground patch.</span></p></li><li><p><span>† The Fourier, wavelet, and GLCM implementations require two-dimensional input. The current processing loop supplies flattened foreground values, so these measurements return missing values through that pipeline.</span></p></li><li><p><code><span>CPP</span></code><span> reshapes flattened foreground values into a single-column array, which does not preserve the original two-dimensional pixel neighborhoods.</span></p></li><li><p><code><span>PSNR</span></code><span> can fail when the foreground and background arrays have incompatible lengths.</span></p></li><li><p><code><span>FAIL_FRAC</span></code><span> does not include skipped image reads, segmentation failures, or metric exceptions.</span></p></li></ul></body></html><!--EndFragment-->
</body>
</html>

### Front-end Visualization

RadQy provides a browser-based HTML/JavaScript interface for exploring metadata, image quality measurements, and scan previews. Open `frontend/index.html`, click **View Results**, and select the generated `results.tsv`.

The interface includes a results table, parallel coordinate and bar charts, UMAP visualization, and image and mask views. Participant selections are linked across these views. Panels can be shown or hidden using the buttons at the top of the interface.

Additional tools support annotations, external metadata imports, custom participant selection, table export, cohort exploration, and optional AI-assisted reporting.

#### Results Table

Metadata and quality measurements appear together in a single sortable table. Columns are grouped as:

- **TAGs:** Extracted metadata and selected slice counts.
- **IQMs:** Image quality measurements.
- **AUXs:** Participant information and user-created annotations.
- **EXTs:** Imported external data.

Click a column heading to sort the results. Select participants to highlight their corresponding entries in linked charts and UMAP and display their scan previews. Missing measurement values are displayed as `NA`.

Users can add editable annotation columns, show or hide columns through the **Metrics** menu, and remove selected participants from the current review. External columns can be loaded from CSV, TSV, TXT, or Excel files. Imported data aligns by row position rather than patient ID, so its row order must match the RadQy table.

Use **Copy** or **Save** to export results. Save exports visible columns for selected participants, or all participants when none are selected, to Excel when the bundled Excel library is available. Export the table to retain annotations and review changes. 
<p align="center">
  <img width="1004" height="279" alt="RadQy-table" src="https://github.com/user-attachments/assets/356ec49f-2f2c-4f2d-980f-920c54ce3d7b" />
  <br>
     <em>*Figure 2. RadQy results table displaying participant metadata and quality measurements. Participant P1 is selected for linked review across the charts, UMAP visualization, and image panel.*  </em>
</p>

#### Charts

RadQy provides parallel coordinate and bar charts for comparing numeric metadata and quality measurements across participants. Participant selections are linked to the results table, UMAP, and image views.

##### Parallel Coordinates

Each line represents one participant, and each vertical axis represents a numeric metadata field or quality measurement. The position of the line on each axis indicates that participant’s value.

Use this chart to compare measurement profiles, investigate relationships between variables, and identify potential outliers. Participants with similar profiles have overlapping or closely grouped lines. Selected participants are highlighted with darker lines.

<p align="center">
  <img width="1004" alt="RadQy parallel coordinate chart" src="https://github.com/user-attachments/assets/c8557da0-e398-49f0-a65c-f57e16d5efb1" />
  <br>
  <em>Figure 3. Parallel coordinate chart showing variation across numeric metadata and quality measurements. The dark highlighted line represents participant P1, selected in Figure 2.</em>
</p>

##### Bar Chart

Click **Switch to BAR** to display the bar chart. Each bar represents one participant’s value for the variable selected under **Measure by**.

Use **Sort by** and the sort-direction control to change the ordering of participants. Selecting a participant highlights the corresponding bar and updates the linked views.

Click **Switch to PCP** to return to the parallel coordinate chart.

<p align="center">
  <img width="1004" height="417" alt="RadQy-bar-chart" src="https://github.com/user-attachments/assets/d0f66821-2d1f-47a9-a3a5-69b5155f3a74" />
  <br>
     <em>Figure 4. Bar chart comparing foreground intensity range (RNG) across ten participants, sorted by RNG in descending order.</em>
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

