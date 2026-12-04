# Awesome Thermal NeRF and 3DGS

A curated collection of research papers, open-source implementations, and public datasets on **thermal infrared Neural Radiance Fields (NeRF)**, **3D Gaussian Splatting (3DGS)**, and related neural scene representations.

This repository focuses on infrared novel-view synthesis, 3D reconstruction, RGB--thermal multimodal modeling, SLAM, dynamic thermal reconstruction, physics-informed rendering, thermophysical modeling, and inverse thermal analysis.

The literature is organized according to **observation modality**, **scene representation**, **physical modeling strategy**, and **research objective**.

> **Terminology.** TIR refers here to passive thermal infrared imaging dominated by object-emitted radiation when the original study does not specify a narrower spectral band. IR is used when a specific thermal band cannot be reliably established or when a broader infrared modality is considered. More specific designations such as LWIR, NIR, FIR, MS, and HSI are retained when explicitly reported by the original publication.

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

- [6. Challenges and Future Directions](#6-challenges-and-future-directions)

- [7. Citation](#7-citation)

- [8. Contribution](#8-contribution)

---

# 1. Thermal NeRF

## 1.1 RGB--Thermal / Infrared and Multisensor

Methods in this category jointly use visible, thermal, infrared, or other sensor observations for scene reconstruction, supervision, multimodal fusion, localization, or mapping.

| Method | Year | Venue | Scene Model | Input Modality | Main Task | Key Characteristic | Code |
|---|---:|---|---|---|---|---|---|
| [ThermalNeRF](https://arxiv.org/abs/2403.11865) | 2024 | ECCVW | NeRF | RGB + TIR | NVS | Comparison of multimodal fusion strategies | [GitHub](https://github.com/mert-o/thermalnerfs) |
| [Thermal-NeRF](https://arxiv.org/abs/2403.14053) | 2024 | ECCV | NeRF | RGB + TIR | Low-light NVS | Raw-domain joint fitting with thermal noise robustness | [Coming soon](https://github.com/XuJiacong/Thermal-NeRF) |
| [ThermalNeRF](https://arxiv.org/abs/2407.15337) | 2024 | ICCP | NeRF | RGB + LWIR | NVS / thermal SR | Calibrated multispectral field with thermal super-resolution | [GitHub](https://github.com/yvette256/nerfstudio-thermal) |
| [AgriNeRF](https://arxiv.org/abs/2409.15487) | 2024 | arXiv | NeRF | RGB + TIR + Event | Agricultural NVS | Multisensor fusion under variable lighting | — |
| [VIRUS-NeRF](https://arxiv.org/abs/2403.09477) | 2024 | IROS | NeRF | RGB + active IR ToF + ultrasound | Mapping | Active range sensor fusion | [GitHub](https://github.com/ethz-asl/virus_nerf) |
| [INF-RF](https://ieeexplore.ieee.org/abstract/document/10802441) | 2024 | IROS | NeRF | RGB + FIR | 3D reconstruction of visible objects and gas structures | RGB-derived object geometry guides FIR gas reconstruction | — |
| [ThermoNeRF](https://arxiv.org/abs/2403.12154) | 2025 | AEI | NeRF | RGB + TIR | NVS | Shared density, separate modality heads | [GitHub](https://github.com/Schindler-EPFL-Lab/thermo-nerf) |
| [Improved NeRF](https://www.mdpi.com/2304-6732/12/9/842) | 2025 | Photonics | NeRF | RGB + IR | Registration / fusion | NeRF-synthesized registration for IR-visible fusion | — |
| [Render Then Match](https://doi.org/10.1111/phor.70002) | 2025 | Photogramm. Rec. | NeRF | RGB + IR | Localization | Render-and-match cross-modal localization | — |

---

## 1.2 Thermal-Only NeRF

Methods in this category reconstruct or render infrared scenes primarily from thermal observations, with emphasis on thermal-specific representations, radiometric adaptation, geometry estimation, sensor modeling, and sparse-view reconstruction.

| Method | Year | Venue | Scene Model | Input Modality | Main Task | Key Characteristic | Code |
|---|---:|---|---|---|---|---|---|
| [Thermal-NeRF](https://arxiv.org/abs/2403.10340) | 2024 | IROS | NeRF | TIR with externally measured poses | NVS | Thermal mapping and structural constraint | — |
| [TeX-NeRF](https://arxiv.org/abs/2410.04873) | 2024 | arXiv | NeRF | TIR | NVS | Pseudo-temperature--emissivity--texture representation | — |
| [IR-NeRF](https://www.sciencedirect.com/science/article/abs/pii/S0165168425001264?via%3Dihub) | 2025 | Signal Processing | NeRF | IR (multi-band) | NVS | Perceptual pose and high-frequency attention | — |
| [TRNeRF](https://doi.org/10.1109/WACV61041.2025.00775) | 2025 | WACV | NeRF | TIR | Restoration / NVS | Microbolometer image formation model | [GitHub](https://github.com/umautobots/trnerf) |
| [ThermalSLAM-NeRF](https://doi.org/10.1016/j.neucom.2024.129041) | 2025 | Neurocomputing | NeRF | TIR | SLAM / mapping | Monocular thermal SLAM with radiance-field mapping | — |
| [NeRF-TRP](https://doi.org/10.23919/cje.2024.00.335) | 2026 | CJE | NeRF | TIR | NVS | Thermal radiation prediction | — |
| [PGT-NeRF](https://www.scitepress.org/Link.aspx?doi=10.5220/0014632600004084) | 2026 | VISAPP | NeRF | TIR | Sparse-view NVS | Physics-guided thermal regularization | — |

---

## 1.3 Cross-Spectral and Hyperspectral NeRF

This category includes cross-spectral, multispectral, and hyperspectral neural radiance field methods that extend neural scene representations across broader spectral ranges.

| Method | Year | Venue | Scene Model | Input Modality | Main Task | Key Characteristic | Code |
|---|---:|---|---|---|---|---|---|
| [X-NeRF](https://arxiv.org/abs/2209.00648) | 2022 | 3DV | NeRF | RGB + MS (VIS) + NIR | NVS | Cross-spectral pose optimization | — |
| [NeRF HSI Augmentation](https://doi.org/10.1109/ACCESS.2024.3381531) | 2024 | IEEE Access | NeRF | HSI | Hyperspectral novel-view synthesis and dataset augmentation | Extension of NeRF to 360° multi-view hyperspectral synthesis | — |
| [SPEC-NeRF](https://ieeexplore.ieee.org/document/10446015/) | 2024 | ICASSP | NeRF | MS | Spectral NVS | Joint spectral response estimation | [GitHub](https://github.com/CPREgroup/SpecNeRF-v2) |
| [Hyperspectral NeRF](https://arxiv.org/abs/2403.14839) | 2024 | arXiv | NeRF | HSI | Spectral NVS | Continuous spatial--spectral scene representation | — |
| [UnMix-NeRF](https://openaccess.thecvf.com/content/ICCV2025/html/Perez_UnMix-NeRF_Spectral_Unmixing_Meets_Neural_Radiance_Fields_ICCV_2025_paper.html) | 2025 | ICCV | NeRF | HSI | NVS / segmentation | Spectral unmixing | [GitHub](https://github.com/Factral/UnMix-NeRF) |
| [Multispectral-NeRF](https://www.mdpi.com/2076-3417/15/22/12080) | 2025 | Applied Sciences | NeRF | MS (NIR, red edge) | UAV reconstruction | Band-wise multispectral UAV reconstruction | — |
| [Multimodal Studio](https://arxiv.org/abs/2503.19673) | 2025 | CVPR | NeRF | RGB, monochrome, NIR, polarization, and multispectral | Multimodal rendering | Heterogeneous sensor benchmark | [GitHub](https://github.com/LTTM/MultimodalStudio) |
| [Multi-channel Density NeRF](https://doi.org/10.1038/s41598-025-00877-8) | 2025 | Scientific Reports | NeRF | HSI | Hyperspectral novel-view synthesis | Channel-dependent volume-density distributions for robust spectral rendering | — |
| [LWIR Gas Plume NeRF](https://arxiv.org/abs/2603.05473) | 2026 | arXiv | NeRF | LWIR HSI | LWIR hyperspectral NVS and gas plume detection | Spatial--spectral volumetric modeling | [GitHub](https://github.com/lanl/HSI-Nerfstudio) |

---

# 2. Thermal 3D Gaussian Splatting

## 2.1 RGB--Thermal and Multimodal 3DGS

This category includes multimodal Gaussian representations for RGB--thermal reconstruction, infrared-assisted reconstruction, low-light perception, and cross-modal alignment.

| Method | Year | Venue | Scene Model | Input Modality | Main Task | Key Characteristic | Code |
|---|---:|---|---|---|---|---|---|
| [Thermographic GS](https://doi.org/10.1109/ICIR64558.2024.10976794) | 2024 | ICIR | 3DGS | RGB + TIR | Building energy audit | Thermal channels appended to Gaussian attributes | — |
| [ThermalGaussian](https://arxiv.org/abs/2409.07200) | 2025 | ICLR | 3DGS | RGB + TIR | NVS | RGB-T 3DGS with cross-modal and thermal smoothing regularization | [GitHub](https://github.com/chen-hangyu/Thermal-Gaussian-main) |
| [MrGS](https://arxiv.org/abs/2511.22997) | 2025 | ICRA TIRO Workshop | 3DGS | RGB + TIR | NVS | Orthogonal feature split with Fourier and Stefan-Boltzmann priors | — |
| [Beyond Darkness (DTGS)](https://arxiv.org/abs/2511.13011) | 2025 | arXiv | 3DGS | RGB + TIR | Low-light NVS | Thermal-guided illumination enhancement | — |
| [SmokeSeer](https://arxiv.org/abs/2509.17329) | 2025 | arXiv | 3DGS | RGB + TIR | Smoke removal / reconstruction | Smoke / non-smoke decomposition with thermal guidance | [GitHub](https://github.com/cmu-ci-lab/SmokeSeer) |
| [Improving Low-Light Rendering](https://doi.org/10.7746/jkros.2025.20.1.104) | 2025 | JKROS | 3DGS | RGB + TIR | Low-light NVS | Thermal-injected GS for low-light rendering | — |
| [TGA-GS](https://doi.org/10.3390/app15094666) | 2025 | Applied Sciences | 3DGS | RGB + TIR | 3D reconstruction / NVS | Thermal gradient guidance for geometrically accurate reconstruction | — |
| [MMOne](https://openaccess.thecvf.com/content/ICCV2025/html/Gu_MMOne_Representing_Multiple_Modalities_in_One_Scene_ICCV_2025_paper.html) | 2025 | ICCV | 3DGS | RGB + TIR + language features | Multimodal NVS / semantics | Modality-aware pruning and Gaussian decomposition | [GitHub](https://github.com/Neal2020GitHub/MMOne) |
| [NIRGB-GS](https://doi.org/10.1002/aisy.202501258) | 2026 | Adv. Intell. Syst. | 3DGS | RGB + NIR | Low-light reconstruction | NIR-assisted RGB enhancement | — |
| [BiNAR](https://doi.org/10.1109/WACV61042.2026.00429) | 2026 | WACV | 3DGS | RGB + TIR | Non-aligned NVS | Cross-modal pose transfer | [GitHub](https://github.com/jankin-wang/BiNAR) |
| [ThermalGaussian++](https://doi.org/10.1109/TPAMI.2026.3689388) | 2026 | TPAMI | 3DGS | RGB + TIR | NVS / thermal SR | Adaptive alignment with joint thermal super-resolution | — |
| [Unpaired RGB-Thermal GS](https://arxiv.org/abs/2606.05491) | 2026 | arXiv | 3DGS | RGB + TIR | Unpaired reconstruction | Transformer-assisted cross-modal alignment | — |
| [ThermoSplat](https://www.sciencedirect.com/science/article/abs/pii/S0925231226021946?via%3Dihub) | 2026 | Neurocomputing | 3DGS | RGB + TIR | NVS | Feature modulation and geometry decoupling | — |
| [RTGS](https://doi.org/10.1109/IJCNN69854.2026.11729469) | 2026 | IJCNN | 3DGS | RGB + TIR | Metric-scale reconstruction | Metric-scale RGB--thermal reconstruction | — |
| [ThermalGaussian-X](https://doi.org/10.1145/3767308.3835431) | 2026 | ACM MM | 3DGS | RGB + TIR | Registration | 3D-aware cross-modal alignment | — |
| [DAF-GS](https://doi.org/10.1145/3767308.3835455) | 2026 | ACM MM | 3DGS | RGB + IR | Multimodal fusion | Modality discrepancy-aware representation | [GitHub](https://github.com/RollingPlain/DAF-GS) |
| [Dual-Radiance UBS](https://doi.org/10.20944/preprints202610.0057.v1) | 2026 | Preprints.org | Beta splatting | RGB + TIR | NVS | Shared geometry, dual radiance vectors | — |

---

## 2.2 Thermal-Only 3DGS

Thermal-only Gaussian Splatting methods focus on thermal-specific initialization and representation, radiometric and sensor adaptation, and reconstruction under sparse or pose-uncertain observations.

| Method | Year | Venue | Scene Model | Input Modality | Main Task | Key Characteristic | Code |
|---|---:|---|---|---|---|---|---|
| [Veta-GS](https://arxiv.org/abs/2505.19138) | 2025 | ICIP | 3DGS | TIR | NVS | View-dependent Gaussian deformation | [GitHub](https://github.com/nbril0313/Veta-GS) |
| [Large-scale IR GS](https://doi.org/10.1117/12.3074070) | 2025 | SPIE | 3DGS | TIR | 3D reconstruction | Blur filtering and IR-specific SfM matching | — |
| [Improving SfM and Rendering](https://doi.org/10.1109/ACCESS.2025.3600914) | 2025 | IEEE Access | 3DGS | TIR | NVS / reconstruction | Thermal-aware SfM front-end and pose refinement | — |
| [Substation Thermal-Geometric GS](https://ieeexplore.ieee.org/document/11166397) | 2025 | IAEAC | 3DGS | TIR | Thermal 3D reconstruction | Dual-branch thermal--geometric modeling | — |
| [Thermal is Always Wild](https://arxiv.org/abs/2603.20448) | 2026 | CVPR | 3DGS | TIR | NVS | Radiometric stabilization and frame embeddings | [Coming soon](https://github.com/NUBIVlab/wild_thermal) |
| [SupIR-GS](https://doi.org/10.1007/978-3-032-37419-6_26) | 2026 | ECCV | 3DGS | TIR | Super-resolution NVS | Imaging-calibrated degradation modeling | — |
| [TDg](https://doi.org/10.5194/isprs-archives-XLIX-B2-2026-343-2026) | 2026 | ISPRS Archives | 3DGS | TIR | NVS / reconstruction | Monocular depth priors cut training time | [GitHub](https://github.com/HannahHaensen/TDg) |
| [In-Situ GS Thermal Mesh](https://doi.org/10.5194/isprs-archives-XLIX-B2-2026-1021-2026) | 2026 | ISPRS Archives | 3DGS | TIR | Thermal mesh / AR | End-to-end TIR to GS mesh to AR pipeline | — |
| [FGS](https://neurips.cc/virtual/2026/poster/148566) | 2026 | NeurIPS | 3DGS | TIR | NVS | Floating Gaussian suppression | — |
| [SparseIR-GS](https://doi.org/10.1016/j.eswa.2026.133982) | 2026 | ESWA | 3DGS | TIR | Sparse-view NVS | Dual fields and target-aware densification | — |
| [ThermalDiffusion](https://dl.acm.org/doi/10.1145/3767308.3835148) | 2026 | ACM MM | 3DGS + Diffusion | TIR | Sparse-view TIR NVS | Confidence-aware diffusion guidance and 3DGS distillation | [GitHub](https://github.com/JingyuanGao0919/ThermalDiffusion) |

---

## 2.3 Thermal SLAM and Online Mapping

Thermal SLAM methods use thermal observations as a primary or essential cue for localization, camera tracking, and online Gaussian mapping, optionally together with depth, IMU, LiDAR, or RGB-D measurements.

| Method | Year | Venue | Scene Model | Input Modality | Main Task | Key Characteristic | Code |
|---|---:|---|---|---|---|---|---|
| [TOM-GS](https://doi.org/10.1109/IROS61738.2026.11776782) | 2026 | IROS | 3DGS | TIR | Odometry / mapping | Learned thermal odometry with monocular depth guidance | — |
| [TRGS-SLAM](https://arxiv.org/abs/2603.20443) | 2026 | arXiv | 3DGS | TIR + IMU | SLAM | Sensor degradation-aware tracking | [GitHub](https://github.com/umautobots/trgs_slam) |
| [GST-SLAM](https://www.sciencedirect.com/science/article/pii/S1474034626001965) | 2026 | AEI | 3DGS | TIR | SLAM / mapping | Temperature mapping and depth interpolation | — |
| [LIT-GS](https://doi.org/10.1109/IROS61738.2026.11776402) | 2026 | IROS | 3DGS | TIR + LiDAR + IMU | Mapping | LiDAR plane constraints | — |
| [PI-EAT-SLAM](https://doi.org/10.1109/IROS61738.2026.11777204) | 2026 | IROS | 3DGS | TIR + Depth | SLAM | Physics-informed edge-aware tracking | [GitHub](https://github.com/pi-eat-slam/PI-EAT-SLAM) |
| [Thermal-Guided Semantic SLAM](https://doi.org/10.1007/978-981-92-3538-4_6) | 2026 | CCIS | 3DGS | TIR + RGB-D + Semantic | Semantic SLAM | Thermal-guided semantic mapping in degraded scenes | — |
| [RTGS](https://arxiv.org/abs/2510.06644) | 2025 | MICRO | 3DGS | RGB / RGB-D | Real-time 3DGS-SLAM | Algorithm--hardware co-design with multi-level redundancy reduction | [GitHub](https://github.com/UMN-ZhaoLab/RTGS) |

---

## 2.4 Cross-Spectral and Multispectral 3DGS

This category includes Gaussian-based representations for multispectral, cross-spectral, hyperspectral, and related spectral reconstruction.

| Method | Year | Venue | Scene Model | Input Modality | Main Task | Key Characteristic | Code |
|---|---:|---|---|---|---|---|---|
| [SpectralGaussians](https://www.sciencedirect.com/science/article/pii/S0924271625002345?via%3Dihub) | 2025 | ISPRS JPRS | 3DGS | MS | Spectral scene analysis | Joint semantic and spectral representation | — |
| [Integrating MS Imaging with GS](https://arxiv.org/abs/2509.00989) | 2025 | VMV | 3DGS | RGB + NIR + red edge | Multispectral NVS | Multispectral fusion strategies | [GitHub](https://github.com/j-gruen/MS-Splatting) |
| [HyperGS](https://doi.org/10.1109/CVPR52734.2025.00560) | 2025 | CVPR | 3DGS | HSI | Hyperspectral novel-view synthesis | Latent spectral Gaussians with adaptive density control and spectral-aware pruning | — |
| [NIRSplat](https://arxiv.org/abs/2508.14443) | 2026 | AAAI | 3DGS | RGB + NIR + metadata | Agricultural reconstruction | Agricultural 3D reconstruction | — |
| [MS-Splatting](https://arxiv.org/abs/2506.03407) | 2026 | CGF | 3DGS | MS (incl. TIR) | Multispectral NVS | Neural spectral color representation | [GitHub](https://github.com/j-gruen/MS-Splatting) |
| [SpectralGS](https://arxiv.org/abs/2611.29388) | 2026 | arXiv | 3DGS | RGB | Unsupervised spectral super-resolution | Shared spatial--spectral Gaussian representation with spectral-response projection rendering | — |

---

## 2.5 Physics-Inspired Modeling

These methods incorporate infrared imaging physics or heat-transfer knowledge as priors, modulation mechanisms, primitive designs, or regularization terms.

| Method | Year | Venue | Scene Model | Input Modality | Main Task | Key Characteristic | Code |
|---|---:|---|---|---|---|---|---|
| [Thermal3D-GS](https://doi.org/10.1109/TPAMI.2026.3663966) | 2024 / 2026 | ECCV / TPAMI | 3DGS | TIR | NVS | Atmospheric transmission and conduction priors | [GitHub](https://github.com/mzzcdf/Thermal3DGS) |
| [Geometry-Aware Thermal GS](https://doi.org/10.1145/3737905.3769282) | 2025 | HotSense | 3DGS | TIR | 3D reconstruction | Emissive residual decomposition | — |
| [S³-TIR](https://ijcai.org/proceedings/2026/199) | 2026 | IJCAI | Gabor Gaussian | TIR | NVS | Gabor primitives with adaptive support and internal spatial-frequency modulation | — |
| [ThermalGate-GS](https://doi.org/10.1109/TIP.2026.3713021) | 2026 | TIP | 3DGS | TIR | NVS | Conduction-inspired frequency gating | — |
| [TI-3DGS](https://doi.org/10.1109/ICRA57385.2026.11696843) | 2026 | ICRA | 3DGS | TIR | 3D reconstruction | Thermal imaging field with attenuation-aware densification | — |

---

## 2.6 Explicit Thermophysical Modeling

These methods explicitly associate Gaussian primitives with thermophysical attributes such as temperature, emissivity, environmental radiation, reflectance, or related radiative quantities.

| Method | Year | Venue | Scene Model | Input Modality | Main Task | Key Characteristic | Code |
|---|---:|---|---|---|---|---|---|
| [TEGS](https://doi.org/10.1109/IGARSS55030.2025.11242469) | 2025 | IGARSS | 3DGS | RGB + IR | NVS | Thermal attributes embedded in Gaussians | — |
| [TPI-GS](https://doi.org/10.1016/j.infrared.2026.106593) | 2026 | IPT | 3DGS | RGB + TIR / TIR | NVS | Planck-based emission from learned temperature and emissivity | — |
| [RaViGS](https://link.springer.com/chapter/10.1007/978-3-032-37553-7_6) | 2026 | ECCV | 3DGS | RGB + TIR | NVS | Explicit temperature, emissivity, reflectance and dual opacity | — |
| [PhysIR-Splat](https://openaccess.thecvf.com/content/CVPR2026/html/Gao_PhysIR-Splat_Physically_Consistent_Thermal_Infrared_Radiative_Transfer_in_3D_Gaussian_CVPR_2026_paper.html) | 2026 | CVPR | 3DGS | TIR (optional RGB) | NVS | Explicit infrared radiative transfer | [GitHub](https://github.com/JingyuanGao0919/physir-splat) |

---

## 2.7 Thermophysical Inverse Modeling

This category focuses on estimating latent physical parameters, surface thermal properties, dynamic thermal states, or interior temperature fields from observations.

| Method | Year | Venue | Scene Model | Input Modality | Main Task | Key Characteristic | Code |
|---|---:|---|---|---|---|---|---|
| [HiGS](https://doi.org/10.1145/3757377.3763938) | 2025 | SIGGRAPH Asia | 2DGS | RGB + LWIR | Inverse rendering | Inverse radiative transport | [GitHub](https://github.com/desmondlzy/higs/) |
| [Thermal-4DGS](https://doi.org/10.1016/j.infrared.2026.106932) | 2026 | IPT | 4DGS | TIR + radar | Dynamic thermal measurement | Temperature--emissivity estimation and uncertainty | — |
| [CiGS](https://arxiv.org/abs/2611.20283) | 2026 | arXiv | Gaussian-based | RGB + TIR | Interior thermal inference | Mesh-free Laplace BVP solved by boundary integral | — |

---

## 2.8 Dynamic Thermal Modeling

Dynamic thermal Gaussian methods model temporal changes in thermal appearance, geometry, or thermal states. Existing studies can be broadly grouped into implicit spatio-temporal modeling, physics-based thermal evolution, and learned thermal dynamics with environmental conditioning.

### 2.8.1 Implicit Spatio-Temporal Modeling

| Method | Year | Venue | Scene Model | Input Modality | Main Task | Key Characteristic | Code |
|---|---:|---|---|---|---|---|---|
| [ThermalGS](https://doi.org/10.3390/rs17020335) | 2025 | Remote Sensing | 3DGS | TIR + RGB priors | Dynamic reconstruction | Time-conditioned Gaussian attributes | [Coming soon](https://github.com/porcofly/ThermalGS-and-TSDN-Dataset) |
| [Thermal4D](https://doi.org/10.3390/s26103041) | 2026 | Sensors | 4DGS | TIR | Dynamic reconstruction | Frequency-aware TherHiLo with atmospheric transmission module | — |
| [DTG](https://doi.org/10.1145/3767308.3835430) | 2026 | ACM MM | 4DGS | RGB + TIR | Dynamic reconstruction | Shared geometry and modality routing | [GitHub](https://github.com/LinLif1869/DTG) |

### 2.8.2 Physics-Based Thermal Evolution

| Method | Year | Venue | Scene Model | Input Modality | Main Task | Key Characteristic | Code |
|---|---:|---|---|---|---|---|---|
| [NTR-Gaussian](https://doi.org/10.1109/CVPR52734.2025.00073) | 2025 | CVPR | 4DGS | LWIR + synthetic RGB geometry prior | Dynamic reconstruction | Thermodynamic numerical integration | [GitHub](https://github.com/NPU-CVPG/NTR-Gaussian) |
| [ETGS](https://proceedings.iclr.cc/paper_files/paper/2026/hash/befcb9fa78d078b6a06cf6f2ecf3a70d-Abstract-Conference.html) | 2026 | ICLR | 3DGS | TIR | Dynamic reconstruction | Closed-form thermal dynamics | [GitHub](https://github.com/jankin-wang/ETGS) |
| [ThermoGS](https://doi.org/10.1007/978-3-032-37429-5_18) | 2026 | ECCV | 4DGS | TIR + RGB priors | Thermal field emulation | Physical surface attribute decoupling | [Coming soon](https://github.com/NPU-CVPG/ThermoGS) |
| [MeGAS](https://arxiv.org/abs/2606.23455) | 2026 | ECCV | 3DGS | RGB | Thermophysical scene editing and simulation | Coupled heat transfer and mechanical deformation with phase changes | [GitHub](https://github.com/zju3dv/MeGAS) |

### 2.8.3 Learned Thermal Dynamics and Environmental Conditioning

| Method | Year | Venue | Scene Model | Input Modality | Main Task | Key Characteristic | Code |
|---|---:|---|---|---|---|---|---|
| [GTSM](https://arxiv.org/abs/2610.26918) | 2026 | arXiv | 3DGS / 4DGS | TIR / RGB + TIR | Reconstruction / prediction | Thermal state-space dynamics | — |
| [Eco-GS](https://doi.org/10.1145/3767308.3835255) | 2026 | ACM MM | 3DGS | TIR + environment metadata | Outdoor thermal modeling | Environmental excitation-driven temperature | [GitHub](https://github.com/XT5un/Eco-GS) |

---

# 3. Alternative Neural Scene Representations

This section collects infrared scene representations outside the standard NeRF and scene-specific Gaussian Splatting frameworks, including neural light fields, voxel representations, implicit surfaces, neural physical fields, and feed-forward geometric models.

| Method | Year | Venue | Scene Model | Input Modality | Main Task | Key Characteristic | Code |
|---|---:|---|---|---|---|---|---|
| [IR-NeLF](https://pubmed.ncbi.nlm.nih.gov/41414088/) | 2025 | Optics Express | Neural Light Field | IR | 3D reconstruction under challenging observation | Mobile-device-oriented representation | — |
| [Thermoxels](https://arxiv.org/abs/2504.04448) | 2025 | arXiv | Voxel | RGB + TIR | Simulation-ready modeling | Voxel-based thermal representation | [GitHub](https://github.com/Schindler-EPFL-Lab/thermoxels) |
| [Beyond Thermal Imaging](https://arxiv.org/abs/2607.07962) | 2026 | arXiv | Neural field | Time-resolved TIR | Thermophysical inference | Differentiable heat transfer | — |
| [NeFTY](https://arxiv.org/abs/2603.11045) | 2026 | NeurIPS | Neural field | TIR | Thermal tomography | Differentiable implicit heat solver | [GitHub](https://github.com/CAB-Lab-Princeton/NeFTY-code) |
| [SEAR](https://arxiv.org/abs/2603.18774) | 2026 | arXiv | Feed-forward Transformer | RGB + TIR | Unpaired reconstruction | Visual geometric Transformer adaptation | [Zenodo](https://zenodo.org/records/21077295) / [GitHub](https://github.com/Schindler-EPFL-Lab/SEAR) |
| [DarkVGGT](https://arxiv.org/abs/2606.11326) | 2026 | NeurIPS | Feed-forward Transformer | RGB + TIR | 3D reconstruction | Feed-forward 3D reconstruction for low visibility | [GitHub](https://github.com/phai-lab/DarkVGGT) |
| [ThermalSplat](https://arxiv.org/abs/2611.15435) | 2026 | WACV | 3DGS (feed-forward) | TIR | Sparse-view reconstruction | Generalizable pose-free reconstruction | — |
| [NeTRS](https://www.sciencedirect.com/science/article/abs/pii/S0141938226002544) | 2026 | Displays | Implicit surface | LWIR | 3D reconstruction | Thermal BRDF and radiative field decomposition | — |

---

# 4. Public Datasets

We sincerely thank the authors and dataset contributors who have made their infrared, thermal, multispectral, and multimodal data publicly available. These open resources have played an important role in advancing research on infrared novel-view synthesis, 3D reconstruction, thermal scene modeling, dynamic thermal prediction, and thermophysical inference.

The following list summarizes publicly available datasets used in the literature covered by this repository. If we have missed any relevant dataset, or if a link has changed, please feel free to open an issue or submit a pull request.

---

## 4.1 RGB--Thermal and Multimodal Reconstruction

| Dataset | Modality | Characteristics | Link |
|---|---|---|---|
| ThermalMix | RGB + TIR | Six objects, approximately 360 images, including forward-facing and 360° scenes | [Zenodo](https://zenodo.org/records/11065834) |
| ThermoScenes | RGB + TIR | Multi-view observations of buildings and architectural components | [Zenodo](https://zenodo.org/records/15609062) |
| MVTV | RGB + TIR | Multi-view observations under low-light and noisy imaging conditions | [Drive](https://drive.google.com/file/d/1lVOaV5RCd6lnOMjaUM2Sdz2g0IpajZjT/view) |
| ThermalNeRF (Stanford) | RGB + LWIR | Paired multi-view images for thermal super-resolution and multimodal NVS | [Drive](https://drive.usercontent.google.com/download?id=18j5fTX3GKVrfLjZCr4uISoP3yol7f4pg&export=download&authuser=0) |
| RGBT-Scenes | RGB + TIR | Paired multi-view observations acquired using handheld RGB and thermal cameras | [Drive](https://drive.google.com/drive/folders/1A6kdIjDe7kw-iKQkzjHNw0wgk_3V7hcp) |
| SmokeSeer Dataset | RGB + TIR | Smoke-obscured scenes for smoke removal and NVS | [Drive](https://drive.google.com/drive/folders/1xwmLNRIaZYPERdSBJVWpu5P80DSEu6Ts) |
| PARID_Raw | RGB + IR | Non-aligned multi-view observations for cross-modal 3D reconstruction | [Hugging Face](https://huggingface.co/datasets/jankinkin/BiNAR_data/tree/main/PARID_Raw) |
| ThermalGaussian++ Dataset | RGB + TIR | Multimodal observations for cross-modal alignment and thermal super-resolution | [IEEE DataPort](https://doi.org/10.21227/c5mf-m787) |
| SEAR Dataset | RGB + TIR | Nine scenes with unpaired RGB--thermal observations for feed-forward reconstruction | [Zenodo](https://zenodo.org/records/19057885) |

---

## 4.2 Thermal-Only Reconstruction and Sensor Degradation

| Dataset | Modality | Characteristics | Link |
|---|---|---|---|
| Thermal-NeRF (Ye et al.) | TIR | Multi-view thermal images for thermal-only scene reconstruction | [Drive](https://drive.google.com/drive/folders/11Xtrd09bIzCifB1hicU9E9lgKrGXFcSB) |
| IR-NeRF Dataset | NIR + MIR + LWIR | Multi-view infrared imagery for infrared scene reconstruction | [GitHub](https://github.com/YuangChen111/IR-NeRF) |
| TRNeRF Dataset | TIR | Thermal sequences with motion blur, rolling-shutter distortion, and sensor noise | [Deep Blue](https://deepblue.lib.umich.edu/data/collections/m039k608j) |
| TI-NSD | TIR | 20 scenes and 6,664 frames acquired using UAV and handheld thermal cameras | [Drive](https://drive.google.com/drive/folders/1scp7-dB0BVE84ra8KkgQ7z9zLk5yCPFH) |
| Sanya IR Dataset | TIR | UAV-acquired multi-view thermal images for sparse-view target reconstruction | [GitHub](https://github.com/zhaoyunpeng57/SparseIR-GS) |

---

## 4.3 Dynamic Thermal Reconstruction and Prediction

| Dataset | Modality | Characteristics | Link |
|---|---|---|---|
| TSDN | TIR + aerial RGB | Aerial thermal observations at five times of day, with separately acquired high-resolution RGB reference imagery | [GitHub](https://github.com/porcofly/ThermalGS-and-TSDN-Dataset) |
| NTR Dataset | TIR | Multi-view thermal observations acquired at different nighttime timestamps | [Drive](https://drive.google.com/file/d/17evbWmeZKgVeXseyVv7fNm-2Q_a17ObB/view) |
| RHD | RGB + TIR | Time-aligned RGB--thermal pairs covering heating, cooling, warming, and heat-transfer processes | [Hugging Face](https://huggingface.co/datasets/jankinkin/RHD_dataset/tree/main) |
| ThermoGS Dataset | TIR + environmental measurements | Spatio-temporal thermal observations with environmental measurements | [Drive](https://drive.google.com/drive/folders/1REtQB-jXvLgl9Nzj5fP1-951lYLZWAeb) |
| DynamicRGBT-Scenes | RGB + TIR | Dynamic RGB--thermal sequences with rapid changes in scene temperature | [Drive](https://drive.google.com/drive/folders/18LlZhhpanqZk8iEi-a00o7Bhiabx3c7g) |
| Eco-GS Dataset | RGB + TIR + environmental measurements | Three outdoor scenes with meteorological and solar irradiance records (approximately 270 GB) | [Server](http://39.98.109.195:1000/share/dwUHQMjL) |

---

## 4.4 Inverse Thermal Modeling and Physical Parameter Inference

| Dataset | Modality | Characteristics | Link |
|---|---|---|---|
| HiGS Dataset | RGB + TIR | Multi-view observations under different heating conditions for temperature and emissivity estimation | [Hugging Face](https://huggingface.co/datasets/desmondlzy/higs-data) |

---

## 4.5 Cross-Spectral and Multispectral Reconstruction

| Dataset | Modality | Characteristics | Link |
|---|---|---|---|
| X-NeRF Dataset | RGB + MS + NIR | Sixteen forward-facing scenes with heterogeneous spectral observations | [AMS Acta](https://amsacta.unibo.it/id/eprint/7142/) |
| SPEC-NeRF Dataset | Filtered RGB measurements + synthetic spectral data | Real filtered RAW captures and synthetic data for multispectral novel-view synthesis | [Drive](https://drive.google.com/file/d/1wBux0JdsimjoDJfBvOuo8lJWi9ekk3cD/view) |
| NeSpoF-segmentation | HSI | Synthetic hyperspectral scenes with material labels, extending the NeSpoF dataset | [Hugging Face](https://huggingface.co/datasets/Factral/NeSpoF-segmentation) |
| MMS-DATA | RGB + monochrome + NIR + polarization + multispectral | 32 multi-view scenes acquired with five imaging modalities | [Project](https://lttm.github.io/MultimodalStudio/pages/dataset.html) |
| DIRSIG-LWIR-HSI | LWIR HSI | Simulated LWIR hyperspectral views with 128 spectral channels for plume analysis | [Zenodo](https://zenodo.org/records/18626884) |
| MS-Splatting Dataset | MS (incl. TIR) | Multispectral aerial observations with visible and infrared configurations (approximately 3.1 GB) | [Zenodo](https://zenodo.org/records/19487797) |

---

<p align="center">
  <img src="./assets/Fig_4.jpg" width="100%">
</p>

### Dataset Abbreviations

- **TIR**: Thermal Infrared
- **IR**: Infrared
- **LWIR**: Long-Wave Infrared
- **MIR**: Mid-Infrared
- **NIR**: Near-Infrared
- **MS**: Multispectral
- **HSI**: Hyperspectral Imaging
- **NVS**: Novel View Synthesis

---

> **Note:** Dataset descriptions are summarized from the corresponding publications and public project pages. Some datasets may evolve over time, and access links may be updated by the original authors. If you notice missing resources, outdated links, or incorrect metadata, please let us know through an issue or pull request.

# 5. Related Surveys

| Survey | Year | Venue | Scene Model | Scope | Key Characteristic | Link |
|---|---:|---|---|---|---|---|
| [Yu et al. (Thermal 3DGS survey)](https://doi.org/10.1109/CVAA71532.2026.11782309) | 2026 | CVAA | Survey | Thermal 3DGS literature review | Methods, challenges and future directions | [Paper](https://doi.org/10.1109/CVAA71532.2026.11782309) |
| [Yu et al. (RGB--T fusion review)](https://doi.org/10.1109/ISPCT68220.2025.11406844) | 2025 | ISPCT | Survey | RGB--thermal Gaussian fusion | RGB--thermal Gaussian fusion review | [Paper](https://doi.org/10.1109/ISPCT68220.2025.11406844) |

---


# 6. Challenges and Future Directions

Despite the rapid progress of infrared neural rendering, several fundamental challenges still limit its transition from image reconstruction toward reliable, physically meaningful, and practically deployable thermal scene representations.

The major challenges and future research directions considered in our survey are summarized below.

<p align="center">
  <img src="./assets/Fig_7.jpg" width="100%">
</p>

> Replace `./assets/challenges_future.png` with the actual path of the figure in this repository.

---

## 6.1 Reliability and Usability of Rendered Outputs

**Key question:** Are the rendered infrared outputs reliable enough for practical use?

Current evaluation is still dominated by held-out novel views and image-space metrics such as PSNR, SSIM, and LPIPS. High image similarity, however, does not necessarily guarantee that synthesized thermal information is stable or useful for downstream applications.

Future research should therefore consider:

- stable rendering under moderate viewpoint changes;
- suppression of floaters and view-dependent artifacts;
- task-oriented evaluation for recognition, tracking, monitoring, inspection, and SLAM;
- validation of quantitative thermal information rather than image similarity alone.

---

## 6.2 Geometric--Radiometric Consistency

**Key question:** Are the reconstructed geometry and thermal attributes both accurate and spatially consistent?

NeRF and 3DGS are typically optimized through image reconstruction losses. In thermal imagery, weak texture, blurred boundaries, and limited high-frequency structure can further reduce geometric constraints, allowing incorrect geometry to reproduce observed views through appearance or opacity adjustment.

Important future directions include:

- stronger thermal-specific geometric constraints;
- robust depth and surface estimation;
- improved Gaussian-to-surface reconstruction;
- spatial consistency between geometry and thermal/radiometric attributes;
- joint optimization of geometric and radiometric fidelity.

---

## 6.3 Robust Reconstruction under Limited Observations

**Key question:** Can infrared neural rendering operate under realistic and constrained sensing conditions?

Many current methods still depend on dense multi-view observations, calibrated cameras, accurate poses, and scene-specific optimization. Practical infrared sensing often involves sparse views, low spatial resolution, long-range imaging, moving platforms, or heterogeneous sensors.

Future research should emphasize:

- sparse-view reconstruction;
- pose-free or jointly optimized camera pose estimation;
- reduced dependence on COLMAP and other preprocessing pipelines;
- feed-forward and generalizable reconstruction;
- cross-sensor and cross-domain adaptation;
- reconstruction from low-resolution and long-range infrared observations.

---

## 6.4 Physical Fidelity and Thermophysical Parameter Identifiability

**Key question:** Which physical parameters should be modeled, and how reliably can they be inferred?

Infrared image formation and thermal evolution depend on multiple coupled quantities, including temperature, emissivity, thermal conductivity, environmental radiation, heat-transfer coefficients, and sensor response. Introducing more physical variables does not automatically make the reconstructed scene more reliable.

Promising directions include:

- sensitivity analysis to identify influential physical parameters;
- identifiability analysis to determine which quantities can be independently estimated;
- use of material priors and auxiliary measurements;
- grouping poorly identifiable parameters into effective physical quantities;
- uncertainty quantification through Bayesian or probabilistic modeling;
- balancing physical fidelity, rendering accuracy, parameter complexity, and uncertainty.

---

## 6.5 Spatiotemporal Thermal Reconstruction and Prediction

**Key question:** Can thermal states be reconstructed and predicted consistently across space and time?

Dynamic thermal 3DGS has begun to support temporal interpolation and future prediction, but current Gaussian primitives remain primarily rendering-oriented elements. A physically meaningful dynamic thermal representation requires a stronger connection between Gaussian primitives and heat-transfer processes.

Future work may investigate:

- thermally meaningful Gaussian surface or volumetric elements;
- Gaussian adjacency and spatial heat exchange;
- surface normals, material association, and physical boundaries;
- joint modeling of geometric motion and thermal-state evolution;
- physically constrained temporal interpolation and extrapolation;
- learning the minimum set of governing thermal laws required for reliable prediction.

A long-term goal is to develop dynamic Gaussian scene representations that can reconstruct thermal states from observations and generalize beyond the measured spatiotemporal range.

---

## 6.6 Physics-Oriented Benchmark Datasets and Evaluation Protocols

The challenges above are difficult to evaluate systematically because most existing datasets provide image observations but limited geometric and thermophysical ground truth.

A future physics-oriented benchmark should ideally include:

### Spatiotemporal observations
- multi-view TIR / RGB images;
- time-resolved thermal sequences;
- cross-view and cross-time observations.

### Temperature ground truth
- calibrated radiometric temperature maps;
- independent contact temperature measurements.

### Thermophysical properties
- emissivity;
- absorptivity;
- thermal conductivity;
- heat capacity;
- other relevant material parameters.

### Environment and boundary conditions
- ambient temperature;
- wind conditions;
- solar irradiance;
- controlled heat-source settings.

### Geometric ground truth
- accurate CAD models;
- reference meshes or point clouds;
- metric scale;
- calibrated camera poses.

### Sensor calibration
- camera intrinsics and extrinsics;
- radiometric calibration;
- spectral response.

Such benchmarks would enable unified evaluation of:

- geometry reconstruction;
- novel-view infrared rendering;
- quantitative temperature reconstruction;
- temporal interpolation and future-state prediction;
- thermophysical parameter inference.

A practical benchmark development strategy may progress from **controlled laboratory objects**, to **complex indoor environments**, and eventually to **realistic outdoor targets such as vehicles, buildings, and maritime scenes**.

---

## Research Outlook

Overall, future infrared neural rendering should move beyond image-level reconstruction quality toward scene representations that are:

- **geometrically accurate**,
- **radiometrically consistent**,
- **robust under realistic observations**,
- **physically interpretable**,
- **temporally predictive**, and
- **supported by quantitative benchmark datasets**.

These directions may ultimately help connect observation-driven neural reconstruction with physics-based infrared modeling and enable more reliable thermal scene understanding, simulation, and prediction.

---


# 7. Citation

If you find this repository useful, please consider citing our survey:

```bibtex
@article{your_survey_key,
  title   = {Your Survey Title},
  author  = {Author Names},
  journal = {Journal Name},
  year    = {2026}
}
