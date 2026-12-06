# Gaussian Cloud Morphomics

**Physics-Aware Nuclear Shape Recovery for Nondestructive 3D Histopathology**

Sung man Hong<sup>1</sup>, Sangjeong Ahn<sup>2,\*</sup>

<sup>1</sup> Department of Biomedical Informatics, Korea University College of Medicine, Seoul, Republic of Korea
<sup>2</sup> Department of Pathology, Korea University Anam Hospital, Seoul, Republic of Korea
<sup>\*</sup> Corresponding author

*Submitted to Medical Imaging with Deep Learning (MIDL) 2027 — under review*

> **Scope of this repository.** This repository contains only the project page and the interactive visualisation demos (HTML/CSS/JavaScript and pre-computed demo data for one biopsy block). It does **not** contain the training or inference source code, the trained model weights, or the full experimental pipeline of the paper.

## 🔗 Project page & live demo

**https://sungmanhong.github.io/Gaussian-Cloud-Morphomics-in-3D-Pathology/**

All demos run in the browser (no installation). They show the same 300 µm block of prostate biopsy c008_F from the public TCIA *PCa_Bx_3Dpathology* dataset.

| | |
|:---:|:---:|
| [<img src="docs/demo/cloud3d/thumb.png" width="420">](https://sungmanhong.github.io/Gaussian-Cloud-Morphomics-in-3D-Pathology/demo/cloud3d/?v=5) | [<img src="docs/demo/slices/blocks.png" width="420">](https://sungmanhong.github.io/Gaussian-Cloud-Morphomics-in-3D-Pathology/demo/slices/?v=5) |
| **[Gaussian cloud 3D viewer](https://sungmanhong.github.io/Gaussian-Cloud-Morphomics-in-3D-Pathology/demo/cloud3d/?v=5)** — all 24,557 nuclear Gaussians of the block from the final model as 3D ellipsoids; estimated Σ vs rendered Σ + αP, colour by compartment / aspect ratio / volume / orientation, cut planes, click a nucleus | **[Slice viewer](https://sungmanhong.github.io/Gaussian-Cloud-Morphomics-in-3D-Pathology/demo/slices/?v=5)** — original vs two-layer Gaussian scene, 57 virtual H&E, nuclear- or eosin-channel slices through the block |
| [<img src="docs/figures/fig_four_representations.png" width="420">](https://sungmanhong.github.io/Gaussian-Cloud-Morphomics-in-3D-Pathology/demo/volume/?v=5) | |
| **[3D volume explorer](https://sungmanhong.github.io/Gaussian-Cloud-Morphomics-in-3D-Pathology/demo/volume/?v=5)** — WebGL 2 ray-marching of the reconstructed two-channel volume; rotate, zoom inside the tissue, cut planes, virtual H&E or fluorescence | |

The volume explorer needs WebGL 2 (recent Chrome, Firefox, Edge or Safari); the Gaussian cloud viewer needs WebGL; the slice viewer needs no WebGL.

## Summary

Gaussian Cloud Morphomics represents every nucleus in a light-sheet 3D biopsy as a single anisotropic 3D Gaussian (μ, Σ, a): three scalars for the centre, six for the covariance that encodes size, shape and orientation, and one for the amplitude. A multi-head 3D HoVer network predicts these parameters in one forward pass, and a physics-aware observation model (Σ + αP, with P the specimen-specific, blindly estimated PSF covariance) lets the network learn the intrinsic nuclear shape while the rendering loss is matched to the optically blurred image. Training needs no manual nuclear annotations: it combines synthetic biopsies with mask-derived reference geometries, self-training on real images and a differentiable rendering loss. On synthetic biopsies from six training-excluded specimens the method reaches a detection F1 of 0.94 / 0.90 (narrower / broader nominal PSF group), an aspect-ratio error of 3.4 % and an orientation error of 2.5°, at 1.3 s per tile and roughly 23 MB per biopsy. On 118 prostate biopsies from 50 patients, 3D Gaussian shape features raise the recurrence-prediction AUC to 0.86 and discriminate high-grade Gleason patterns with an AUC of 0.75 (vs. 0.40 for position-only features).

[**Paper**](https://openreview.net/) (link to be added)

## Serving the project page locally

```bash
cd docs && python3 -m http.server 8000     # then open http://localhost:8000/
```

The demos fetch JSON, binary and image files, so they must be served over HTTP (opening `index.html` directly from disk will not load them). On GitHub the site is published with Pages, source *Deploy from a branch*, branch `main`, folder `/docs`.

## Data attribution

All images are from the public TCIA collection **PCa_Bx_3Dpathology** (open-top light-sheet microscopy of prostate biopsies, 118 cancer-containing biopsies from 50 patients), released under the [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) licence. Please cite the original study when using these data:

> Xie W., Reder N. P., Koyuncu C., Leo P., Hawley S., Huang H., Mao C., Postupna N., Kang S., Serafin R., et al. Prostate cancer risk stratification via nondestructive 3D pathology with deep learning-assisted gland analysis. *Cancer Research* 82(2):334–345, 2022.

Derived images on the project page and in the demos (block renderings, virtual sections, Gaussian clouds) are from biopsy c008_F and are likewise shared under CC BY 4.0.

## Licence

The project page and demo viewers (HTML/CSS/JavaScript) are released under the MIT licence (see [LICENSE](LICENSE)). Figures and data derived from TCIA PCa_Bx_3Dpathology: CC BY 4.0. The method's source code is not part of this repository.

## Citation

```bibtex
@misc{hong2027gaussiancloud,
  title     = {Gaussian Cloud Morphomics: Physics-Aware Nuclear Shape Recovery for Nondestructive 3D Histopathology},
  author    = {Hong, Sung man and Ahn, Sangjeong},
  year      = {2027},
  howpublished = {Submitted to Medical Imaging with Deep Learning (MIDL) 2027, under review},
  note      = {Project page: https://sungmanhong.github.io/Gaussian-Cloud-Morphomics-in-3D-Pathology/}
}
```
