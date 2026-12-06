# Robust Camera-LiDAR 3D Perception Under Night and Adverse Conditions

Camera-LiDAR fusion 3D detector, hardened with diffusion low-light enhancement, stress tests and uncertainty estimation.

- Stack: PyTorch, OpenPCDet or MMDetection3D, BEV fusion, Hugging Face Diffusers
- Data: KITTI, nuScenes (has night and rain scenes), LOL for the enhancement module
- Status: not started

## Phases
1. Baseline fusion detector on KITTI / nuScenes-mini
2. Stress testing: night, noise, sensor dropout
3. Diffusion low-light enhancement module
4. Uncertainty estimation, ablations, write-up

Docs live in `docs/`. Plan changes go in `docs/changes.md`.
