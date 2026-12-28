# RS Posterior Maxillary Prediction Tool

**Version 5.0.0. For research use only. Not intended for clinical decision-making.**

A browser-based research tool for predicting posterior maxillary dimensions from incomplete intraoral scans in infants with Robin sequence using machine learning.

**Open the tool:** https://toly-huangyang.github.io/RS-Prediction-Tool/

## What it does

- **From coordinates:** converts 3D landmark coordinates exported from OnyxCeph3™ into maxillary measurements.
- **From measurements:** predicts four posterior maxillary dimensions (TL_T2, SL_P, GP1_GP2 and P_GP1), each with 90% and 95% prediction intervals.

## How to use

1. Open the tool in a current browser (Chrome 103, Firefox 113, Safari 16.4 or later). No installation is needed.
2. In **From coordinates**, paste or type the landmark coordinates, or open a file.
3. Click **Predict selected**, then enter the corrected age and scan status.
4. Review the predictions and download the results if needed.

Measurements can also be entered directly in **From measurements**.

For Excel files with multiple worksheets, only the first worksheet is read. Please ensure that it contains the intended data.

## Limitations

- The models have not been validated on incomplete scans. Predictions are for reference only.
- Predictions for values outside the training range are shown with a warning; their accuracy is unknown.

## Privacy

All calculations are performed locally in your browser. The tool does not upload or retain patient data. Please use de-identified data only.

This website is hosted on GitHub Pages. GitHub logs visitor IP addresses for security purposes.

**Please do not post patient data in this repository, including in Issues.**

## Reference

Predicting Posterior Maxillary Dimensions from Incomplete Intraoral Scans in Robin Sequence Using Machine Learning. *Manuscript under review.*

## Figure source

The orientation and landmark figures are from Aretxabaleta M, et al. Digit Dent J 2026;3:100043. https://doi.org/10.1016/j.ddj.2025.100043 (CC BY-NC-ND 4.0).
