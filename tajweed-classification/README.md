# Tajweed Rule Classification

**Task:** Classify Quranic audio clips by Tajweed rule (Ikhfa, Izhar, Idgham, Iqlab) — KAUST vs KKU Tournament.  
**Result:** 2nd Place — CV: 0.96 / LB: 0.78

## Solution

- Converted audio to Mel spectrograms, treated as image classification
- Replaced starter EfficientNet-B0 with ConvNeXt-Tiny (classifier head only)
- 5-Fold Stratified K-Fold, 10 epochs per fold, no augmentations
- Train and test label distributions were similar → deliberately overfitting improved LB score
