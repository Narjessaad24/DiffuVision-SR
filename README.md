# ICS483 - DiffuVision-SR: Enhancing Single-Step Diffusion Models for High-Fidelity Image Super-Resolution

**Team members:** Narjes Alsaad, Aminah Laznam

## Project Title
DiffuVision-SR: Enhancing Single-Step Diffusion Models for High-Fidelity Image Super-Resolution

## Problem Statement
Super-resolution aims to reconstruct high-resolution images from low-resolution inputs. Traditional diffusion-based super-resolution methods generate high-quality images but require multiple iterative sampling steps, making them computationally expensive. This project focuses on reimplementing SinSR, a diffusion-based model that performs single-step image super-resolution. By learning a deterministic mapping, SinSR can generate high-fidelity images in one inference step, significantly reducing computational cost. We will reimplement, train, and evaluate SinSR using benchmark datasets and analyze its performance under various image degradation scenarios. The goal is to develop a fast, reliable super-resolution system suitable for practical applications.

## Brief Overview:
We will use SinSR as the base model (from [GitHub repository](https://github.com/wyf0912/SinSR?tab=readme-ov-file)) and train it on the DIV2K dataset. For evaluation, we will use Set5 and Set14, with optional testing on BSD100 and Urban100. Performance will be compared with conventional super-resolution methods, focusing on both image quality and inference speed. The project will also explore robustness under different image degradations to understand trade-offs between speed and reconstruction fidelity.

## Datasets
- **DIV2K (Training):** [Link](https://data.vision.ee.ethz.ch/cvl/DIV2K/)  
- **Set5 (Testing):** [Link](https://www.kaggle.com/datasets/ll01dm/set-5-14-super-resolution-dataset/data?select=Set5)  
- **Set14 (Testing):** [Link](https://www.kaggle.com/datasets/ll01dm/set-5-14-super-resolution-dataset/data?select=Set14)  
- **BSD100 (Optional Testing):** [Link](https://www.kaggle.com/datasets/asilva1691/bsd100?select=bsd100)  
- **Urban100 (Optional Testing):** [Link](https://www.kaggle.com/datasets/harshraone/urban100?select=Urban+100)

## Original Work

This project reimplements the **SinSR** model for single-step image super-resolution.  

**Original Authors:** Xi Chen, Lianghua Huang, Yu Liu, Yujun Shen, Deli Zhao, and Hengshuang Zhao  

- **Paper:** [SinSR: Single-Step Diffusion-based Super-Resolution](https://arxiv.org/pdf/2311.14760)  
- **Repository:** [SinSR GitHub Repository](https://github.com/wyf0912/SinSR?tab=readme-ov-file)


