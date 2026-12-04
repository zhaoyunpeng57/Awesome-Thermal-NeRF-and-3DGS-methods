# Awesome Thermal NeRF and 3DGS

A curated collection of research papers, open-source implementations, and public datasets on **thermal infrared Neural Radiance Fields (NeRF)**, **3D Gaussian Splatting (3DGS)**, and related neural scene representations.

This repository focuses on infrared novel-view synthesis, 3D reconstruction, RGB--thermal multimodal modeling, SLAM, dynamic thermal reconstruction, physics-informed rendering, thermophysical modeling, and inverse thermal analysis.

The literature is organized according to **observation modality**, **scene representation**, **physical modeling strategy**, and **research objective**.

> **Terminology.** Terms such as *IR*, *TIR*, *thermal*, *LWIR*, and *MWIR* are used according to the original publications whenever possible. More specific spectral designations are retained when explicitly reported. Grayscale infrared images, pseudo-color visualizations, and radiometrically calibrated temperature images are treated as different representations of infrared measurements rather than distinct sensing modalities.

If you find a missing paper, code repository, or public dataset, issues and pull requests are welcome.

---

## Contents

- [1. Thermal NeRF](#1-thermal-nerf)
  - [1.1 RGB--Thermal / Infrared and Multisensor](#11-rgb--thermal--infrared-and-multisensor)
  - [1.2 Thermal-Only NeRF](#12-thermal-only-nerf)
  - [1.3 Cross-Spectral and Hyperspectral NeRF](#13-cross-spectral-and-hyperspectral-nerf)

- [2. Thermal 3D Gaussian Splatting](#2-thermal-3d-gaussian-splatting)
  - [2.1 RGB--Thermal and Multimodal 3DGS](#21-rgb--thermal-and-multimodal-3dgs)
  - [2.2 Thermal-Only 3DGS](#22-thermal-only-3dgs)
  - [2.3 Thermal SLAM and Online Mapping](#23-thermal-slam-and-online-mapping)
  - [2.4 Cross-Spectral and Multispectral 3DGS](#24-cross-spectral-and-multispectral-3dgs)
  - [2.5 Physics-Inspired Modeling](#25-physics-inspired-modeling)
  - [2.6 Explicit Thermophysical Modeling](#26-explicit-thermophysical-modeling)
  - [2.7 Thermophysical Inverse Modeling](#27-thermophysical-inverse-modeling)
  - [2.8 Dynamic Thermal Modeling](#28-dynamic-thermal-modeling)

- [3. Alternative Neural Scene Representations](#3-alternative-neural-scene-representations)

- [4. Public Datasets](#4-public-datasets)

- [5. Related Surveys](#5-related-surveys)

- [6. Citation](#6-citation)

- [7. Contribution](#7-contribution)

---

# 1. Thermal NeRF

## 1.1 RGB--Thermal / Infrared and Multisensor

Methods in this category jointly use visible, thermal, infrared, or other sensor observations for scene reconstruction, supervision, or multimodal fusion.

| Method | Year | Venue | Scene Model | Input Modality | Main Task | Key Characteristic | Code |
|---|---:|---|---|---|---|---|---|
| [ThermalNeRF](https://arxiv.org/abs/2403.11865) | 2024 | ECCVW | NeRF | RGB + TIR | NVS | Comparison of multimodal fusion strategies | [GitHub](https://github.com/mert-o/thermalnerfs) |
| [Thermal-NeRF](https://arxiv.org/abs/2403.14053) | 2024 | ECCV | NeRF | RGB + TIR | Low-light NVS | Raw-domain joint fitting with thermal noise robustness | Coming soon |

---

## 1.2 Thermal-Only NeRF

Methods in this category reconstruct or render infrared scenes primarily from thermal observations, with emphasis on thermal-specific representation, radiometric adaptation, geometry estimation, and sensor-aware modeling.

| Method | Year | Venue | Scene Model | Input Modality | Main Task | Key Characteristic | Code |
|---|---:|---|---|---|---|---|---|
| Paper | Year | Venue | NeRF | TIR | NVS / Reconstruction | Key idea | GitHub / Coming soon / — |

---

## 1.3 Cross-Spectral and Hyperspectral NeRF

This category includes cross-spectral, multispectral, and hyperspectral neural radiance field methods that provide methodological relevance to infrared scene representation.

| Method | Year | Venue | Scene Model | Input Modality | Main Task | Key Characteristic | Code |
|---|---:|---|---|---|---|---|---|
| Paper | Year | Venue | NeRF | MS / HSI / NIR / LWIR | Reconstruction | Key idea | — |

---

# 2. Thermal 3D Gaussian Splatting

## 2.1 RGB--Thermal and Multimodal 3DGS

This category includes multimodal Gaussian representations for RGB--thermal reconstruction, infrared-assisted reconstruction, and cross-modal alignment.

| Method | Year | Venue | Scene Model | Input Modality | Main Task | Key Characteristic | Code |
|---|---:|---|---|---|---|---|---|
| Paper | Year | Venue | 3DGS | RGB + TIR | NVS / Reconstruction | Key idea | GitHub / — |

---

## 2.2 Thermal-Only 3DGS

Thermal-only Gaussian Splatting methods focus on thermal-specific initialization, radiometric and sensor adaptation, and reconstruction under sparse or pose-uncertain observations.

| Method | Year | Venue | Scene Model | Input Modality | Main Task | Key Characteristic | Code |
|---|---:|---|---|---|---|---|---|
| Paper | Year | Venue | 3DGS | TIR | Reconstruction | Key idea | — |

---

## 2.3 Thermal SLAM and Online Mapping

Thermal SLAM methods use thermal observations as a primary or essential cue for camera tracking, localization, and online Gaussian mapping, optionally together with depth, IMU, LiDAR, or RGB-D observations.

| Method | Year | Venue | Scene Model | Input Modality | Main Task | Key Characteristic | Code |
|---|---:|---|---|---|---|---|---|
| Paper | Year | Venue | 3DGS | TIR / TIR + IMU / TIR + LiDAR | SLAM | Key idea | — |

---

## 2.4 Cross-Spectral and Multispectral 3DGS

This category includes Gaussian-based representations for multispectral, cross-spectral, and hyperspectral scene reconstruction.

| Method | Year | Venue | Scene Model | Input Modality | Main Task | Key Characteristic | Code |
|---|---:|---|---|---|---|---|---|
| Paper | Year | Venue | 3DGS | MS / HSI / NIR | Reconstruction | Key idea | — |

---

## 2.5 Physics-Inspired Modeling

These methods incorporate infrared imaging or heat-transfer knowledge as priors, modulation mechanisms, regularization, or structure-aware constraints within Gaussian representations.

| Method | Year | Venue | Scene Model | Input Modality | Main Task | Key Characteristic | Code |
|---|---:|---|---|---|---|---|---|
| Paper | Year | Venue | 3DGS | TIR | Reconstruction | Physics-inspired mechanism | — |

---

## 2.6 Explicit Thermophysical Modeling

These methods explicitly associate Gaussian primitives with thermophysical attributes such as temperature, emissivity, environmental radiation, reflectance, or related quantities, and use them in infrared image formation.

| Method | Year | Venue | Scene Model | Input Modality | Main Task | Key Characteristic | Code |
|---|---:|---|---|---|---|---|---|
| Paper | Year | Venue | 3DGS | TIR / RGB + TIR | Reconstruction | Explicit thermophysical attributes | — |

---

## 2.7 Thermophysical Inverse Modeling

This category focuses on estimating latent physical parameters, thermal states, or internal temperature fields from infrared observations through differentiable Gaussian representations and physical forward models.

| Method | Year | Venue | Scene Model | Input Modality | Main Task | Key Characteristic | Code |
|---|---:|---|---|---|---|---|---|
| Paper | Year | Venue | 2DGS / 3DGS / 4DGS | RGB + TIR / TIR | Parameter inference | Key idea | — |

---

## 2.8 Dynamic Thermal Modeling

Dynamic thermal Gaussian methods model temporal changes in thermal appearance, geometry, or thermal states.

### 2.8.1 Implicit Spatio-Temporal Modeling

| Method | Year | Venue | Scene Model | Input Modality | Main Task | Key Characteristic | Code |
|---|---:|---|---|---|---|---|---|
| Paper | Year | Venue | 4DGS | TIR / RGB + TIR | Dynamic reconstruction | Time-conditioned representation | — |

### 2.8.2 Physics-Based Thermal Evolution

| Method | Year | Venue | Scene Model | Input Modality | Main Task | Key Characteristic | Code |
|---|---:|---|---|---|---|---|---|
| Paper | Year | Venue | 3DGS / 4DGS | TIR | Thermal prediction | Explicit thermal evolution | — |

### 2.8.3 Learned Thermal Dynamics and Environmental Conditioning

| Method | Year | Venue | Scene Model | Input Modality | Main Task | Key Characteristic | Code |
|---|---:|---|---|---|---|---|---|
| Paper | Year | Venue | 3DGS / 4DGS | TIR + metadata | Thermal prediction | Learned / environment-conditioned dynamics | — |

---

# 3. Alternative Neural Scene Representations

This section collects infrared scene representations outside the standard NeRF and 3DGS frameworks, including neural light fields, voxel representations, implicit surfaces, neural physical fields, and feed-forward geometry models.

| Method | Year | Venue | Scene Model | Input Modality | Main Task | Key Characteristic | Code |
|---|---:|---|---|---|---|---|---|
| Paper | Year | Venue | Voxel / Implicit Surface / Neural Field | IR / TIR | Reconstruction | Key idea | — |

---

# 4. Public Datasets

Public datasets used in infrared NeRF, 3DGS, dynamic thermal reconstruction, and related neural scene representation research.

| Dataset | Year | Modality | Scene Type | View / Temporal Setting | Main Characteristics | Access |
|---|---:|---|---|---|---|---|
| Dataset | Year | TIR / RGB + TIR | Indoor / Outdoor / UAV / Maritime | Static / Dynamic | Description | [Project](#) |

Suggested fields that can be added when available:

- Imaging modality
- Number of scenes / sequences
- Number of images
- Static or dynamic
- Ground / UAV / mobile platform
- Radiometric temperature availability
- Camera poses
- Geometric ground truth
- Environmental metadata

---

# 5. Related Surveys

| Survey | Year | Venue | Scope | Link |
|---|---:|---|---|---|
| Survey | Year | Venue | Thermal NeRF / 3DGS / Infrared reconstruction | [Paper](#) |

---

# 6. Citation

If you find this repository useful, please consider citing our survey:

```bibtex
@article{your_survey_key,
  title   = {Your Survey Title},
  author  = {Author Names},
  journal = {Journal Name},
  year    = {2026}
}
