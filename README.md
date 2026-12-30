# EcoLabel Pipeline

**Automated Camera Trap Annotation for Wildlife Biodiversity Monitoring**

EcoLabel is an end-to-end pipeline that processes raw camera trap images and video (JPG, MP4) into clean, labelled training data for wildlife recognition models — with minimal human effort. Built for tropical forest deployments; region and species agnostic.

> Associated paper: *EcoLabel: An Automated Data Annotation Framework for Wildlife Biodiversity Monitoring* — CIIS 2026, Osaka, Japan.

---

## Overview

Camera trap datasets are large, noisy, and time-consuming to annotate manually. EcoLabel automates the full pipeline from raw footage to YOLO-formatted training data through five stages:

```
Raw Images / MP4
      │
      ▼
 [Stage 1] MegaDetector v5A — Animal Detection & Empty Frame Filtering
      │
      ▼
 [Stage 2] Crop Extraction — 512×512 px aspect-preserving crops
      │
      ▼
 [Stage 3] ATCE Enhancement — Scene-adaptive image enhancement
      │         ├── DAY_NORMAL   → Wiener deconvolution
      │         ├── DAY_BACKLIT  → Multi-Scale Retinex (MSR)
      │         ├── OVERCAST     → CLAHE + detail enhancement
      │         └── NIGHT        → IR denoise-only (bilateral)
      ▼
 [Stage 4] Species-Guided Diffusion Restoration (optional)
      │         └── SD img2img conditioned on expert species label
      ▼
 [Stage 5] YOLO Label Export + Quality Report
```

---

## Key Features

- **Scene-adaptive enhancement** — classifies each crop before processing; no one-size-fits-all transform
- **Species-guided diffusion** — conditions Stable Diffusion img2img on expert species labels, reducing hallucination risk
- **Multi-version output** — saves `_atce` and `_diffusion` versions per crop for quality-diversity training augmentation
- **Full quality traceability** — per-crop blur, contrast, noise, and restoration flag logged in output manifest
- **Video support** — MP4 keyframe extraction with timestamp logging
- **Region and species agnostic** — works with any camera trap dataset regardless of location or target taxa

---

## Results

Tested on 122 crops from a tropical forest deployment (June 2026, WCS Camera Traps dataset):


| Metric | Value |
|---|---|
| Mean blur score (Variance of Laplacian), before → after ATCE | 257.36 → 1072.14 |
| Mean sharpness improvement (ATCE) | **8.5×** (median 9.0×) |
| Crops with improved sharpness | 110 of 122 (90.2%) |
| OVERCAST scene sharpness improvement (93 crops) | **7.5×** |
| Mean BRISQUE, original → ATCE → ATCE + SD (lower is better) | 31.63 → 29.08 → **21.12** |
| Expert annotation effort reduction (projected, not measured) | **2–5×** |
| Enhancement revert triggered | 0.8% (1 crop) |

Paper: EcoLabel, CIIS 2026. DOI: 10.1145/3873192.3873202

---

## Installation

```bash
git clone https://github.com/[your-org]/ecolabel-pipeline.git
cd ecolabel-pipeline
conda create -n ecolabel python=3.10
conda activate ecolabel
pip install -r requirements.txt
```

### Requirements
- Python 3.10+
- CUDA 12.x (tested on NVIDIA RTX 5090)
- PyTorch 2.x with CUDA support
- MegaDetector v5A weights (download separately — see below)

### MegaDetector Weights
Download from the [MegaDetector repository](https://github.com/microsoft/CameraTraps):
```bash
wget https://github.com/microsoft/CameraTraps/releases/download/v5.0/md_v5a.0.0.pt
```

---

## Usage

### Basic run (images only, no SD restoration)
```bash
python camera_trap_annotator.py \
  --input_dir /path/to/images \
  --output_dir /path/to/output \
  --manifest /path/to/species_manifest.csv \
  --contrast_thresh 40
```

### Full pipeline with SD restoration
```bash
python camera_trap_annotator.py \
  --input_dir /path/to/images \
  --output_dir /path/to/output \
  --manifest /path/to/species_manifest.csv \
  --use_sd \
  --sd_strength 0.20 \
  --sd_steps 30
```

### Key parameters

| Parameter | Default | Description |
|---|---|---|
| `--contrast_thresh` | 40 | Minimum contrast score to accept a crop |
| `--conf_thresh` | 0.2 | MegaDetector confidence threshold |
| `--crop_margin` | 0.20 | Context padding around bounding box |
| `--use_sd` | False | Enable Stable Diffusion restoration |
| `--sd_strength` | 0.20 | Diffusion strength (0.15–0.30 recommended) |
| `--sd_steps` | 30 | Diffusion inference steps |

---

## Output Structure

```
output_dir/
├── crops/
│   ├── IMG_0001_crop_0_atce.jpg        # ATCE-enhanced crop
│   ├── IMG_0001_crop_0_diffusion.jpg   # SD-restored crop
│   └── ...
├── labels/
│   ├── IMG_0001_crop_0_atce.txt        # YOLO format label
│   └── ...
├── annotations_[date].csv             # Full quality manifest
└── annotation_report.html             # Visual quality report
```

### Manifest columns
`filename`, `source_file`, `species`, `scene_type`, `detector_conf`, `blur`, `post_blur`, `contrast`, `post_contrast`, `noise`, `post_noise`, `enhanced`, `restoration_method`, `enhance_actions`, `bbox_x`, `bbox_y`, `bbox_width`, `bbox_height`

---

## Species Manifest Format

The pipeline expects a CSV manifest with expert species labels:

```csv
filename,species,is_priority,is_uncertain
IMG_0001.JPG,Common Palm Civet,True,False
IMG_0002.JPG,Wild Boar,True,False
```

Species labels are used to condition the SD restoration prompt and assign YOLO class indices.

---

## Hallucination Study

A key finding of this work is that diffusion strength must be controlled carefully for wildlife imagery:

| SD Strength | Behaviour |
|---|---|
| < 0.15 | Negligible improvement over ATCE |
| 0.15 – 0.30 | Recovers detail; species identity preserved ✅ |
| > 0.30 | Introduces anatomically implausible features ❌ |

**Recommendation: use `--sd_strength 0.20` as a safe default.**

---

## Dataset

Evaluation images are from the **WCS Camera Traps** dataset:
- Public dataset: https://lila.science/datasets/wcscameratraps/
- Singapore deployment data is not included due to licensing restrictions

---

## Citation

If you use EcoLabel in your research, please cite:

```bibtex
@inproceedings{hameed2026ecolabel,
  title     = {EcoLabel: An Automated Data Annotation Framework for Wildlife Biodiversity Monitoring},
  author    = {Hameed, Syed and Sekar, Chandra and Neo, Sua Hong and Ong, Minhui Jacinta and Kwik, Jeffrey Teik Beng},
  booktitle = {Proceedings of the 9th International Conference on Computational Intelligence and Intelligent Systems (CIIS 2026)},
  year      = {2026},
  address   = {Osaka, Japan},
  publisher = {ACM},
  doi       = {10.1145/XXXXXXX.XXXXXXX}
}
```

---

## Acknowledgements

This research is supported by the Singapore Institute of Technology (SIT) under the Applied Research grant scheme.

---
## Sample output file
<img width="657" height="753" alt="Screenshot 2026-07-28 104732" src="https://github.com/user-attachments/assets/15a6b046-46a0-49ec-bdf6-9b973e90729a" />



## License

MIT License — see [LICENSE](LICENSE) for details.
