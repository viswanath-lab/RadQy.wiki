This tutorial demonstrates how to use RadQy to review a reproducible subset of pediatric brain MRI scans from [BraTS-PEDs](https://www.cancerimagingarchive.net/collection/brats-peds/). It covers input preparation, quality measurement extraction, visual review, UMAP exploration, and optional Cohort Finder and AI-assisted reporting.

This example was run on 25 contrast-enhanced T1 scans from TCIA BraTS-PEDs Version 1. RadQy generated 975 sampled-slice thumbnails and 975 masks of each type. The instructions and figures below describe that run.

## Dataset Description

The TCIA BraTS-PEDs Version 1 release includes downloadable training and validation images for 348 participants in NIfTI format. The complete imaging download is approximately 32.7 GB and is distributed under CC BY 4.0. The hidden test images are not part of this download.

The images include native T1 (`t1n`), contrast-enhanced T1 (`t1c`), T2 (`t2w`), and FLAIR (`t2f`) sequences. Training cases also include tumor segmentation labels (`seg`). This tutorial uses only the contrast-enhanced T1 scan from each of 25 training participants.

The selected participants are the first 25 training IDs in alphabetical order in TCIA's BraTS-PEDs metadata file. This is a demonstration subset, not a representative sample or a model-training recommendation. The exact IDs are listed below.

These are processed research images. TCIA describes defacing, co-registration, and intensity normalization; the images are generally not skull-stripped. TCIA specifically notes that selected participant `BraTS-PED-00024-000` has skull-stripped images. Keep this documented exception in mind when reviewing masks and measurements.

## Downloading the Data

1. Open the [BraTS-PEDs collection page](https://www.cancerimagingarchive.net/collection/brats-peds/).
2. Under **Data Access**, choose **Images (Training and Validation)**. The official download opens an IBM Aspera public package.
3. Follow the site's instructions to install and launch the IBM Aspera client. An Aspera installation is required for this transfer route.
4. Open `BraTS-PEDs-v1/Training` and download the 25 participant folders listed below, or download the full training set if preferred.
5. Keep a copy of the dataset citation and license. The optional [challenge metadata file](https://www.cancerimagingarchive.net/wp-content/uploads/BraTS-PEDs_metadata.tsv) identifies the training/validation/test assignments.

## Selecting the Tutorial Input

Create a new folder named `BraTS_PEDs_T1c_N25`. For each selected participant, copy only the file ending in `-t1c.nii.gz` into a participant-specific folder. Do not include `-seg.nii.gz` tumor labels or the other sequences in this input directory.

```text
BraTS_PEDs_T1c_N25/
  BraTS-PED-00001-000/
    BraTS-PED-00001-000-t1c.nii.gz
  BraTS-PED-00002-000/
    BraTS-PED-00002-000-t1c.nii.gz
  ...
```

Download [prepare_tutorial.py](https://github.com/viswanath-lab/RadQy/blob/master/docs/prepare_tutorial.py) and [selected-participants.txt](https://github.com/viswanath-lab/RadQy/blob/master/docs/selected-participants.txt). On each file page, use **Download raw file** to save it.

Keep both files in the same folder. Open a terminal in that folder, activate your RadQy environment, and run:

```bash
python prepare_tutorial.py "PATH_TO_DOWNLOADED_BRATS_PEDS" "PATH_TO/BraTS_PEDs_T1c_N25"
```

The JSON sidecar gives RadQy the participant ID; it does not restore missing scanner metadata. Without a sidecar, RadQy uses the NIfTI filename as the fallback patient ID.

### Selected Participants

```text
BraTS-PED-00001-000
BraTS-PED-00002-000
BraTS-PED-00003-000
BraTS-PED-00004-000
BraTS-PED-00005-000
BraTS-PED-00006-000
BraTS-PED-00008-000
BraTS-PED-00009-000
BraTS-PED-00010-000
BraTS-PED-00013-000
BraTS-PED-00014-000
BraTS-PED-00015-000
BraTS-PED-00016-000
BraTS-PED-00017-000
BraTS-PED-00018-000
BraTS-PED-00019-000
BraTS-PED-00020-000
BraTS-PED-00021-000
BraTS-PED-00022-000
BraTS-PED-00024-000
BraTS-PED-00025-000
BraTS-PED-00026-000
BraTS-PED-00027-000
BraTS-PED-00028-000
BraTS-PED-00029-000
```

## Running RadQy

Follow the [README installation instructions](https://github.com/viswanath-lab/RadQy#installation). From the RadQy repository root, run:

```bash
python backend/radqy.py --inputdir "PATH_TO/BraTS_PEDs_T1c_N25" --scantype mri --segmenter otsuhull --middle-percent 50 --num-samples 2 --save-fgbg
```

This selects the middle 50 percent of slices, samples every second selected slice, and exports foreground/background masks. The reduced selection keeps the tutorial run manageable. These settings are part of the example and must be kept consistent when reproducing its results.

RadQy writes the output to:

```text
frontend/Data/BraTS_PEDs_T1c_N25/
```

This includes `results.tsv`, participant thumbnails, and foreground/background mask images. RadQy's masks are image foreground/background masks; they are not tumor segmentations and do not use the supplied BraTS tumor labels.

## Opening the Frontend

From the repository root, start a local server:

```bash
python -m http.server 8000
```

Open `http://localhost:8000/frontend/index.html` and use the results-file loading control to select `frontend/Data/BraTS_PEDs_T1c_N25/results.tsv`. Keep the output folders in place so thumbnails and masks remain available to the interface.

## Verified Output

The example completed with 25 participant rows and 39 selected slices per participant, for a total of 975 selected slices. RadQy generated 975 thumbnails, 975 foreground masks, and 975 background masks. Runtime on the example computer was approximately 1 minute 10 seconds; runtime on other systems will vary. All input volumes were 240 x 240 x 155 voxels with 1 mm voxel spacing.

## Reviewing the Results

1. Inspect the table and confirm the expected participant count. NIfTI geometry fields may be available even when scanner manufacturer, field strength, TR, or TE are missing.
2. Use the parallel coordinate chart to explore variation across numeric fields.
3. Switch to the bar chart to compare one measurement across participants. Select an unusual value and inspect its linked record.
4. Review the participant's thumbnails and exported foreground/background masks. Check whether an unusual measurement is associated with anatomy, intensity scale, preprocessing, or segmentation behavior before treating it as an artifact.
5. Compare the documented skull-stripped case with other participants as an example of preprocessing differences. Do not assume it will necessarily be a numerical outlier.

Some measurements can be missing because of the current metric implementations; consult the measurement reference on [How RadQy Works](https://github.com/viswanath-lab/RadQy/wiki/How-RadQy-works). Missing values do not automatically mean an image is unusable.

### Findings From This Run

The following examples illustrate why measurements should be interpreted together with the images:

| Participant | BraTS ID | Observation |
| --- | --- | --- |
| P20 | BraTS-PED-00024-000 | TCIA documents this case as skull-stripped. The thumbnails visibly differ from P1, which retains surrounding head anatomy. Its mean SNR4 was approximately 17,094.8; this large ratio should be considered in the context of the altered background and masking. |
| P14 | BraTS-PED-00017-000 | Had the largest intensity range (RNG, approximately 7,879.4) and foreground mean intensity (approximately 2,328.8) in this subset. This warrants inspection of intensity scale and the images; it does not establish a specific artifact. |
| P24 | BraTS-PED-00028-000 | Had the largest CJV (approximately 0.719) in this subset. Select the case to review the images and segmentation before interpreting this difference. |

PSNR and the Fourier, wavelet, and GLCM measurements were `NA` for all 25 participants in this run. This is consistent with the current implementation limitations documented in the measurement reference. Do not describe these missing results as evidence that all scans failed quality control. `FAIL_FRAC` is also subject to the implementation notes in that reference and should not be interpreted as a validated scan-level failure probability.

## UMAP and Cohort Finder

UMAP is generated in the browser from available numeric columns. Use it to explore participant similarities, then review the underlying measurements and images. A visual cluster alone does not establish a scanner effect, an artifact, or a clinical subgroup.

Optionally run Cohort Finder with three clusters and an 80 percent training assignment within each cluster. Inspect its auxiliary columns and matching visualization colors. These exploratory assignments are separate from the original BraTS challenge split. Small clusters and random assignment can affect the resulting train/test counts. In the captured run, cluster sizes were 7, 9, and 9. The UMAP layout, cluster memberships, and split assignments may differ between runs.

## Optional AI Report and QC Assistant

Use the Report feature to connect an OpenAI API key, generate a report, and ask follow-up questions in the QC Assistant. API usage is separately billed. RadQy sends table-derived context to the API provider; review the applicable data-use and institutional requirements before using it.

Check generated summaries and outlier claims against the actual results. Generated text may make incorrect statements about analyses or suggest features that are not available. The report supports review and does not replace inspection of the images and masks.

## Example Figures

<p align="center">
  <img width="1245" height="687" alt="Figure-1-linked-table-chart" src="https://github.com/user-attachments/assets/8d795ff7-ae8e-42ab-90b7-6b81bd7e2fc9" />
  <br>
  <em>Figure 1. Linked table and parallel-coordinate views for the 25-participant BraTS-PEDs subset. Participant P20 (BraTS-PED-00024-000) is selected and highlighted in dark blue. The panels combine two screenshots of the same participant; the table was captured before the optional Cohort Finder step.</em>
</p>

<p align="center">
  <img width="1195" height="696" alt="Figure-2-images-and-masks" src="https://github.com/user-attachments/assets/706f6463-0f08-41a1-8f04-58f832d6aa4d" />
  <br>
  <em>Figure 2. Sampled T1c thumbnails (im), foreground masks (fg), and background masks (bg) for P20 (top) and P1 (bottom). TCIA identifies P20 as skull-stripped. The comparison illustrates preprocessing differences between participants, not a before/after pair. Masks are RadQy foreground/background masks, not tumor annotations.</em>
</p>

<p align="center">
  <img width="1220" height="324" alt="Figure-3-bar-chart" src="https://github.com/user-attachments/assets/ebbd45e6-4a89-4d69-a31b-376dea60cb1e" />
  <br>
  <em>Figure 3. Intensity range (RNG) across the 25 participants, sorted in descending order. P14 has the largest value; P20 remains selected in dark blue. Differences in intensity range require review of the images and intensity scale.</em>
</p>

<p align="center">
  <img width="1230" height="866" alt="Figure-4-UMAP-and-cohorts" src="https://github.com/user-attachments/assets/83b5b834-7cc9-4406-8d65-47535dab7a48" />
  <br>
  <em>Figure 4. UMAP for the 25-participant subset before (top) and after (bottom) optional Cohort Finder clustering. Three clusters contain 7, 9, and 9 participants in this run. Colors represent exploratory cluster membership; results do not establish scanner or clinical subgroups.</em>
</p>

## Dataset Citation

Fathi Kazerooni, A., et al. (2025). *The Brain Tumor Segmentation in Pediatric Magnetic Resonance Imaging (BraTS-PEDs)* (Version 1) [Data set]. The Cancer Imaging Archive. https://doi.org/10.7937/DX5C-TJ86

Consult the collection page for the full required author citation, publication references, and CC BY 4.0 license details.
