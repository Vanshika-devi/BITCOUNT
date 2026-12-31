# BIOCOUNT
### Microbial Colony Detection, Enumeration and Reliability-Aware Image Analysis

BIOCOUNT is a computer vision research prototype for detecting and enumerating microbial colonies in Petri dish images. It explores full-image and tiled object-detection pipelines, counting evaluation, density-stratified analysis, and error localization.

> **Status:** Research prototype — active development. Not clinically validated or intended for diagnostic use.

## Implemented Work

- Dataset exploration and preparation.
- YOLO11n full-image detection baseline.
- YOLO11n tiled detection baseline.
- Tile-coordinate reconstruction and global non-maximum suppression (NMS).
- Detection matching and image-level counting evaluation.
- Density-stratified performance analysis.
- Per-image error analysis and TP/FP/FN localization.
- Training, evaluation, and visualization reports.

## Dataset

Experiments use the ADBC microbial colony image dataset.

- 369 original images.
- Approximately 56,862 annotated colony instances.
- 24 original annotation categories consolidated into one detection class.
- Dataset split: 258 training, 55 validation, and 56 test images.

The dataset is not included in this repository. Obtain it from its original source and follow its license and attribution requirements.

[ADBC dataset — Figshare](https://doi.org/10.6084/m9.figshare.22022540.v3)

The single-class setup does not perform microbial species identification.

## Current Experiments

### Model 1 — Full-Image Baseline

- Architecture: YOLO11n
- Input size: 1280
- Training: 100 epochs

**Held-out test results (56 images):**

| Metric | Result |
|---|---:|
| Precision | 0.9355 |
| Recall | 0.9277 |
| F1-score | 0.9316 |
| Count MAE | 4.500 |
| Count RMSE | 8.621 |
| Count bias | -1.286 |

Evaluation configuration: confidence 0.29, NMS IoU 0.45, matching IoU 0.50.

### Model 2 — Tiled Detection

- Architecture: YOLO11n
- Tile size: 768 × 768
- Training: 100 epochs
- Tile overlap: 20%
- Coordinate reconstruction and global NMS

**Reconstructed validation results (55 images):**

| Metric | Result |
|---|---:|
| Precision | 0.8902 |
| Recall | 0.8901 |
| F1-score | 0.8901 |
| Count MAE | 7.473 |
| Count RMSE | 13.960 |
| Count bias | -0.018 |

Evaluation configuration: confidence 0.17, NMS IoU 0.25, matching IoU 0.50.

### Evaluation Notes

Metrics include precision, recall, F1-score, mean absolute error (MAE), root mean squared error (RMSE), count bias, and density-stratified performance.

**Important:** Model 1's counting metrics are from its held-out test set, while Model 2's reconstructed metrics are from validation images. They use different evaluation splits and inference configurations, so this is not a controlled head-to-head comparison. Model 1 is currently the stronger reported counting baseline; Model 2 remains experimental.

A high-density validation example had 463 annotated colonies, 371 true positives, 22 false positives, and 92 false negatives. Recall was 80.1%, with an undercount of 70 colonies.

## Repository Structure

```text
BIOCOUNT/
├── dataset/
│   └── processed/
├── notebooks/
│   ├── 01_dataset_eda.ipynb
│   ├── 02_colony_analysis.ipynb
│   ├── 03_dataset_preparation.ipynb
│   ├── BIOCOUNT_Model_Training.ipynb
│   └── BIOCOUNT_Model_2_Tiled_Training.ipynb
├── reports/
│   ├── model1/
│   └── model2/
├── docs/
│   ├── methodology.md
│   ├── model_comparison.md
│   └── limitations.md
├── requirements.txt
├── .gitignore
└── README.md
