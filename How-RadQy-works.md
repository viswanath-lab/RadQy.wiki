
# Table of Contents

- [Input](#input)
- [Backend Processing](#backend-processing)
  - [Foreground and Background Segmentation](#foreground-and-background-segmentation)
  - [Information Extraction](#information-extraction)
  - [Metadata and Quality Measurement Reference](#metadata-and-quality-measurement-reference)
- [Front-end Visualization](#front-end-visualization)
  - [Results Table](#results-table)
  - [Charts](#charts)
  - [Images and Masks](#images-and-masks)
  - [UMAP](#umap)
  - [Cohort Finder](#cohort-finder)
  - [AI-Assisted Reporting](#ai-assisted-reporting)
- [User-Specified Settings](#user-specified-settings)

RadQy consists of three main components: input, backend processing, and frontend visualization. The Python backend reads imaging data, extracts available metadata, selects slices, computes foreground/background masks and image quality measurements, and exports results. The browser-based frontend supports interactive review of these results through tables, charts, UMAP, and image views, with additional tools for cohort exploration and optional AI-assisted reporting.

<p align="center">
  <img width="1200" alt="Figure-1-workflow-N129" src="https://github.com/user-attachments/assets/a791f3cb-e4ea-4446-9ec3-4f592fa610f3" />
  <br>
     <em>Figure 1. RadQy workflow showing imaging inputs, backend processing, and interactive frontend visualization for a 129-participant pre-treatment MRI cohort. Dashed arrows indicate optional mask export and AI-assisted reporting.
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
  <img width="990" height="275" alt="Figure-2-table" src="https://github.com/user-attachments/assets/27e44d51-da4f-49cb-acec-4a321ef3c9d3" />
  <br>
     <em>Figure 2. RadQy results table for a 129-participant pre-treatment MRI cohort. Participant P16 (Case022) is selected for linked review across the charts, UMAP visualization, and image panel.  </em>
</p>

#### Charts

RadQy provides parallel coordinate and bar charts for comparing numeric metadata and quality measurements across participants. Participant selections are linked to the results table, UMAP, and image views.

##### Parallel Coordinates

Each line represents one participant, and each vertical axis represents a numeric metadata field or quality measurement. The position of the line on each axis indicates that participant’s value.

Use this chart to compare measurement profiles, investigate relationships between variables, and identify potential outliers. Participants with similar profiles have overlapping or closely grouped lines. Selected participants are highlighted with darker lines.

<p align="center">
  <img width="990" height="315" alt="Figure-3-parallel-coordinates" src="https://github.com/user-attachments/assets/07f26131-f227-4f61-86c4-e5404edadae3" />
  <br>
  <em>Figure 3. Parallel coordinate chart showing numeric metadata and quality measurements across 129 participants. The dark highlighted line represents participant P16, selected in Figure 2.</em>
</p>

##### Bar Chart

Click **Switch to BAR** to display the bar chart. Each bar represents one participant’s value for the variable selected under **Measure by**.

Use **Sort by** and the sort-direction control to change the ordering of participants. Selecting a participant highlights the corresponding bar and updates the linked views.

Click **Switch to PCP** to return to the parallel coordinate chart.

<p align="center">
  <img width="990" height="320" alt="Figure-4-bar-chart" src="https://github.com/user-attachments/assets/7b992b68-76b0-426e-ac70-6f3ee263d0ed" />
  <br>
     <em>Figure 4. Bar chart comparing foreground intensity range (RNG) across 129 participants, sorted by RNG in descending order. The dark highlighted bar represents participant P16.</em>
</p>

#### Images and Masks

Select a participant in the table or a linked chart to inspect their exported slice previews. These previews correspond to the slices retained during processing.

Use the **Image**, **FG Mask**, and **BG Mask** buttons to show or hide the original thumbnails, foreground masks, and background masks. Foreground and background masks are available only when RadQy was run with `--save-fgbg`.

Review the thumbnails alongside the quality measurements to investigate potential artifacts. Inspect the masks to check whether the segmentation separates the intended foreground and background regions.

<p align="center">
  <img width="750" height="590" alt="Figure-5-images-masks" src="https://github.com/user-attachments/assets/2bd34a22-99cc-473e-847b-6a414590262b" />
  <br>
  <em>Figure 5. Slice previews for participant P16 (Case022), showing slices 15–22 with the image thumbnail (im), foreground mask (fg), and background mask (bg). Masks were generated using OtsuHull segmentation</em>
</p>

#### UMAP

RadQy computes a UMAP embedding in the browser to explore similarities and differences between participants. Each point represents one participant. The default view uses two dimensions.

The embedding uses visible columns identified as numeric, which may include metadata, quality measurements, and user-added fields. Changing the available numeric columns can therefore change the embedding.

Use the UMAP controls to adjust:

- **nComponents:** Number of embedding dimensions.
- **nNeighbors:** Neighborhood size used when constructing the embedding; adjusted internally for the number of participants.
- **distanceFn:** Distance function used to compare participants.
- **minDist:** Minimum-distance parameter controlling how tightly points can group.
- **Spread:** Parameter controlling the embedding’s overall scale.

Participant selections are linked to the table, charts, and image views. Use the plot controls to zoom, pan, and select points.

UMAP can help investigate potential cohort structure and acquisition-related patterns. Clusters alone do not establish batch effects or image quality differences; interpret them alongside metadata, measurements, and image review.

The current interface provides UMAP rather than t-SNE. Embedding coordinates are computed in the frontend and are not saved in the backend `results.tsv`.

<p align="center">
  <img width="990" height="362" alt="Figure-6-UMAP" src="https://github.com/user-attachments/assets/c49480c3-c1ea-4c2c-93cc-3eb77c119a28" />
  <br>
  <em>Figure 6. Browser-based UMAP visualization of 129 participants. The dark highlighted point represents participant P16. Controls allow adjustment of embedding parameters and exploration of the plot.</em>
</p>

#### Cohort Finder

Cohort Finder groups participants using k-means clustering of their current two-dimensional UMAP coordinates. It can also assign train/test labels within each cluster.

To use Cohort Finder:

1. Load a dataset and display its UMAP visualization.
2. Click **Cohort Finder**.
3. Choose the number of clusters (`k`), between 2 and the number of participants.
4. Optionally specify the percentage of participants assigned to training within each cluster.
5. Apply the settings to generate cluster and split labels.

The results are added to the table as auxiliary columns:

- **CohortCluster:** Cluster membership for each participant.
- **CohortSplit:** Training or test assignment.

These labels support further cohort exploration and can be exported with the results table. They do not move image files or train a model.

Clustering depends on the current UMAP embedding. Changing the input variables or embedding parameters can change the resulting groups. Random initialization and train/test assignment can also produce different results between runs.

<p align="center">
  <img width="990" height="671" alt="Figure-7-cohort-finder" src="https://github.com/user-attachments/assets/644a0996-ce81-4712-b0bf-6ca359dfb7d3" />
  <br>
  <em>Figure 7. Cohort Finder results for 129 participants using three clusters and an 80% training assignment within each cluster. Auxiliary columns record cluster membership and train/test assignment. Matching colors link participants in the table and UMAP visualization. This run produced clusters of 45, 32, and 52 participants; assignments may vary between runs.</em>
</p>

#### AI-Assisted Reporting

RadQy provides optional AI-assisted reporting to summarize the loaded dataset and answer questions about its metadata and quality measurements.

To use this feature:

1. Load a `results.tsv` file.
2. Click **Report** and confirm that you want to open the report panel.
3. Enter an OpenAI API key and connect.
4. Review the generated report and use the question field to ask about the loaded dataset.
5. Use **Copy** to retain the generated report.

An internet connection and an OpenAI API key with available API usage are required. API requests may incur charges.

The reporting workflow sends table-derived context to OpenAI, including the dataset name, summary statistics, example categorical values, and participant identifiers associated with extreme measurements or potential outliers. Scan images are not sent by this workflow.

Users can optionally save the API key encrypted on the device using a passphrase. Otherwise, the key is held in memory for the current page session.

Reports are based on the available table data, rather than direct inspection of scan images. Review generated statements against the measurements, metadata, and image previews before using them in an analysis or publication.

<p align="center">
  <img width="990" height="1046" alt="Figure-8-AI-report-and-assistant" src="https://github.com/user-attachments/assets/559c49a0-2fe9-4b1a-b8c7-e065afc9e04e" />
  <br>
  <em>Figure 8. Excerpt from an AI-assisted quality control report for 129 MRI participants, showing the dataset overview, metric summaries, and potential outliers linked to participant records. Generated interpretations require user review.</em>
</p>

### User-Specified Settings

RadQy provides command-line options for selecting the input dataset, scan type, segmentation method, slice sampling, and mask export. Run commands from the repository’s root directory.

#### Input Directory and Scan Type

Specify the input directory with `--inputdir` and select `mri` or `ct` using `--scantype`:

```bash
python backend/radqy.py --inputdir "PATH_TO_DATASET" --scantype mri
```

For CT data, replace `mri` with `ct`. The scan type selects the corresponding metadata configuration.

#### Segmentation Method

Use `--segmenter` to choose `otsuhull` (default), `adaptiveborder`, or `unet`:

```bash
python backend/radqy.py --inputdir "PATH_TO_DATASET" --scantype mri --segmenter adaptiveborder
```

The U-Net method requires the checkpoint at `backend/seg/mri/models/unet.pt`.

#### Middle-Slice Selection

Use `--middle-percent` to retain a central percentage of slices within each participant group. The default is `100`, which retains all slices.

For example, retain the middle half:

```bash
python backend/radqy.py --inputdir "PATH_TO_DATASET" --scantype mri --middle-percent 50
```

#### Slice Sampling

Use `--num-samples` to set the sampling stride after middle-slice selection. The default is `1`, which processes every retained slice. A value of `2` processes every other retained slice:

```bash
python backend/radqy.py --inputdir "PATH_TO_DATASET" --scantype mri --num-samples 2
```

#### Foreground and Background Mask Export

Include `--save-fgbg` to export foreground and background masks as PNG files:

```bash
python backend/radqy.py --inputdir "PATH_TO_DATASET" --scantype mri --save-fgbg
```

Mask export is disabled by default. Segmentation is still performed when masks are not exported.

#### Metadata Configuration

Edit the appropriate YAML file to configure metadata extraction:

- MRI: `backend/config/mri-tags.yaml`
- CT: `backend/config/ct-tags.yaml`

Entries map metadata field names to output abbreviations. For example:

```yaml
Acquisition:
  Manufacturer: MFR
  Magnetic Field Strength: B0
  Repetition Time: TR
  Echo Time: TE
```

For DICOM inputs, field names must correspond to supported DICOM keywords when spaces are removed. Additional fields are included only when values are available in the selected input.

#### Processing Progress

Include `--verbose` to display additional file and slice processing information:

```bash
python backend/radqy.py --inputdir "PATH_TO_DATASET" --scantype mri --verbose
```

#### Combining Options

Options can be combined. This example processes every other slice within the middle half of each participant group, uses OtsuHull segmentation, and exports masks:

```bash
python backend/radqy.py --inputdir "PATH_TO_DATASET" --scantype mri --middle-percent 50 --num-samples 2 --segmenter otsuhull --save-fgbg
```
