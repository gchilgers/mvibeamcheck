## Overview
The open-source Python package `mvibeamcheck` implements previously published methods to calculate beam output and X-ray beam quality deviations from images acquired with the on-board megavoltage imager (MVI) of the Unity 1.5 T MRI-linac (Elekta, Stockholm, Sweden) [1, 2]. The package provides a lightweight, documented, and tested reference implementation of these methods, allowing medical physicists to apply them to their own measurement data.

1.  [Hilgers et al., Phys Imaging Radiat Oncol 2023;**25**:100411](https://doi.org/10.1016/j.phro.2023.100411).
2.  [Hilgers et al., Phys Imaging Radiat Oncol 2026;**37**:100930](https://doi.org/10.1016/j.phro.2026.100930).

## Disclaimer
This software is intended for research purposes only. It has not been validated for clinical use and is not intended to support clinical decision-making. The software is provided as is, without warranty.

## Quick start
Install `mvibeamcheck` from GitHub:
```text
python -m pip install git+https://github.com/gchilgers/mvibeamcheck.git@v1.0.0
```
A complete working example is provided in `src/mvibeamcheck/examples/basic_usage.py`.

## Configuration
The configuration file contains calculation parameters specific to an individual Unity MRI-linac. Users should create their own configuration file based on `src/mvibeamcheck/config/example.toml`, as indicated in `src/mvibeamcheck/examples/basic_usage.py`.

**Note:**  
*The file `example.toml` should not be modified as it is used by the test suite.*

## Methodology

### ROI placement
The fractional pixel values of the vendor-reported beam center and the calculated ROI offsets are rounded to the nearest integer, resulting in ROI centers defined on the image pixel grid. Consequently, the discretized beam center may differ from the vendor-reported beam center by up to 0.5 pixel (~0.1 mm at isocenter) along each axis in the worst case. For off-axis ROIs, the independent rounding of both the beam center and the ROI offset may result in a displacement of up to 1 pixel (~0.2 mm at isocenter) along each axis relative to the corresponding continuous position. ROI sizes are defined directly in integer pixels and therefore do not introduce additional discretization uncertainty. In practice, the impact on the measured signal is expected to be small because the analysis ROIs are substantially larger than a single pixel.

**Note:**   
*For clarity, pixel coordinates in this section are presented as `(column, row)`.* 

The machine geometry file of the individual Unity MRI-linac contains the vendor-reported beam center, expressed in subpixel image coordinates using a 1-based indexing system. These coordinates should be copied unchanged to the configuration file. For example:
```text
mean_isocenter_pixel = [512.837, 650.785]
```
The vendor uses 1-based indexing, with the first pixel defined as (1, 1), whereas the image array obtained from the exported DICOM-RT Image object uses 0-based indexing, with the first pixel at (0, 0). During processing, the coordinates are therefore converted from 1-based to 0-based indexing:
```text
(512.837, 650.785) → (511.837, 649.785)
```
Then, the converted beam center coordinates are rounded to the nearest image pixel:
```text
(511.837, 649.785) → (512, 650)
```
Off-axis ROI centers are defined as fixed physical distances from the beam center. These distances are converted to pixel offsets and discretized independently. For example, if the calculated ROI center offset is 249.996 pixels to the right and 111.109 pixels upward from the beam center, the corresponding integer pixel offset becomes
```text
(249.996, -111.109) → (250, -111)
```
Combining this offset with the discretized beam center yields:
```text
(512 + 250, 650 - 111) = (762, 539)
```
### Response calculation
For each ROI, the response is calculated as the arithmetic mean of the individual pixel responses. No subpixel weighting or interpolation is performed, and each pixel contributes equally to the average. The resulting ROI responses are used to calculate beam output and X-ray beam-quality deviations as published in the original studies. 

## Test suite

The test suite (`src/mvibeamcheck/tests/`) combines unit and integration tests to verify configuration parsing, formula implementations, end-to-end processing, and ROI geometry. It requires `pytest`, which is not included among the package's runtime dependencies. Install it using:

```powershell
python -m pip install pytest
```

Run the tests from the repository root:

```powershell
python -m pytest
```

### Configuration parsing

The configuration parsing test verifies that `src/mvibeamcheck/config/example.toml` can be successfully parsed into a `BeamCheckConfig` object.

### Formula implementations

The formula implementations for calculating the output deviation, flatness, and beam quality deviation are verified against their mathematical definitions.

### Flatness ROI geometry

Flatness ROI geometry tests use a synthetic DICOM-RT Image object with a dedicated test pattern (`src/mvibeamcheck/tests/data/rtimg_test_pattern.dcm`) to verify the placement and dimensions of the central and off-axis flatness ROIs.

### End-to-end pipeline

Pipeline tests process a representative DICOM-RT Image object (`src/mvibeamcheck/tests/data/rtimg_example_anon.dcm`)
using the example configuration and compare the computed results against known
reference values.

