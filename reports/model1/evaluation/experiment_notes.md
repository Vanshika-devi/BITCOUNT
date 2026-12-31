# BIOCOUNT — Model 1 Experiment Record

## 1. Experiment identity

- Model: BIOCOUNT Model 1
- Architecture: YOLO11n
- Experiment type: Full-image object detection baseline
- Status: Training and held-out test evaluation completed

## 2. Objective

Establish a reproducible baseline for microbial colony detection
and image-level colony enumeration.

The model detects one class: colony.

## 3. Dataset

- Total images: 369
- Total annotations: 56,862
- Training: 258 images
- Validation: 55 images
- Test: 56 images
- Split: image-level stratified by density
- Random seed: 42
- No image overlap between splits.

Density groups were exploratory dataset groupings:
low <= 50, medium 51–200, high > 200 annotations per image.
These are not biological standards.

The dataset has not been verified as independent by plate or
acquisition session. Therefore, generalization to unseen plates
or laboratories has not been established.

## 4. Training

- Architecture: YOLO11n
- Initial weights: yolo11n.pt
- Epochs: 100
- Image size: 1280
- Batch size: 2
- Optimizer: AdamW (Ultralytics auto selection)
- GPU: NVIDIA Tesla T4
- Training duration: approximately 1.012 hours
- Best and last checkpoints saved.
- Training results CSV and epoch checkpoints saved.

## 5. Validation experiments

Experiments included:

- Confidence threshold sweeps.
- NMS IoU comparison.
- Count MAE and RMSE analysis.
- Precision, recall and F1 evaluation.
- One-to-one matching at IoU 0.50.
- Detection error decomposition.
- Confidence sensitivity on difficult images.
- Detection stability across confidence thresholds.
- Object-size and density subgroup analysis.
- Basic image-quality feature correlation analysis.

Selected inference configuration:

- Confidence: 0.29
- NMS IoU: 0.45
- Image size: 1280
- Maximum detections: 1000

The confidence threshold was selected using validation data,
not the test set.

## 6. Held-out test results

- Test images: 56
- Ground-truth colonies: 8,618
- Predicted colonies: 8,546
- True positives: 7,995
- False positives: 551
- False negatives: 623
- Precision: 93.55%
- Recall: 92.77%
- F1: 93.16%
- Count MAE: 4.50 colonies/image
- Count RMSE: 8.621 colonies/image
- Mean signed count error: -1.286 colonies/image

Matching used one-to-one threshold-aware Hungarian assignment
with IoU >= 0.50.

## 7. Interpretation

The held-out test results are reasonably close to validation
performance. This supports using Model 1 as a baseline for
subsequent controlled experiments.

The count MAE represents the average absolute difference between
predicted and annotated colony counts per image.

Detection F1 and count MAE measure different properties.
Neither alone establishes that an image is suitable for
automated reporting.

## 8. Known limitations

- Evaluation uses an image-level split, not a verified
  plate/session-level independent split.
- The single colony class does not identify biological species.
- Confidence scores have not been calibrated as probabilities.
- The selected threshold is dataset-specific.
- Small or faint colonies and difficult images require
  further investigation.
- No external laboratory dataset has been evaluated.
- Reliability states and human-review workflow are not yet
  validated.

## 9. Artifacts

- test_metrics.csv
- test_metrics.json
- test_per_image.csv
- model_1_config.json
- experiment_notes.md

Checkpoint directory:
BITCOUNT/training_runs/full_image_baseline/weights/

## 10. Next development stage

Model 1 is the frozen reference baseline.

Model 2 should address measurable weaknesses found in Model 1.
Any changes must be compared against this baseline using
controlled experiments.

The held-out test set must not be used for iterative tuning.
