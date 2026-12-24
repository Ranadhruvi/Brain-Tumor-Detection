# Brain Tumor Detection Project

## Weekly Progress Tracker

| Week | Work Completed | Status |
|---|---|---|
| Week 01 | MRI Dataset Inventory, Patient Matching, Tumor Mask Validation and Dataset Audit | Completed |
| Week 02 | Patient-wise Data Splitting, MRI Resizing, Intensity Normalization, Data Augmentation and Preprocessing Verification | Completed |

## Project Documentation

Each week's folder contains its Jupyter Notebook, code, results and relevant documentation.

### Week 01: MRI Dataset Audit
- MRI scan and tumor mask inventory.
- Patient ID matching and validation.
- MRI and mask alignment verification.
- Dataset audit and usable patient identification.
- Identified 484 usable MRI-mask pairs.

### Week 02: MRI Preprocessing
- Patient-wise training, validation and testing split.
- Training: 339 patients.
- Validation: 73 patients.
- Testing: 72 patients.
- MRI resizing to 128 × 128 × 83.
- Tumor mask resizing using nearest-neighbor interpolation.
- Training-based intensity normalization.
- Random data augmentation.
- Before-and-after MRI and mask visualization.
- Verified all 484 patients successfully with zero failures.
- Confirmed no duplicate patients or overlap between dataset splits.

## Technologies
- Python
- Jupyter Notebook
- NumPy
- Pandas
- NiBabel
- Matplotlib
- SciPy
