# BIOCOUNT Methodology

## Experimental approaches

### Model 1: Full-image detection
A YOLO11n detector is trained on original Petri dish images resized to 1280 pixels.

### Model 2: Tiled detection
Original images are divided into overlapping 768 x 768 tiles.
Tile-level predictions are mapped back to original-image coordinates.
Global non-maximum suppression is applied to merge duplicate detections.

## Evaluation

Detection evaluation uses one-to-one bounding-box matching at IoU 0.50.

Counting evaluation includes MAE, RMSE and count bias.

Density groups are exploratory project-defined categories:
- Low: 50 or fewer colonies
- Medium: 51–200 colonies
- High: more than 200 colonies

These categories are not biological standards.

## Validation discipline

Threshold selection is performed using validation data.
Test results must remain separate from model selection and tuning.
