# Deep Learning 

**Author:** Sruthy Ramesh

This repository contains my research reports and/or notebooks submitted for:
- Assignment 1 (White Blood Cell Multi-Task Classification)
- Assignment 2 (Visual Entailment)

Datasets are **not** included due to distribution restrictions.

---

## Repository Contents

- `White Blood Cell Classification.pdf`  
  *Report for the WBC multi-task classification model.*

- `Visual Entailment.pdf`  
  *Report for the Visual Entailment task.*
---

## Assignment 1 White Blood Cell Classification

**Task Summary**
- Predict **four** outputs from a single microscopic cell image:
  1. WBC Class Label
  2. Cell Shape
  3. Nucleus Shape
  4. Cytoplasm Vacuole (Yes/No)

**Key Observations**
- Moderate class imbalance (e.g., Neutrophil > Lymphocyte).
- Long-tail behavior in nucleus shapes.
- Very skewed vacuole distribution.

**Techniques Used**
- Stratified 70/15/15 split.
- Class weighting.
- Macro evaluation metrics.
- Light augmentations (brightness/contrast).

**Why a Multi-Task Model?**
- All targets share visual signals.
- Reduced overfitting.
- Higher parameter efficiency.
- Simplified deployment (one backbone).

---

## Assignment 2  Visual Entailment

**Goal**
- Predict whether an image *entails* or *contradicts* a short hypothesis sentence.

**Dataset Characteristics**
- ~39k samples (paired image + text).
- Labels are nearly perfectly balanced.
- Images may appear multiple times with different hypotheses.

**Split Strategy**
- Group-stratified split on `Image_ID`:
  - Prevents leakage (same image in train + test).
  - Maintains balance.

**Metrics Reported**
- Macro-F1
- Accuracy
- ROC-AUC
- Confusion Matrix
- Calibration (Brier Loss)

---

## Why No Data Is Included

The datasets provided in this course are:
- restricted to enrolled students only,
- not licensed for redistribution,
- subject to educational usage policies.

Therefore this repository excludes:
- CSV label files,
- microscope images (`Hematoxylin/`),
- visual entailment image directory (`A2_Images/`).

Only methodology and results are shared.

---

## Reproducibility Notes

To reproduce experiments, you must:
1. Obtain the dataset from the official RMIT portal (Canvas).
2. Place files using the required folder structure:
   - `Hematoxylin/`
   - `A2_Images/`
   - `dev_data_2025.csv`
   - `future_data_2025.csv`
3. Install dependencies (see below).
4. Run the notebooks in GPU mode (recommended).

**Hardware Used**
- GPU execution (SageMaker)

**Framework Versions Observed**
- `TensorFlow 2.16.2–2.19.1`
- `Keras 3.6.0`
- `Python 3.10`

---

## Dependencies

Minimal environment (pip):
- tensorflow[and-cuda]==2.19.1
- keras==3.6.0
- numpy
- pandas
- scikit-learn
- matplotlib
- seaborn
- pillow
- keras_hub

## Results (High-Level Summary)

*Assignment 1*
- Strong performance on majority classes.
- Tail classes handled via class weights + stratified validation.

*Assignment 2*
- Stable macro metrics due to group-stratification.
- Balanced dataset allows clean F1 interpretation.

(See PDF reports for detailed tables.)

---

## Academic Integrity

This repository is provided **only** for:
- portfolio reference,
- demonstration of model approach,
- future self-revision.

It must **not** be reused by other students.

---

## License

- All model code, analysis, experimentation, and report writing were produced by me.

---

## Author

**Sruthy R (s3988110)**  

