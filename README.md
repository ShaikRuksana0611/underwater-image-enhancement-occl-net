# Underwater Image Enhancement with Optimized Cascaded Contrastive Learning (OCCL-Net)

> **Published at ICEISD 2024 — Scopus-Indexed International Conference (2026)**  
> Rajeev Gandhi Memorial College of Engineering & Technology, Nandyala, Andhra Pradesh, India

---

## Authors

| Name | Role |
|------|------|
| Palle Rangappa | Assistant Professor, ECE Dept. (Supervisor) |
| **S. Ruksana** | Student Researcher, ECE Dept. |
| K. Aishwarya | Student Researcher, ECE Dept. |
| B. Siva Sankar | Student Researcher, ECE Dept. |

---

## Abstract

Underwater images suffer from severe degradation due to light absorption, scattering, and color attenuation — limiting their use in underwater navigation, robotics, and environmental monitoring. This paper presents **OCCL-Net**, a two-stage Optimized Cascaded Contrastive Learning Network for underwater image enhancement.

OCCL-Net addresses color distortion and haze simultaneously through:
- A **Color Correction Module** that restores natural color balance affected by wavelength-dependent attenuation
- A **Haze Removal Module** that reconstructs fine structural details using multi-scale feature fusion

Trained on the **EUVP** dataset and evaluated on the **UIEB** benchmark, OCCL-Net outperforms state-of-the-art methods including WaterNet, UWCNN, UColor, and CCL-Net on color restoration and structural quality metrics.

---

## Architecture

```
Input (Underwater Image)
        │
        ▼
┌─────────────────────┐
│  Feature Extraction  │  Conv(3×3, 64) → ReLU
└─────────┬───────────┘
          │
          ▼
┌─────────────────────┐
│  Stage 1: Color      │  Conv layers + Feature Attention Block
│  Correction Module   │  + Residual Skip Connection
└─────────┬───────────┘
          │  Intermediate Image (Iint)
          ▼
┌─────────────────────┐
│  Stage 2: Haze       │  Multi-Scale CNN
│  Removal Module      │  + Multi-Scale Feature Fusion
└─────────┬───────────┘
          │
          ▼
   Enhanced Image (Ie)
```

**Cascaded formulation:**
```
Ie = Fh(Fc(Iu))
```
Where `Fc` = color correction function, `Fh` = haze removal function, `Iu` = degraded input.

---

## Hybrid Loss Function

```
L = L_L1 + α·L_ssim + β·L_perc
```

| Loss Component | Purpose |
|----------------|---------|
| L1 (Pixel Reconstruction) | Pixel-level accuracy |
| SSIM Loss | Structural similarity preservation |
| Perceptual Loss | Visual realism and naturalness |

---

## Experimental Setup

| Component | Details |
|-----------|---------|
| Framework | PyTorch |
| Hardware | NVIDIA GPU |
| Training Dataset | EUVP (3,500 paired images from 11,425 total) |
| Testing Dataset | UIEB (real underwater benchmark) |
| Image Size | 256 × 256 |
| Color Space | LAB (Lightness, A, B channels) |
| Optimizer | Adam with cosine-annealed learning rate |
| Stage 1 Epochs | 40 |
| Stage 2 Epochs | 30 |
| Batch Size | 8 |

---

## Results

### Quantitative Evaluation on UIEB Dataset

| Method | PSNR ↑ | SSIM ↑ | UCIQE ↑ | UIQM ↑ |
|--------|--------|--------|---------|--------|
| Raw Input | 16.134 | 0.748 | 2.346 | 0.362 |
| UWCNN (PR'20) | 18.147 | 0.848 | 2.878 | 0.358 |
| WaterNet (TIP'19) | 19.914 | 0.859 | 2.846 | 0.410 |
| CCL-Net | 20.181 | 0.866 | 3.021 | 0.464 |
| UColor (TIP'21) | 20.933 | 0.869 | 2.869 | 0.391 |
| PUIE (ECCV'22) | 22.023 | 0.893 | 2.849 | 0.396 |
| **OCCL-Net (Ours)** | **21.635** | **0.872** | **3.162** | 0.462 |

> OCCL-Net achieves the highest **UCIQE (3.162)** among all methods, indicating superior color balance and contrast restoration.

### Ablation Study

| Configuration | PSNR | SSIM |
|---------------|------|------|
| Baseline CCL-Net | 20.181 | 0.866 |
| + Hybrid Loss | 20.947 | 0.869 |
| + Two-Stage Training | 21.284 | 0.871 |
| **OCCL-Net (Full)** | **21.635** | **0.872** |

---

## Tech Stack

![Python](https://img.shields.io/badge/Python-3776AB?style=flat&logo=python&logoColor=white)
![PyTorch](https://img.shields.io/badge/PyTorch-EE4C2C?style=flat&logo=pytorch&logoColor=white)
![OpenCV](https://img.shields.io/badge/OpenCV-5C3EE8?style=flat&logo=opencv&logoColor=white)
![NumPy](https://img.shields.io/badge/NumPy-013243?style=flat&logo=numpy&logoColor=white)

- **Deep Learning:** PyTorch, CNN, Contrastive Learning
- **Image Processing:** OpenCV, LAB color space, Multi-scale feature fusion
- **Training:** Adam optimizer, Cosine annealing, Hybrid loss (L1 + SSIM + Perceptual)
- **Datasets:** EUVP, UIEB

---

## Keywords

`Underwater Image Enhancement` `Deep Learning` `Cascaded Neural Networks` `Contrastive Learning` `Image Restoration` `Color Correction` `Haze Removal` `PyTorch` `Computer Vision`

---

## Citation

If you find this work useful, please cite:

```bibtex
@inproceedings{rangappa2026occl,
  title     = {Underwater Image Enhancement with Optimized Cascaded Contrastive Learning},
  author    = {Rangappa, Palle and Ruksana, S. and Aishwarya, K. and {Siva Sankar}, B.},
  booktitle = {Proceedings of the International Conference on Emerging Innovations in Science and Technology (ICEISD)},
  year      = {2026},
  publisher = {Scopus-Indexed}
}
```

---

## Publication

📄 **[View Full Paper](./ICEISD_24F.docx)**  
🌐 **[Author Portfolio](https://shaikruksana0611.github.io)**

---

*Department of Electronics and Communication Engineering*  
*Rajeev Gandhi Memorial College of Engineering & Technology, Nandyala, A.P, India*
