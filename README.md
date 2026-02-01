# ConvNeXt
# Physics-Aware ConvNeXt for ULF Geomagnetic Earthquake Precursors in Indonesia

This repository contains the official implementation of the paper:

> **Physics-Aware ConvNeXt Framework for ULF Geomagnetic Earthquake Precursors in Indonesia**  
> [Journal / Submission ID if available]

It provides end-to-end scripts to reproduce the main tables and figures, including Pc3-band preprocessing, ConvNeXt-Tiny training, imbalance-aware optimization, and explainability analysis with Grad-CAM.[file:79]

---

## 1. Repository Structure

```text
.
├── data/
│   ├── sample_spectrograms/       # Anonymized subset of 128×128 Pc3 spectrograms
│   └── metadata_sample.csv        # Example labels (magnitude, azimuth, station, date)
├── preprocessing/
│   ├── 01_download_raw_data.py    # (Optional) Template for BMKG/MAGDAS downloads
│   ├── 02_qc_and_filter_pc3.py    # QC + Butterworth 10–45 mHz + P_Z/H computation
│   └── 03_generate_spectrograms.py# STFT → 128×128 RGB spectrograms
├── models/
│   ├── convnext_tiny_multitask.py # ConvNeXt-Tiny backbone + dual heads
│   ├── baselines_resnet_efficientnet_vit.py
│   └── physics_only_baseline.py   # Pc3 energy + polarization baseline
├── training/
│   ├── train_convnext_multitask.py
│   ├── train_baselines.py
│   └── configs/
│       └── config_convnext_default.yaml
├── evaluation/
│   ├── eval_metrics_mcc_f1.py     # F1, MCC, confusion matrices
│   ├── eval_time_split.py         # Walk-forward evaluation (2018–2021 → 2022–2023)
│   └── gradcam_explainability.py  # Grad-CAM heatmaps for Pc3 band
├── results/
│   ├── tables/                    # CSVs matching Tables 3, 7–11 in the paper
│   └── figures/                   # PNGs matching Figures 1–6 and Grad-CAM examples
├── environment.yml                # Conda environment with exact versions
└── README.md
