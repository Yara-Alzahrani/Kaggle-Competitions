# Sheep Classification Challenge 2025

**Task:** Classify Arabian sheep breeds (Naeimi, Najdi, Harri) from images.  
**Result:** 55 / 355

## Solution

- EfficientNet-B0 with 5-Fold Stratified K-Fold
- Augmentations: random horizontal flip + sharpening
- Inference: TTA + ensemble of 5 fold models
