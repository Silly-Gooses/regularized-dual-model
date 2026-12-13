<div align="center">

# Regularized Dual-Model Fusion for Low-Light Image Enhancement

### Joint Luminance–Chrominance Fusion (v2)

**RetinexFormer + HVI-CIDNet | Train-only parameter fitting | Frozen pretrained backbones**

[![PyTorch](https://img.shields.io/badge/PyTorch-Implementation-EE4C2C)](https://pytorch.org/)
[![Benchmarks](https://img.shields.io/badge/Benchmarks-LOL--v1%20%7C%20LOL--v2-blue)](#results)
[![Weights](https://img.shields.io/badge/Fusion-Frozen%20weights-2EA44F)](reference_results/joint_lumachroma_v2/selected_weights_train_only.json)

[Method](#method) · [Results](#results) · [Installation](#1-create-environment) · [Datasets](#2-prepare-datasets) · [Inference](#4-inference) · [Reproduction](#5-reproduce-the-results)

</div>

## Introduction

This repository implements a regularized dual-model output-fusion approach for low-light image enhancement. It combines the complementary predictions of [RetinexFormer](https://github.com/caiyuanhao1998/Retinexformer) and [HVI-CIDNet](https://github.com/Fediory/HVI-CIDNet) in YCrCb color space, using separate scalar weights for luminance and chrominance.

Instead of retraining either backbone, the method jointly estimates two shared fusion coefficients across LOL-v1, LOL-v2 Real and LOL-v2 Synthetic. An L2 penalty toward equal weighting is selected using three-fold cross-validation on the original training splits. Both pretrained networks remain frozen.

### Highlights

- Separate luminance and chrominance fusion rather than a single RGB blending weight.
- Dataset-balanced optimization over 2,074 training image pairs.
- Two shared fusion coefficients, with regularization selected on Train only.
- Evaluation on 215 official test images without ground-truth mean correction or eight-way test-time augmentation.
- Five fusion ablations, two standalone baselines, and reproducibility checks.

## News

- **2026.12.13:** Standalone repository reproduction reports matched the historical fusion parameters, cross-validation records and test metrics at recorded precision, including all 215 test images.
- **2026.11.23:** Reference v2 experiment and implementation verification recorded. See [verification documentation](docs/joint_lumachroma_verification.md).

## Method

```mermaid
flowchart TD
    L[Low-light RGB image] --> R[Frozen RetinexFormer]
    L --> H[Frozen HVI-CIDNet]
    R --> RC[RGB to YCrCb]
    H --> HC[RGB to YCrCb]
    RC --> Y[Luminance fusion]
    HC --> Y
    RC --> C[Chrominance fusion]
    HC --> C
    A[Shared frozen alpha Y and alpha C] --> Y
    A --> C
    Y --> F[YCrCb to RGB and clipping]
    C --> F
    F --> O[Enhanced RGB image]
```

For predictions $R$ and $H$, the fusion operator is:

$$
Y_f=\alpha_Y Y_R+(1-\alpha_Y)Y_H
$$

$$
C_f=\alpha_C C_R+(1-\alpha_C)C_H,\qquad C\in\{Cr,Cb\}.
$$

The fused YCrCb image is converted back to RGB and clipped to [0,1]. Both coefficients represent RetinexFormer contributions; HVI-CIDNet contributes their complements.

### Regularized joint optimization

The fitting objective is the dataset-balanced mean per-image float RGB PSNR minus a symmetric L2 penalty:

$$
\max_{\alpha_Y,\alpha_C\in[0,1]}\ \frac{1}{3}\sum_{d=1}^{3}\frac{1}{N_d}\sum_{i=1}^{N_d}\mathrm{PSNR}_{d,i}-\lambda\left[(\alpha_Y-0.5)^2+(\alpha_C-0.5)^2\right].
$$

Cached quadratic MSE statistics allow optimization without repeated backbone inference. The fitting objective uses an unclipped affine RGB approximation; final evaluation uses clipped outputs. Lambda is chosen from `[0, 0.05, 0.2, 0.5, 1, 2, 5]` using deterministic three-fold Train-only CV, preferring stronger regularization within 0.005 dB of the best held-out score.

| Shared parameter | Selected value |
|---|---:|
| Luminance weight (alpha Y) | 0.2992029777427523 |
| Chrominance weight (alpha C) | 0.40713060525512 |
| Regularization strength (lambda) | 0.5 |

Full-precision values are stored in [selected_weights_train_only.json](reference_results/joint_lumachroma_v2/selected_weights_train_only.json). See the [technical method documentation](docs/joint_lumachroma_fusion.md) for implementation details.

## Results

### Quantitative comparison

Each cell reports mean float RGB PSNR (dB) / RGB8 SSIM. Bold indicates the best value in each metric among the three main methods.

| Method | LOL-v1 | LOL-v2 Real | LOL-v2 Synthetic |
|---|---:|---:|---:|
| RetinexFormer | **25.1554** / 0.84546 | 22.7955 / 0.83967 | 25.6727 / 0.92955 |
| HVI-CIDNet | 23.8436 / 0.85740 | 23.8905 / 0.86561 | 25.7199 / 0.94192 |
| **Proposed (joint regularized)** | 24.5604 / **0.86035** | **24.3603 / 0.87383** | **26.3735 / 0.94392** |

| Dataset | PSNR gain vs stronger standalone | SSIM gain vs stronger standalone SSIM |
|---|---:|---:|
| LOL-v1 | -0.5950 dB | +0.00295 |
| LOL-v2 Real | +0.4698 dB | +0.00822 |
| LOL-v2 Synthetic | +0.6537 dB | +0.00200 |

The proposed method improves both metrics on the two LOL-v2 benchmarks relative to the standalone models. On LOL-v1 it improves SSIM but does not exceed RetinexFormer in PSNR. These are comparisons under the repository's common evaluation protocol, not claims of overall state of the art.

<details>
<summary><b>Complete fusion ablation study (PSNR / SSIM)</b></summary>

| Method | LOL-v1 | LOL-v2 Real | LOL-v2 Synthetic |
|---|---:|---:|---:|
| Dataset-specific RGB fusion | 25.0403 / 0.86177 | 22.8936 / 0.84228 | 25.8053 / 0.94250 |
| Dataset-specific YCrCb fusion | 24.9024 / 0.85924 | 22.8273 / 0.84214 | 25.8064 / 0.94261 |
| Dataset-specific regularized YCrCb | 24.9379 / 0.86077 | 22.8276 / 0.84225 | 25.8249 / 0.94274 |
| Joint YCrCb fusion | 24.4785 / 0.86048 | 24.3425 / 0.87366 | 26.3066 / 0.94411 |
| **Joint regularized YCrCb (proposed)** | 24.5604 / 0.86035 | 24.3603 / 0.87383 | 26.3735 / 0.94392 |

</details>

### Reference results and visual comparisons

- [Test summary](reference_results/joint_lumachroma_v2/test_summary.csv)
- [Per-image results](reference_results/joint_lumachroma_v2/test_per_image_all.csv)
- [Cross-validation summary](reference_results/joint_lumachroma_v2/train_cross_validation_summary.csv)
- [Cross-validation folds](reference_results/joint_lumachroma_v2/train_cross_validation_folds.csv)
- [Reference provenance](reference_results/joint_lumachroma_v2/provenance.json)

Evaluation generates visual previews containing input, both standalone predictions, all fusion variants and ground truth. See the reproduction commands below. Full-resolution predictions and visual assets are not distributed in the current repository.

## 1. Create Environment

Use Python 3.11 or later and install a [PyTorch build](https://pytorch.org/get-started/locally/) appropriate for your CPU or CUDA device. A CUDA GPU is recommended.

```bash
git clone https://github.com/Silly-Gooses/regularized-dual-model.git
cd regularized-dual-model
python -m venv .venv
source .venv/bin/activate  # Windows: .venv\Scripts\activate
# Install PyTorch for your device before continuing.
python -m pip install -r requirements-joint-fusion.txt
```

Obtain the exact upstream source revisions:

```bash
git clone https://github.com/caiyuanhao1998/Retinexformer.git .fusion-local/Retinexformer-joint
git -C .fusion-local/Retinexformer-joint checkout --detach 2dd9ae05f34a34e2df3b955f743215ac3cda0f82
git clone https://github.com/Fediory/HVI-CIDNet.git .fusion-local/HVI-CIDNet
git -C .fusion-local/HVI-CIDNet checkout --detach eb43d7d91e9a336c66856824ff9e4603ae41f408
```

## 2. Prepare Datasets

Obtain the original LOL datasets using the links provided in the [RetinexFormer repository](https://github.com/caiyuanhao1998/Retinexformer#2-prepare-dataset): [LOL-v1](https://drive.google.com/file/d/1L-kqSQyrmMueBh_ziWoPFhfsAh50h20H/view) and [LOL-v2](https://drive.google.com/file/d/1Ou9EljYZW8o5dbDCf9R34FS8Pd8kEp2U/view). Follow the original dataset distribution terms.

| Dataset | Train pairs | Test pairs |
|---|---:|---:|
| LOL-v1 | 485 | 15 |
| LOL-v2 Real | 689 | 100 |
| LOL-v2 Synthetic | 900 | 100 |
| **Total** | **2,074** | **215** |

Organize data as follows (input and GT filenames must match exactly):

```text
datasets/
├── LOLv1/
│   ├── Train/{input,target}/
│   └── Test/{input,target}/
└── LOLv2/
    ├── Real_captured/
    │   ├── Train/{Low,Normal}/
    │   └── Test/{Low,Normal}/
    └── Synthetic/
        ├── Train/{Low,Normal}/
        └── Test/{Low,Normal}/
```

The fitter uses only original Train pixels; Test ground truth is used for scoring after inference. No separate validation folder is required.

## 3. Prepare Pretrained Models

Download official checkpoints from [RetinexFormer on Hugging Face](https://huggingface.co/CaiYuanhao/Retinexformer) and the [HVI-CIDNet repository](https://github.com/Fediory/HVI-CIDNet). Keep their original filenames:

```text
checkpoints/
├── ret/
│   ├── LOL_v1.pth
│   ├── LOL_v2_real.pth
│   └── LOL_v2_synthetic.pth
└── hvi/
    ├── LOLv1/w_perc.pth
    ├── LOLv2_real/best_PSNR.pth
    └── LOLv2_syn/wo_perc.pth
```

The loader verifies checkpoint SHA-256 identities against the reference experiment and loads strictly. Missing RetinexFormer weights can be retrieved automatically from the official Hugging Face model repository; HVI weights must be supplied locally. See [checkpoint hashes](reference_results/joint_lumachroma_v2/report_manifest.json). No new backbone checkpoint is required for fusion.

## 4. Inference

Enhance a single image or folder without ground truth using the archived fusion weights:

```bash
python scripts/run_joint_fusion.py \
  --dataset LOLv2_Real \
  --input example.png \
  --ret-repo .fusion-local/Retinexformer-joint \
  --hvi-repo .fusion-local/HVI-CIDNet \
  --ret-weights checkpoints/ret \
  --hvi-weights checkpoints/hvi \
  --weights-json reference_results/joint_lumachroma_v2/selected_weights_train_only.json \
  --output joint-fusion-runs/example \
  --device cuda
```

Choose `LOLv1`, `LOLv2_Real` or `LOLv2_Synthetic` explicitly to select the checkpoint pair. Add `--compare` to save all seven methods. Use a new output directory for changed settings. For arbitrary images, dataset selection is a user choice, not an automatic domain classifier.

## 5. Reproduce the Results

### 5.1 Frozen-weight test evaluation

```bash
python scripts/evaluate_joint_fusion.py \
  --data-root datasets \
  --ret-repo .fusion-local/Retinexformer-joint \
  --hvi-repo .fusion-local/HVI-CIDNet \
  --ret-weights checkpoints/ret \
  --hvi-weights checkpoints/hvi \
  --weights-json reference_results/joint_lumachroma_v2/selected_weights_train_only.json \
  --output joint-fusion-runs/verification \
  --device cuda
```

For a smoke test, add `--smoke-max-test 3` and use a different output directory. Omit that flag to evaluate all 215 test images. Smoke results are not full benchmark results.

### 5.2 Refit fusion coefficients (optional)

```bash
python scripts/fit_joint_fusion.py \
  --data-root datasets \
  --ret-repo .fusion-local/Retinexformer-joint \
  --hvi-repo .fusion-local/HVI-CIDNet \
  --ret-weights checkpoints/ret \
  --hvi-weights checkpoints/hvi \
  --output joint-fusion-runs/refit \
  --device cuda
```

This processes all 2,074 Train pairs, caches sufficient statistics, performs CV and refits fusion coefficients. It does not update neural network parameters. To evaluate the refitted weights, repeat section 5.1 with `--weights-json joint-fusion-runs/refit/selected_weights_train_only.json` and a new evaluation output directory.

### 5.3 Google Colab

[Open the repository notebook](notebooks/RetinexFormer_HVI_RegularizedJoint_LuminanceChrominance_v2_Colab.ipynb). Select a GPU runtime, mount Drive and configure dataset/checkpoint paths. **Migration note:** the existing repository notebook may still clone the original `myRetinexformer` feature branch. Before using it for standalone-repository verification, set its clone URL to `https://github.com/Silly-Gooses/regularized-dual-model.git` and revision to `main` or a verified commit SHA. The CLI commands above target the standalone repository directly.

### 5.4 Reproduction status

The December 13, 2026 Colab reproduction reports recorded the following comparisons against the historical experiment:

| Check | Recorded result |
|---|---:|
| Train pairs | 2,074 |
| Test pairs | 215 |
| Selected parameter/count comparisons | 26/26 matched |
| Cross-validation fold records | 126/126 matched |
| Cross-validation summary records | 42/42 matched |
| Per-image metric values (215 × 7 × 3) | 4,515/4,515 matched |
| Maximum reported parameter and metric difference | 0.0 |

The reports used a Tesla T4 runtime. These are recorded numerical comparisons, not independent external validation or proof of identical output pixels. Historical references remain unchanged; the new reproduction reports are maintained separately and are not linked here as public artifacts.

### 5.5 Generated outputs

| File | Description |
|---|---|
| `selected_weights_train_only.json` | Full-precision fitted coefficients |
| `train_cross_validation_folds.csv` | Fold-level optimization and validation |
| `train_cross_validation_summary.csv` | Lambda sensitivity records |
| `test_per_image_all.csv` | Per-image metrics for all methods |
| `test_summary.csv` | Dataset-level metrics and baseline deltas |
| `fit_manifest.json`, `report_manifest.json` | Runtime and experiment provenance |
| `protocol_lock.json`, `evaluation_lock.json` | Source, data and checkpoint identities |

The evaluator also saves preview PNGs, regularized predictions and a compact report ZIP. Float RGB PSNR and saved RGB8 PSNR/SSIM are reported separately; see the [metric conventions](docs/joint_lumachroma_fusion.md#metrics-and-outputs).

## 6. Repository Structure

```text
regularized-dual-model/
├── fusion_model/
│   └── joint_lumachroma/      # Proposed fusion, optimization and evaluation
├── scripts/
│   ├── run_joint_fusion.py
│   ├── fit_joint_fusion.py
│   └── evaluate_joint_fusion.py
├── notebooks/                # Colab workflows
├── reference_results/         # Historical metrics and frozen coefficients
├── docs/                      # Detailed method and verification notes
├── tests/                     # Checkpoint-free unit tests
└── requirements-joint-fusion.txt
```

Run unit tests from the repository root:

```bash
python -m unittest discover -s tests -v
```

The earlier RGB fixed-fusion experiment remains available for historical comparison; it is distinct from the proposed single-pass v2 method. See [legacy fixed-fusion guide](docs/FUSION_MODEL.md).

## Limitations

- Shared coefficients do not make dataset-specific pretrained backbones universal; unseen-domain performance is not established.
- Two fitted scalar coefficients do not mean a two-parameter neural model. Inference requires both full backbones.
- Regularization does not guarantee improvement on every dataset or metric. LOL-v1 PSNR is lower than the stronger standalone baseline.
- Pretrained teachers may have seen Train CV holdouts. Official Test benchmarks were inspected during earlier exploratory research; this is not a fresh blind-test study.
- Fitting uses an unclipped affine approximation while final inference clips RGB. Runtime and dependency changes may affect numerical reproducibility.

## Acknowledgements and Citation

This work builds on the official implementations and pretrained models of:

- **RetinexFormer:** *Retinexformer: One-stage Retinex-based Transformer for Low-light Image Enhancement*, ICCV 2023. [Paper](https://arxiv.org/abs/2303.06705) · [Code](https://github.com/caiyuanhao1998/Retinexformer)
- **HVI-CIDNet:** *HVI: A New Color Space for Low-light Image Enhancement*, CVPR 2025. [Code and citation](https://github.com/Fediory/HVI-CIDNet)
- **FusionNet:** *FusionNet: Multi-model Linear Fusion Framework for Low-light Image Enhancement*, CVPR Workshops 2025. [Paper](https://openaccess.thecvf.com/content/CVPR2025W/NTIRE/papers/Shi_FusionNet_Multi-model_Linear_Fusion_Framework_for_Low-light_Image_Enhancement_CVPRW_2025_paper.pdf) (related output-fusion work).

Please cite the original works when using their models. Bibliographic details for the proposed research will be added when finalized. Follow the upstream code, checkpoint and dataset licensing terms; this README does not grant new redistribution rights.
