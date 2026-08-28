<div align="center">

# OccAnyScene

### Towards Unified Indoor-Outdoor 3D Occupancy Prediction

**Cross-Scene 3D Semantic Occupancy Prediction with One Shared Model**

Junjie Liu<sup>1,4,†</sup>, Wanshui Gan<sup>2,†</sup>, Zitong Dai<sup>3</sup>, Guiping Cao<sup>1</sup><br>
Yan Li<sup>1</sup>, Ke Chen<sup>1</sup>, Dongmei Jiang<sup>1</sup>,
Jianguo Zhang<sup>4</sup>, Xiangyuan Lan<sup>1,✉</sup>

<sup>1</sup>Pengcheng Laboratory &nbsp;&nbsp; <sup>2</sup>Shanghai AI Laboratory &nbsp;&nbsp;
<sup>3</sup>HITSZ &nbsp;&nbsp; <sup>4</sup> SuSTech<br>
<sup>†</sup> Equal contribution &nbsp;&nbsp; <sup>✉</sup> Corresponding author

[![arXiv](https://img.shields.io/badge/Paper-arXiv-b31b1b?style=for-the-badge)](https://arxiv.org/abs/2608.08696)
[![Project Page](https://img.shields.io/badge/Project_Page-Website-2563eb?style=for-the-badge)](https://RoboPerception.github.io/OccAnyScene/)
[![Demo](https://img.shields.io/badge/Demo-watch_video-e87518?style=for-the-badge)](assets/demo_indoor_outdoor_teaser.mp4)
![Code](https://img.shields.io/badge/Code-release_upon_acceptance-374151?style=for-the-badge)

</div>

<p align="center">
  <a href="assets/demo_indoor_outdoor_teaser.mp4">
    <img src="assets/teaser.png" alt="OccAnyScene teaser showing unified indoor and outdoor occupancy prediction" width="92%">
  </a>
</p>

<p align="center"><em>One model, heterogeneous cameras, scene scales, voxel grids, and semantic taxonomies. Click the teaser to watch the demo.</em></p>

> [!IMPORTANT]
> This repository currently hosts the project overview and visual materials. The implementation, pretrained models, and training instructions will be released after paper acceptance.

## Overview

Current 3D semantic occupancy methods are typically designed for a fixed scene type and occupancy protocol. Indoor rooms and outdoor driving scenes, however, differ substantially in camera configuration, metric range, voxel resolution, and semantic taxonomy.

**OccAnyScene** introduces **Cross-Scene 3D Semantic Occupancy Prediction**: a single model jointly handles heterogeneous indoor and outdoor scenes. The method constructs a continuous Gaussian scene representation around pixel frusta, allowing its geometry to adapt to different cameras and scene scales while retaining a shared representation across datasets.

## Highlights

- **One model across scenes.** Jointly predicts semantic occupancy for monocular indoor rooms and six-camera outdoor driving environments.
- **Pixel-aligned feature aggregation.** Pixel-Aligned Frustum Feature Aggregation (PFFA) combines dense geometry, camera rays, and visual context into camera-aware frustum queries.
- **Scene-adaptive Gaussian construction.** Frustum-Parameterized Gaussian Construction (FPGC) predicts Gaussian positions and scales relative to the corresponding pixel frustum.
- **Occlusion-aware representation.** Surface-relative depth increments extend selected Gaussians beyond visible surfaces into occluded regions.
- **Protocol-aware prediction.** A shared Gaussian semantic space is mapped to dataset-specific taxonomies and voxel grids.

## Method

<p align="center">
  <img src="assets/framework.svg" alt="OccAnyScene framework with PFFA, FPGC, and Gaussian-to-voxel aggregation" width="100%">
</p>

OccAnyScene is built around two components:

1. **Pixel-Aligned Frustum Feature Aggregation (PFFA)** constructs one camera-aware query for each feature pixel by combining the dense geometry feature, camera ray information, and visual tokens from a pretrained depth foundation model.
2. **Frustum-Parameterized Gaussian Construction (FPGC)** decodes each query into Gaussian primitives. Their centers and scales are parameterized relative to the local pixel frustum, enabling the same model to operate across different focal lengths, spatial ranges, and voxel resolutions.

The resulting Gaussians form a shared continuous scene representation before being mapped to each dataset's semantic taxonomy and target occupancy grid.

## Results

OccAnyScene retains strong performance when indoor and outdoor datasets are trained jointly with one shared model.

| Benchmark | Scene | Scene-specific mIoU | Cross-scene mIoU | Difference |
|:--|:--|--:|--:|--:|
| Occ-ScanNet | Indoor | **59.92** | **59.51** | -0.41 |
| SurroundOcc-nuScenes | Outdoor | **23.06** | **22.87** | -0.19 |

<p align="center"><sub>mIoU (%) on the corresponding validation sets using the DAv3 variant.</sub></p>

<!-- The DAv2 variant provides a practical efficiency profile with **98.2M parameters**, **86.4 ms** inference time, and **670 MiB** memory usage on a single NVIDIA RTX 4090.

<p align="center">
  <img src="assets/efficiency.png" alt="OccAnyScene parameter, latency, and memory comparison" width="78%">
</p> -->

## Qualitative Results

<p align="center">
  <img src="assets/qualitative.png" alt="Qualitative indoor and outdoor semantic occupancy predictions" width="100%">
</p>

The same cross-scene model handles room-scale indoor geometry and street-scale outdoor environments without switching scene-specific networks.

## Demo

The demo presents indoor and outdoor predictions side by side:

- [Watch the indoor-outdoor teaser video](assets/demo_indoor_outdoor_teaser.mp4)

GitHub does not reliably autoplay repository-hosted MP4 files inside a README, so the teaser image and Demo badge link directly to the video.


<!-- ## Citation

The BibTeX entry will be added when the paper becomes publicly available. -->

<!-- ## Acknowledgements

OccAnyScene builds on pretrained depth foundation models and prior work in Gaussian-based semantic occupancy prediction. Detailed acknowledgements and third-party licenses will accompany the code release. -->
