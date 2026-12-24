# Brain Tumor Segmentation from MRI Scans

**Does classical image preprocessing help a U-Net find brain tumors?**

We trained two identical U-Nets on 3,929 brain MRI images. One saw the images as they are, and the other saw them after Gaussian blur and CLAHE (local contrast enhancement). Everything else stayed the same.

**Result:** preprocessing raised the mean Dice score from 0.5817 to **0.6234** (+7.2%, p = 0.0005, paired t-test).

![Best three predictions: MRI, ground truth, both models and overlay](figures/predictions.png)

*The three best test cases. Left to right: MRI, ground truth, raw U-Net, preprocessed U-Net, overlay.*

Course project for ARTI 404 Image Processing, Imam Abdulrahman Bin Faisal University, 2025–2026 second term, Group 5, Section MA02. Instructor: Dr. Aftab Khan.

## Results

Measured on 193 tumor images from patients the models never saw in training.

| Metric | Raw U-Net | Preprocessed U-Net | Change |
|---|---|---|---|
| **Dice** | 0.5817 | **0.6234** | +7.2% |
| IoU | 0.4902 | **0.5368** | +9.5% |
| Precision | 0.5872 | **0.6520** | +11.0% |
| Sensitivity | 0.6280 | **0.6426** | +2.3% |
| Specificity | 0.9935 | **0.9954** | +0.2% |
| Median Dice | 0.7329 | **0.7829** | |

- **Significance:** paired t-test p = 0.0005, Wilcoxon signed-rank p < 0.0001, on per-image Dice.
- **Classical baseline:** Otsu thresholding with morphology reached a Dice of only 0.139, measured on all 1,342 tumor images.
- **Spread:** scores vary a lot between images (standard deviation about 0.35). The models do well on most tumors and miss some completely.

![Dice score distribution for both models](figures/dice_boxplot.png)

## How it works

| Step | Raw model | Preprocessed model |
|---|---|---|
| Grayscale, resize to 256×256 | yes | yes |
| Gaussian blur (5×5, σ = 1.0) | no | yes |
| CLAHE (8×8 tiles, clip limit 2.0) | no | yes |
| Scale to 0–1 | yes | yes |

![Each preprocessing step on one scan](figures/preprocessing.png)

- **Model:** U-Net with four encoder and four decoder blocks (32 to 512 filters), dropout and skip connections.
- **Loss:** half binary cross-entropy, half Dice loss.
- **Training:** Adam at 1e-4, batch size 16, up to 50 epochs with early stopping. Flips, rotations, elastic transforms and brightness changes are applied to both models.
- **Split by patient:** 2,795 training, 601 validation and 533 test images. No patient appears in more than one set.
- **Decision threshold:** 0.3 for both models, chosen on the validation set only.

![Training curves for both models](figures/training_curves.png)

## Repository layout

```
├── brain_tumor_segmentation.ipynb   # the whole project, with saved outputs
├── requirements.txt
├── figures/                         # images used in this README
├── report/                          # paper (PDF)
└── presentation/                    # slides (PowerPoint)
```

## How to run

1. Clone the repository and install the packages. The notebook was run with Python 3.10.
   ```
   git clone https://github.com/Adex-7/BrainTumorSegmentation.git
   cd BrainTumorSegmentation
   pip install -r requirements.txt
   ```
2. Download the [LGG MRI Segmentation dataset](https://www.kaggle.com/datasets/mateuszbuda/lgg-mri-segmentation) from Kaggle and unzip it. It is not included here.
3. In the second cell of the notebook, set `DATASET_PATH` to your dataset folder.
4. In the same cell, set `TRAIN_PREPROCESSED = True` and `TRAIN_RAW_MODEL = True`. The trained models are not included, so the first run has to train them. A GPU is strongly recommended.
5. Run all cells. Figures, tables and models are saved to `outputs/`.

Retraining can give slightly different numbers from the ones above.

## Limitations

- Each MRI slice is treated as a separate 2D image, so the model does not use the slices above and below it.
- The dataset covers lower-grade gliomas only.
- The model still misses around 36% of tumor pixels on average. This is a course project, not a medical tool.

## Team

Mohaiya Aldossary, Ibrahim Alkuwaiz, Mishaal Alqahtani, Sameer Almadani, Waleed Alzahrani and Ahmed Alshehri.

## Dataset

LGG MRI Segmentation, published on Kaggle by Mateusz Buda. The images come from The Cancer Imaging Archive (TCIA) and cover 110 patients.
