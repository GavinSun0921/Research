# MoSca: Local Literature Entry

Last updated: 2026-06-10

## Files

- `paper/mosca_cvpr2025.pdf`: CVPR 2025 camera-ready paper
- `supplementary/mosca_cvpr2025_supp.pdf`: CVPR 2025 supplementary
- `extracted/mosca_cvpr2025.txt`: mechanically extracted text from main paper
- `extracted/mosca_cvpr2025_supp.txt`: mechanically extracted text from supplementary
- `notes/paper-note.md`: structured deep-reading note

## Authoritative Sources

- CVF paper page: https://openaccess.thecvf.com/content/CVPR2025/html/Lei_MoSca_Dynamic_Gaussian_Fusion_from_Casual_Videos_via_4D_Motion_CVPR_2025_paper.html
- arXiv: https://arxiv.org/abs/2405.17421
- Project page: https://www.cis.upenn.edu/~leijh/projects/mosca/
- Official code: https://github.com/JiahuiLei/MoSca

Verified on 2026-06-10:
- Venue: CVPR 2025
- Official code repository active at https://github.com/JiahuiLei/MoSca
- arXiv v2 dated 2024-11-29

## SHA-256

```text
f6c50c2213f8e70159ed9d43c30781d356d203db8009b7c5f5d278cf98a19ed9  paper/mosca_cvpr2025.pdf
583a07e45e96ffe1dba9e267c3a25b7a013242ee29da00c49f8fcf3a0ff3beb8  supplementary/mosca_cvpr2025_supp.pdf
```

## Quick Summary

MoSca is a fully automatic 4D reconstruction system from monocular casual videos. It introduces Motion Scaffolds (MoSca) — a sparse graph of SE(3) node trajectories inspired by Embedded Deformation Graphs — that compactly encode scene motion. Gaussians from all timesteps are globally fused to the query time via Dual Quaternion Blending skinning. The system is pose-free: it jointly solves camera parameters via tracklet-based bundle adjustment. Key priors: 2D long-term tracks (BootsTAPIR), monocular depth, and epipolar error maps for foreground/background separation.

## Relation to Shape-of-Motion

MoSca and SoM are the two most direct prior works for dynamic Gaussian 4D reconstruction from monocular video. Key differences:
- MoSca is pose-free; SoM requires known poses
- MoSca uses EDG-style sparse node graph; SoM uses global shared SE(3) motion bases
- Both require masks (MoSca via epipolar error; SoM via Track-Anything)
- Both are discrete per-frame (no continuous-time)
- MoSca fuses ALL timesteps globally; SoM uses canonical frame
- MoSca reports per-scene DyCheck breakdown; SoM does not
