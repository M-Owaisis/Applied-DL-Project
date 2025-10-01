<h1 align="center">Applied Deep Learning Systems and Implementations</h1>

<p align="center">
  <img src="https://img.shields.io/badge/Python-3670A0?style=for-the-badge&logo=python&logoColor=ffdd54" alt="Python" />
  <img src="https://img.shields.io/badge/PyTorch-%23EE4C2C.svg?style=for-the-badge&logo=PyTorch&logoColor=white" alt="PyTorch" />
  <img src="https://img.shields.io/badge/YOLOv8-blue?style=for-the-badge" alt="YOLOv8" />
  <img src="https://img.shields.io/badge/Kaggle-20BEFF?style=for-the-badge&logo=Kaggle&logoColor=white" alt="Kaggle" />
</p>

> Welcome to this repository showcasing advanced deep learning techniques applied to real-world scenarios. This project explores dual tracks: Computer Vision (Automated Waste Detection) and Natural Language Processing (Urdu Poetry Generation).

## 🚀 Overview and Highlights

* **Automated Waste Detection System (CV):**
  * Addresses class imbalance and difficult environments in the TACO dataset.
  * **Detection Model:** Implementations using YOLOv8-Small architectures, employing Test Time Augmentation (TTA) for metric enhancement.
  * **Segmentation Model:** Engineered a custom **Attention Res-U-Net** leveraging a hybrid loss approach (Focal + Dice Loss) to accurately segment waste material.
* **Low-Resource NLP Modeling (Urdu Poetry):**
  * Developed robust character-level and word-level autoregressive models tailored for complex Urdu poetry generation.
  * Performed extensive hyperparameter experimentation via One-Factor-At-A-Time (OFAT) spanning many configurations.
  * Conducted analysis confirming LSTM efficacy vs. baseline Transformers for low-resource datasets.

---

## 🏗️ Repository Architecture

```text
📦 Applied-Deep-Learning-Projects
 ┣ 📂 notebooks                                 
 ┃ ┣ 📜 01_Automated_Waste_Detection_TACO.ipynb     # YOLOv8 & Attention Res-U-Net
 ┃ ┣ 📜 02_Urdu_Poetry_Basic_Training.ipynb         # RNN/LSTM Initial baselines
 ┃ ┣ 📜 03_Urdu_Poetry_Hyperparameter_Tuning.ipynb  # Comprehensive OFAT evaluations
 ┃ ┗ 📜 04_Urdu_Poetry_Generation.ipynb             # Final optimized poetry sampling
 ┣ 📂 docs                                    
 ┃ ┣ 📜 Waste_Detection_Report.pdf                  # CV metrics and TTA ablation findings
 ┃ ┣ 📜 dlp_report_Q2.pdf                           # Final NLP architectural report
 ┃ ┗ 📜 research.pdf                                
 ┣ 📂 data                                          # Evaluation traces, charts, and YOLO models
 ┣ 📜 .gitignore
 ┗ 📜 README.md
```

## 🚀 Quick Start (Running Notebooks)

1. **Environment Setup:** Ensure you have the `ultralytics` package and `torch` correctly installed.
   ```bash
   pip install ultralytics torch torchvision albumentations "numpy<2.0"
   ```
2. **Launch Jupyter:**
   ```bash
   jupyter notebook notebooks/01_Automated_Waste_Detection_TACO.ipynb
   ```
3. **Execution:** The notebooks handle dataset downloading (TACO subset and raw Urdu text corpus) dynamically to ensure reproducible metric scaling without needing static data caching.

---
*Created by [Muhammad Owais](https://github.com/M-Owaisis) - **Repository:** [Applied-DL-Project](https://github.com/M-Owaisis/Applied-DL-Project)*
