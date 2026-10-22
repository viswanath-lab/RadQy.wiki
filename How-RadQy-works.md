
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
  <img width="1200" alt="Figure-1-workflow" src="https://github.com/user-attachments/assets/ef757407-d9ec-42e4-aa9d-dd88f450fc54" />
  <br>
     <em>Figure 1. RadQy workflow showing imaging inputs, backend processing, and interactive frontend visualization for a 150-participant BraTS-PEDs T1c cohort. Dashed arrows indicate optional mask export and AI-assisted reporting. The frontend inset combines actual interface panels.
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

Users can choose among three implemented segmentation methods using `--segmenter`: `otsuhull` (default), `adaptiveborder`, and `unet`. The U-Net method requires a trained model checkpoint at `backend/seg/mri/models/unet.pt`.

Masks are computed during quality assessment even when they are not saved. Include `--save-fgbg` to export foreground and background masks as PNG files for visual inspection. These masks distinguish image foreground from background; they are not tumor or anatomical segmentation labels.

#### Information Extraction

RadQy extracts two main categories of information: **Metadata** and **Quality Measurements**. These are saved for each participant group in a tab-separated file, `results.tsv`.

- **Metadata:** Available information describing the scan and its acquisition, such as manufacturer, magnetic field strength, image dimensions, pixel spacing, and slice thickness. DICOM metadata fields are configured in `backend/config/mri-tags.yaml` or `backend/config/ct-tags.yaml`, selected through `--scantype`. For NIfTI inputs, geometry is read from the image header, while optional JSON sidecars can supply additional metadata. Metadata fields unavailable across the selected input are omitted from the output.

- **Quality Measurements:** Measurements describing image intensity distributions, variation, contrast, signal-to-noise characteristics, and texture. RadQy calculates measurements for each selected slice and averages the finite results independently for each participant group. If a measurement has no finite results, its participant-level value is left missing and displayed as `NA` in the frontend.

The output also includes the selected slice count (`NSL`) and `FAIL_FRAC`, which counts non-finite metric results across slices. Despite its name, `FAIL_FRAC` is a count rather than a normalized fraction and does not include every type of processing failure.

Results are stored in `frontend/Data/<dataset_name>/results.tsv` for further analysis and interactive review.

#### Metadata and Quality Measurement Reference

The following tables describe the default MRI metadata fields and the quality measurements registered in RadQy. Metadata availability depends on the input format and configuration. CT metadata fields are configured separately in `backend/config/ct-tags.yaml`.

##### Metadata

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
| `VRZ` | DICOM slice thickness or NIfTI through-plane voxel spacing | mm |

##### Quality Measurements

RadQy registers 29 per-slice quality measurements and reports `FAIL_FRAC` as an additional processing summary. A registered measurement may return a missing value because of the input data or current implementation limitations.

| Field | Description |
| --- | --- |
| `MEAN` | Mean foreground intensity |
| `RNG` | Range of foreground intensities: maximum minus minimum |
| `VAR` | Variance of foreground intensities |
| `CV` | Foreground coefficient of variation, expressed as a percentage |
| `CPP` | Contrast per pixel based on a Laplacian filter; see the implementation notes below |
| `PSNR` | Peak signal-to-noise ratio |
| `SNR1` | Foreground standard deviation divided by background standard deviation |
| `SNR2` | Mean foreground intensity divided by background standard deviation |
| `SNR3` | Foreground standard deviation divided by the standard deviation of mean-centered foreground values; generally approximately 1 |
| `SNR4` | Mean foreground intensity divided by mean background intensity |
| `CNR` | Foreground/background mean intensity difference divided by background standard deviation |
| `CVP` | Foreground coefficient of variation; currently calculated from all supplied foreground values |
| `CJV` | Coefficient of joint variation between foreground and background |
| `EFC` | Entropy focus criterion |
| `FBER` | Foreground-to-background energy ratio |
| `SKW` | Skewness of foreground intensities |
| `KURT` | Excess kurtosis of foreground intensities |
| `LFR` | Low-frequency energy ratio † |
| `HFR` | High-frequency energy ratio † |
| `SNRF` | Frequency-domain signal-to-noise ratio † |
| `WCS` | Mean absolute high-frequency Haar wavelet coefficient magnitude † |
| `WCE` | Sum of squared high-frequency Haar wavelet coefficients † |
| `WQS` | Fraction of high-frequency Haar wavelet coefficients near zero † |
| `GLCM_CONTRAST` | Gray-level co-occurrence matrix contrast † |
| `GLCM_DISS` | Gray-level co-occurrence matrix dissimilarity † |
| `GLCM_ASM` | Gray-level co-occurrence matrix angular second moment † |
| `GLCM_ENERGY` | Gray-level co-occurrence matrix energy † |
| `GLCM_HOMOGENEITY` | Gray-level co-occurrence matrix homogeneity † |
| `GLCM_CORR` | Gray-level co-occurrence matrix correlation † |
| `FAIL_FRAC` | Count of non-finite metric results across selected slices; not a normalized fraction |

##### Aggregation and Implementation Notes

- **Participant-level aggregation:** Finite per-slice measurements are averaged independently for each participant group. Different measurements may therefore be averaged over different numbers of slices. Measurements with no finite results appear as `NA` in the frontend.

- **Background-dependent fallbacks:** `SNR1`, `SNR2`, `SNR4`, `CNR`, `CJV`, and `FBER` use the foreground mean divided by the foreground standard deviation (`μF / σF`) as a fallback when their background-dependent calculation is unavailable or invalid. A fallback value does not represent the primary calculation described in the table.

- **Foreground variation:** `CVP` currently uses all supplied foreground values rather than a separately sampled foreground patch.

- **Two-dimensional input requirement (†):** The Fourier, wavelet, and GLCM implementations require two-dimensional image input. The current processing loop supplies flattened foreground values, so these measurements return missing values through that pipeline.

- **Contrast per pixel:** `CPP` reshapes flattened foreground values into a single-column array. This does not preserve the original two-dimensional pixel neighborhoods.

- **Peak signal-to-noise ratio:** `PSNR` can fail when foreground and background arrays have incompatible lengths.

- **SNR3 interpretation:** Mean-centering does not change standard deviation, so the current `SNR3` calculation generally returns approximately 1 when defined.

- **Failure count:** `FAIL_FRAC` does not include skipped image reads, segmentation failures, or metric exceptions. It should not be interpreted as a complete processing-failure rate or a scan-level quality score.

Unusual measurements should be reviewed alongside scan thumbnails, masks, acquisition information, and preprocessing history. A numerical outlier or missing measurement alone does not establish that a scan is unusable.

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
  <img width="1220" height="275" alt="Figure-2-table" src="https://github.com/user-attachments/assets/70bbea77-b738-471d-b2b3-575c2256fa0c" />
  <br>
     <em>Figure 2. RadQy results table for 150 BraTS-PEDs training participants. Participant P1 (BraTS-PED-00030-000) is selected for linked review across the charts, UMAP visualization, and image panel.  </em>
</p>

#### Charts

RadQy provides parallel coordinate and bar charts for comparing numeric metadata and quality measurements across participants. Participant selections are linked to the results table, UMAP, and image views.

##### Parallel Coordinates

Each line represents one participant, and each vertical axis represents a numeric metadata field or quality measurement. The position of the line on each axis indicates that participant’s value.

Use this chart to compare measurement profiles, investigate relationships between variables, and identify potential outliers. Participants with similar profiles have overlapping or closely grouped lines. Selected participants are highlighted with darker lines.

<p align="center">
  <img width="1220" height="324" alt="Figure-3-parallel-coordinates" src="https://github.com/user-attachments/assets/10541edd-0b0d-461c-89a7-59fcd82d55fe" />
  <br>
  <em>Figure 3. Parallel coordinate chart showing numeric metadata and quality measurements across 150 BraTS-PEDs participants. The dark highlighted line represents participant P1, selected in Figure 2..</em>
</p>

##### Bar Chart

Click **Switch to BAR** to display the bar chart. Each bar represents one participant’s value for the variable selected under **Measure by**.

Use **Sort by** and the sort-direction control to change the ordering of participants. Selecting a participant highlights the corresponding bar and updates the linked views.

Click **Switch to PCP** to return to the parallel coordinate chart.

<p align="center">
  <img width="1220" height="324" alt="Figure-4-bar-chart" src="https://github.com/user-attachments/assets/56f1e121-4317-4251-86f5-f24428078815" />
  <br>
     <em>Figure 4. Bar chart comparing foreground intensity range (RNG) across 150 BraTS-PEDs participants, sorted by RNG in descending order. The dark highlighted bar represents participant P1.</em>
</p>

#### Images and Masks

Select a participant in the table or a linked chart to inspect their exported slice previews. These previews correspond to the slices retained during processing.

Use the **Image**, **FG Mask**, and **BG Mask** buttons to show or hide the original thumbnails, foreground masks, and background masks. Foreground and background masks are available only when RadQy was run with `--save-fgbg`.

Review the thumbnails alongside the quality measurements to investigate potential artifacts. Inspect the masks to check whether the segmentation separates the intended foreground and background regions.

<p align="center">
  <img width="1195" height="490" alt="Figure-5-images-and-masks" src="https://github.com/user-attachments/assets/babab463-f80f-416e-8957-4fdfb94e8313" />
  <br>
  <em>Figure 5. Sampled T1c slice previews for participant P1 (BraTS-PED-00030-000), showing image thumbnails (im), foreground masks (fg), and background masks (bg). Masks were generated using OtsuHull segmentation and do not represent tumor annotations.</em>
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
  <img width="1230" height="425" alt="Figure-6-UMAP" src="https://github.com/user-attachments/assets/5b825f65-82e6-4520-b021-1ae6a9a368d7" />
  <br>
  <em>Figure 6. Browser-based UMAP visualization of 150 BraTS-PEDs participants. The dark highlighted point represents participant P1. Controls allow adjustment of embedding parameters and exploration of the plot.</em>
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
  <img width="1230" height="718" alt="Figure-7-cohort-finder" src="https://github.com/user-attachments/assets/06e6154c-bd80-4341-849d-5c36820a0880" />
  <br>
  <em>Figure 7. Cohort Finder results for 150 BraTS-PEDs participants using three clusters and an 80% training assignment within each cluster. Auxiliary columns record cluster membership and train/test assignment, with matching colors in the table and UMAP. This run produced clusters of 39, 53, and 58 participants. These exploratory splits are separate from the original BraTS challenge assignments; results may vary between runs.</em>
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
  <img width="599" height="1171" alt="Figure-8-AI-report-and-assistant" src="https://github.com/user-attachments/assets/4e65cf93-80f9-413d-a14e-f3e41d6af74a" />
  <br>
  <em>Figure 8. Excerpt from an AI-assisted quality control report for 150 BraTS-PEDs T1c participants, showing the dataset overview, metric summaries, potential outliers linked to participant records, and the QC Assistant interface for follow-up questions. The figure combines two screenshot regions. Generated interpretations require user review.</em>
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

## Dataset attribution

Images adapted from: Fathi Kazerooni, A., et al. (2025). The Brain Tumor Segmentation in Pediatric Magnetic Resonance Imaging (BraTS-PEDs), Version 1. The Cancer Imaging Archive. https://doi.org/10.7937/DX5C-TJ86. Licensed under CC BY 4.0: https://creativecommons.org/licenses/by/4.0/. Changes: participant and sequence selection, slice sampling, RadQy analysis, thumbnail and mask generation, screenshot cropping, and figure assembly. See the collection page for the full dataset author citation
