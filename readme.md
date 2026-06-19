# Retinal Blood Vessel Segmentation

A comparative study of deep learning architectures for **pixel-level segmentation of blood vessels in retinal fundus images**. Five controlled variants are trained and evaluated on the DRIVE dataset, each isolating one design dimension (transfer learning, architecture, attention, loss function) so their contributions can be compared fairly.

---

## Overview

Given a color photograph of the interior of the eye (a *fundus image*), the goal is to produce a binary mask that marks every blood vessel pixel as foreground and everything else as background. The vessel network's shape, thickness, and branching pattern are clinical indicators for diabetic retinopathy, hypertension, glaucoma, and cardiovascular disease, so automated segmentation directly supports diagnosis.

- **Task:** binary semantic segmentation (pixel-level)
- **Input:** RGB fundus image, `565 × 584`
- **Output:** binary mask, `1 = vessel`, `0 = background`
- **Dataset:** DRIVE (20 train / 20 test images)
- **Main challenge:** only 20 training images, with vessels making up just ~12–14% of pixels (strong class imbalance)

---

## The Five Variants

Every variant uses the same data pipeline, training loop, and evaluation code. Only the model and/or loss change, so any difference in results is attributable to that single design choice.

| Variant | What it isolates | Key change |
|---|---|---|
| **V1 — UNet from scratch** | Baseline / lower bound | ResNet-18 encoder, random init, BCE loss |
| **V2 — UNet + ImageNet** | Transfer learning | ResNet-18 encoder pretrained on ImageNet |
| **V3 — UNet++** | Architecture (nested skip connections) | `UnetPlusPlus`, BCE+Dice loss |
| **V4 — Attention UNet** | Spatial attention gates | Attention gates on each decoder skip connection |
| **V5 — Loss ablation** | Loss function for class imbalance | Same model as V2; Focal Loss (V5b) and BCE+Dice (V5c) |

All variants: 64×64 patch-based training, geometric + photometric augmentation, Adam/AdamW, `ReduceLROnPlateau`, 50 epochs, threshold 0.50 at evaluation.

---

## Results

All metrics computed on the DRIVE **test set** (20 images), restricted to the field-of-view mask. Primary ranking metric is **F1 (Dice)**.

| Variant | F1 (Dice) | IoU | AUC | Precision | Sensitivity | Specificity |
|---|---|---|---|---|---|---|
| V1 — Scratch | 0.8157 | 0.6887 | 0.9774 | 0.8579 | 0.7774 | 0.9816 |
| V2 — Pretrained | 0.8176 | 0.6914 | 0.9762 | 0.8535 | 0.7845 | 0.9808 |
| **V3 — UNet++** | **0.8241** | **0.7009** | **0.9791** | 0.8178 | 0.8306 | 0.9736 |
| V4 — Attention UNet | 0.8163 | 0.6896 | 0.9746 | 0.8290 | 0.8039 | 0.9763 |
| V5b — Focal Loss | 0.8181 | 0.6923 | 0.9770 | 0.8485 | 0.7899 | 0.9799 |
| V5c — BCE+Dice | 0.8207 | 0.6959 | 0.9767 | 0.8332 | 0.8086 | 0.9769 |

**Key findings**

- **V3 (UNet++) is the best model overall**, with the highest F1, IoU, and AUC. Its denser skip connections improve recall on thin branching capillaries (sensitivity 0.8306, the highest of all variants).
- Variants that raise **sensitivity** (V3, V5c) trade off some precision/specificity — i.e. they catch more fine vessels at the cost of a few more false positives, which is generally the better trade-off for this task.
- Among loss functions (V5), **BCE+Dice (V5c) outperforms plain BCE (V2) and Focal Loss (V5b)** on F1, confirming that directly optimizing overlap helps with the class imbalance.
- All models comfortably exceed **AUC 0.97**, in line with the human inter-expert agreement ceiling on DRIVE (AUC ≈ 0.974).

---

## Repository Structure

This repository contains the **Jupyter notebooks only** — one per variant. The dataset is not included (see below).

```
retinal-vessel-segmentation/
├── README.md
├── V1_Scratch.ipynb
├── V2_Pretrained.ipynb
├── V3_UNetPlusPlus.ipynb
├── V4_Attention_UNet_r18.ipynb
└── V5_Loss_Ablation.ipynb       # runs V5b (Focal) and V5c (BCE+Dice)
```

> If your notebook filenames differ, just rename the list above to match what you upload.

---
## Dataset

**DRIVE — Digital Retinal Images for Vessel Extraction**
40 RGB fundus images (20 train / 20 test) at 565×584, with pixel-level vessel masks hand-labeled by certified experts and field-of-view masks. Origin: Dutch diabetic retinopathy screening program. Free for academic research use.

The dataset is **not committed** to this repository (per common practice for large data). Download it as described above.

---

## Methods at a Glance

To work with only 20 training images, the pipeline follows standard practice from the retinal segmentation literature:

- **Patch-based training** — 64×64 overlapping patches instead of full images
- **Augmentation** — flips, rotations, elastic deformation, brightness/contrast jitter, Gaussian noise (training only)
- **Transfer learning** — ImageNet-pretrained encoder (V2–V5)
- **Imbalance-aware losses** — Dice, Focal, and combined BCE+Dice (V5)
- **FOV masking** — padding pixels outside the circular field of view are excluded from loss and metrics

---

## Key References

1. Ronneberger et al. — *U-Net: Convolutional Networks for Biomedical Image Segmentation*, MICCAI 2015. [arXiv:1505.04597](https://arxiv.org/abs/1505.04597)
2. Zhou et al. — *UNet++: A Nested U-Net Architecture for Medical Image Segmentation*, DLMIA 2018. [arXiv:1807.10165](https://arxiv.org/abs/1807.10165)
3. Oktay et al. — *Attention U-Net: Learning Where to Look for the Pancreas*, MIDL 2018. [arXiv:1804.03999](https://arxiv.org/abs/1804.03999)
4. Lin et al. — *Focal Loss for Dense Object Detection*, ICCV 2017. [arXiv:1708.02002](https://arxiv.org/abs/1708.02002)
5. Staal et al. — *Ridge-based vessel segmentation in color images of the retina* (DRIVE), IEEE TMI 2004.
6. [Papers With Code — DRIVE leaderboard](https://paperswithcode.com/sota/retinal-vessel-segmentation-on-drive)

---

## Authors

Zulqarnain Sabir

Project for the Deep Learning course, University of Verona, A.Y. 2025–26.