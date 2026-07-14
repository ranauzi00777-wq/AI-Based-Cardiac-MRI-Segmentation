# AI-Based Cardiac MRI Segmentation using SAMA-UNet

Automated segmentation of the right ventricle (RV), myocardium (Myo), and left ventricle (LV) from short-axis cardiac MRI slices, using the SAMA-UNet architecture. Trained end-to-end on ~19,000 annotated cardiac MRI images and exported to ONNX for integration into a mobile (Flutter) application.

This repository contains the training notebook, results, and supporting assets for my final year project (Superior University, Department of Computer Science).

![Architecture](assets/architecture.png)

## Overview

- **Task:** 4-class semantic segmentation (Background, RV, Myocardium, LV) on cardiac MRI
- **Architecture:** [SAMA-UNet](https://doi.org/10.1038/s41598-025-28885-8) — a U-shaped encoder-decoder with a Self-Adaptive Mamba-like Aggregated Attention (SAMA) token mixer and a Causal-Resonance Multi-Scale Module (CR-MSM) at the skip connections
- **Framework:** PyTorch
- **Deployment:** Trained model exported to ONNX (opset 17) and integrated into a Flutter mobile app for on-device inference

## Results

| Metric | Score |
|---|---|
| Best Validation Dice | 92.66% (epoch 77) |
| Mean Test Dice | 88.84% |
| Mean Test IoU | 80.96% |
| RV Dice | 86.25% |
| Myocardium Dice | 81.66% |
| LV Dice | 87.73% |

![Training Curves](assets/training_curves.png)

![Test Metrics](assets/test_metrics.png)

### Qualitative Results

![Qualitative Results](assets/qualitative_results.png)

## Repository Structure

```
├── notebooks/
│   └── cardiac_mri_segmentation_sama_unet.ipynb   # Full training & evaluation pipeline
├── assets/                                         # Figures used in this README
├── requirements.txt
├── LICENSE
└── README.md
```

## Dataset

Trained on a licensed dataset of ~19,000 short-axis cardiac MRI slices with pixel-level segmentation masks (4 classes). The dataset is not included in this repository due to licensing restrictions. An earlier pilot on a smaller dataset overfit; scaling to the full dataset resolved this.

## Training Configuration

| Hyperparameter | Value |
|---|---|
| Input resolution | 224 x 224 x 3 |
| Batch size | 16 |
| Optimizer | Adam |
| Learning rate | 1e-4 |
| Weight decay | 1e-5 |
| LR scheduler | ReduceLROnPlateau |
| Loss function | Dice + Cross-Entropy |
| Epochs | 80 |
| Hardware | NVIDIA Tesla T4 GPU (Kaggle) |

## How to Run

1. Clone this repository:
   ```bash
   git clone https://github.com/<your-username>/<your-repo-name>.git
   cd <your-repo-name>
   ```
2. Install dependencies:
   ```bash
   pip install -r requirements.txt
   ```
3. Open `notebooks/cardiac_mri_segmentation_sama_unet.ipynb` in Jupyter or Kaggle and run the cells in order. Update the dataset path at the top of the notebook to point to your own copy of the data.

## Acknowledgements

This project builds on the SAMA-UNet architecture proposed by Qamar et al. (2026), *"UNet with self-adaptive Mamba-like attention and causal-resonance learning for medical image segmentation,"* Scientific Reports, vol. 16, p. 135. [https://doi.org/10.1038/s41598-025-28885-8](https://doi.org/10.1038/s41598-025-28885-8)

## License

This project is released under the MIT License — see [LICENSE](LICENSE) for details.
