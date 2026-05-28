# CabbageTrack

**GPS-free plant re-identification across UAV loop passes using sequential image matching.**

CabbageTrack is a six-stage pipeline for tracking and re-identifying individual cabbage plants across two drone overflights of a commercial field row — without GPS or a global canvas. It achieves **90.3% re-identification rate** (336/372 plants) on a real-world field dataset.

---

## Overview

| Metric | Value |
|---|---|
| Phase 1 plants mapped | 372 |
| Direct RE-IDs | 313 |
| Post-hoc rescue RE-IDs | 23 |
| **Total RE-ID rate** | **336 / 372 = 90.3%** |
| Sequential Consistency Score (SCS) | 0.804 |
| Processing speed | ~769 ms/frame (T4 GPU) |

---

## Pipeline Stages

The pipeline operates in two passes over a single crop row:

**Phase 1 — Map Building**
1. **Detection & Within-Pass Tracking** — YOLOv9c-seg + BoT-SORT assigns stable IDs per frame; plants with ≥3 confirmed frames enter the plant map.
2. **Phase Correlation Visual Odometry** — Frame-to-frame displacement estimated in the frequency domain (no homography canvas); 60× faster than LoFTR and immune to periodic texture aliasing.
3. **Field Landmark Calibration** — Automatically detected anchor points correct 1D row-displacement drift.

**Phase 2 — Re-Identification**
4. **Turn Detection & Phase Reversal** — Circular statistics on per-frame motion vectors detect the drone's U-turn; no GPS required.
5. **Image-Space Sequential Matching** — Each Phase 2 plant is matched to its Phase 1 candidate by comparing image-space centroids at the estimated corresponding Phase 1 frame.
6. **Post-Hoc Hungarian Rescue** — Recovers an additional 23 matches after the main pass via optimal assignment on unmatched candidates.

---

## Ablation Results

| Variant | RE-ID | Rate |
|---|---|---|
| LoFTR + Homography Canvas (baseline) | 0 / 372 | 0.0% |
| + Image-Space Sequential Matching | 205 / 372 | 55.1% |
| + Outlier Clamp & Patience | 301 / 372 | 80.9% |
| + Landmark Calibration | 310 / 372 | 83.3% |
| + Direction Filter | 314 / 372 | 84.4% |
| **CabbageTrack (full, v5.5)** | **336 / 372** | **90.3%** |

---

## Repository Structure

```
CabbageTrack/
├── cauliflower_tracker.ipynb   # Full pipeline (v4 → v5.5, incremental development)
├── requirements.txt            # Python dependencies
└── README.md
```

> **Note:** The notebook name (`cauliflower_tracker.ipynb`) reflects an early development iteration. All production code implements the cabbage pipeline.

---

## Getting Started

### 1. Clone the repository

```bash
git clone https://github.com/<your-username>/CabbageTrack.git
cd CabbageTrack
```

### 2. Install dependencies

```bash
pip install -r requirements.txt
```

### 3. Prepare your data

The pipeline expects:
- A drone video file (MP4) of a single crop row, covering two passes (outbound + return).
- A YOLOv9c-seg model checkpoint (`.pt`) fine-tuned on your crop.

Update the video path and model path at the top of the relevant notebook cell before running.

### 4. Run

Open `cauliflower_tracker.ipynb` in JupyterLab or Google Colab and run cells sequentially. GPU acceleration (CUDA) is strongly recommended.

---

## Requirements

See `requirements.txt`. Key dependencies:

| Package | Purpose |
|---|---|
| `ultralytics` | YOLOv9c-seg detection + BoT-SORT tracking |
| `kornia` | Phase correlation (frequency-domain VO) |
| `scipy` | Hungarian algorithm, circular statistics |
| `opencv-python` | Video I/O, image processing |
| `torch` | GPU inference |
| `matplotlib` | Field map visualisation |

Python ≥ 3.9 recommended. Developed on Google Colab (T4 GPU).

---

## Citation

If you use CabbageTrack in your research, please cite:

```bibtex
@article{cabbagetrack2025,
  title   = {CabbageTrack: GPS-Free Plant Re-Identification Across UAV Loop Passes},
  year    = {2025}
}
```

*(Full citation details to be updated upon publication.)*

---

## License

This project is released under the [MIT License](LICENSE).
