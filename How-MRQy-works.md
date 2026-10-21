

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

RadQy processes the selected slices to extract metadata, generate thumbnails, separate foreground and background regions, and compute image quality measurements.

#### Slice Selection

By default, RadQy processes all slices. Users can restrict processing to a central portion of each participant group using `--middle-percent` and subsample the retained slices using `--num-samples`.

For example, `--middle-percent 50 --num-samples 2` processes every other slice within the middle half of each participant group.

#### Foreground and Background Segmentation

RadQy generates foreground and background masks for each selected slice. These masks identify the pixel regions used to calculate quality measurements.

Three segmentation methods are available through `--segmenter`:

- **`otsuhull`:** The default method, using Otsu-based thresholding and convex-hull processing.
- **`adaptiveborder`:** An alternative method using border-based background estimation and morphological processing.
- **`unet`:** A trained U-Net model for foreground segmentation. This method requires the checkpoint at `backend/seg/mri/models/unet.pt` and runs on the CPU.

Masks are computed during quality assessment regardless of whether they are exported. Include `--save-fgbg` to save foreground and background masks as PNG files for visual inspection.

#### Information Extraction

RadQy extracts two main categories of information:

- **Metadata:** Available acquisition and image information, such as manufacturer, image dimensions, pixel spacing, and slice thickness. DICOM metadata fields are configured through `backend/config/mri-tags.yaml` or `backend/config/ct-tags.yaml`, selected using `--scantype`. For NIfTI inputs, geometry is read from the image header and additional metadata may be supplied through a matching JSON sidecar. Metadata fields unavailable across the selected input are omitted from the output.

- **Quality measurements:** Measurements describing image intensity distributions, variation, contrast, signal-to-noise characteristics, and other quality-related properties. Measurements are computed per slice, and finite results are averaged independently for each participant group. A measurement without any finite results is left missing.

CT mode selects the CT metadata configuration but currently uses the same quality-metric registry and segmentation implementations as MRI mode.

#### Output

Results are written to `frontend/Data/<dataset_name>/`, where `<dataset_name>` is the input directory’s name.

The output contains:

- **`results.tsv`:** Processing settings, participant identifiers, selected slice counts (`NSL`), available metadata, aggregated quality measurements, and thumbnail filenames.
- **PNG thumbnails:** Preview images of the selected slices, organized into participant folders.
- **Optional masks:** Foreground and background PNG files in participant-level `foreground` and `background` subfolders when `--save-fgbg` is enabled.

`NSL` records the number of selected slices; it does not necessarily equal the number of successfully measured slices. The `FAIL_FRAC` field currently records a count of non-finite metric results rather than a normalized fraction, and does not include every type of processing failure.