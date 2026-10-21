# Table of Contents
- [Introduction](#Introduction)
- [Properties](#Properties)
- [Format and Usage](#Format-and-Usage)
- [How RadQy works](https://github.com/viswanath-lab/RadQy/wiki/How-MRQy-works)
- [Usage example: RadQy for quality assessment of TCIA data](https://github.com/viswanath-lab/RadQy/wiki/Quality-Assessment-using-MRQy:-An-Example)
- [Troubleshooting](#Troubleshooting)

## Introduction
A key aspect to using MR imaging scans obtained from different institutions or scanners for reliable model development and optimization of computational imaging tools is to curate datasets with minimal to no artifacts; to ensure that inherent image quality issues do not impact model performance. Evaluating variations and relative image quality between cohorts could provide critical insights for determining whether a machine learning model or image analysis algorithm that was developed on one cohort will perform reproducibly on a different cohort. 

RadQy is an open-source quality assurance and evaluation platform for MRI and CT imaging datasets. It extracts imaging metadata, computes image quality metrics, and generates thumbnails for visual review. An interactive browser interface supports exploration of quality variations, potential artifacts, and batch effects across imaging cohorts.

RadQy accepts DICOM and scalar 2D or 3D NIfTI images (`.nii` and `.nii.gz`), with optional JSON sidecars for additional NIfTI metadata. It can be used as a pre-analytical quality assessment step before radiomics, image analysis, and machine learning.

[![RadQy](https://yt-embed.herokuapp.com/embed?v=SwQqt2iJAPw)](https://www.youtube.com/watch?v=SwQqt2iJAPw "RadQy")

## Properties
RadQy combines a Python processing backend with an interactive HTML/JavaScript frontend. The backend extracts metadata, selects slices for analysis, separates foreground and background regions, computes quality measurements, and exports results and preview images.

Users can choose among OtsuHull, AdaptiveBorder, and U-Net segmentation methods. Processing can include all slices or a sampled portion of each participant group, with optional export of foreground and background masks.

The frontend provides a sortable results table, parallel coordinate plots, bar charts, browser-based UMAP visualization, and linked image review. Users can add annotations, import external metadata, filter participants, export tables, and explore cohort groupings through Cohort Finder.

Optional AI-assisted reporting allows users to generate dataset summaries and ask questions about the loaded results. This feature requires an OpenAI API key and internet access; table-derived dataset context is sent to OpenAI.

RadQy supports investigation of relative quality differences and potential batch effects. Its measurements and visualizations should be interpreted alongside scan images and acquisition metadata.

## Format and Usage
After completing the [installation instructions in the README](https://github.com/viswanath-lab/RadQy#installation), run RadQy on your dataset: 
```
python backend/radqy.py --inputdir "PATH_TO_DATASET" --scantype mri
```
Running this command performs the following steps:

* Reads supported imaging files and extracts available metadata.
* Selects slices according to the processing settings. By default, all slices are included.
* Computes foreground and background masks and image quality measurements for the selected slices.
* Generates PNG thumbnails for the selected slices. Foreground and background masks are also exported when `--save-fgbg` is specified.
* Saves participant-level metadata, selected slice counts, aggregated quality measurements, and thumbnail filenames in `results.tsv`.

Outputs are stored in `frontend/Data/<dataset_name>/`, where `<dataset_name>` is the input directory’s name.

The results can be read into data analysis tools such as MATLAB or R. To explore them in the RadQy interface, open `frontend/index.html`, click **View Results**, and select the generated `results.tsv`. Keep the associated participant image folders in place so thumbnails and masks remain accessible.

The interface supports several approaches to quality review:

* **Table review:** Sort columns to examine numeric trends and potential outliers. Add annotations, select participants using custom conditions, and remove selected participants from the current review.
* **Linked selections:** Selecting participants highlights their corresponding entries across the table, charts, and UMAP visualization and displays their thumbnails.
* **Charts:** Use parallel coordinate and bar charts to compare measurements across participants and investigate relationships between variables.
* **UMAP:** Explore similarities and differences across the cohort using a two-dimensional embedding computed in the browser. Coloring participants by available metadata can help investigate potential site- or scanner-associated patterns. UMAP coordinates are not written to the backend `results.tsv`.
* **Cohort Finder:** Cluster participants using their UMAP coordinates and optionally assign train/test labels within each cluster.
* **Export:** Copy or save table results to retain annotations and review changes.

Detailed descriptions of these features are provided in [[How RadQy works](https://github.com/viswanath-lab/RadQy/wiki/How-MRQy-works)](https://github.com/viswanath-lab/RadQy/wiki/How-MRQy-works).


## Troubleshooting

### Thumbnails or Masks Are Not Displayed

If the results table loads but images do not appear, check the output folder structure and image paths.

#### 1. Check the Output Folder

Keep the complete dataset output under:

```text
frontend/Data/<dataset_name>/
```

This folder should contain `results.tsv` and the participant folders containing PNG thumbnails. If masks were exported, each participant folder should also contain `foreground` and `background` subfolders.

Loading `results.tsv` does not upload the associated images. Keep these folders together and accessible to the frontend.

#### 2. Select a Participant

Select a participant in the table or a linked chart to display their thumbnails. Check that the **Image** panel is enabled.

#### 3. Check the Output Path

If the dataset has been moved:

1. Open `results.tsv` in a text editor.
2. Locate the `#outdir:` line.
3. Check that it points to the dataset output directory.
4. Correct the path if necessary, save the file, and reload it in the frontend.

The frontend also looks for images under `frontend/Data/<dataset_name>/`. Preserve the dataset and participant folder names so they match the loaded results.

#### 4. Check Mask Availability

Foreground and background masks are saved only when RadQy is run with `--save-fgbg`:

```bash
python backend/radqy.py --inputdir "PATH_TO_DATASET" --scantype mri --save-fgbg
```

After processing, load the updated `results.tsv`, select a participant, and enable **FG Mask** or **BG Mask**.

#### 5. Check Browser Access

If the files exist but images still do not load, check the browser’s developer console for missing-file or blocked-access messages. Browser restrictions may prevent a page from accessing local files.

The current frontend resolves image paths through `frontend/scripts/image.js`. Instructions referring to `UserInterface/scripts/data_load.js` or a `DATA_PATH` variable apply to an older version and are no longer applicable.