# 1. Initiation

- Title: Robust Camera-LiDAR 3D Perception Under Night and Adverse Conditions
- Goal: Camera-LiDAR fusion 3D detector, hardened with diffusion low-light enhancement, stress tests and uncertainty estimation.
- Stack: PyTorch, OpenPCDet or MMDetection3D, BEV fusion, Hugging Face Diffusers
- Data: KITTI, nuScenes (has night and rain scenes), LOL for the enhancement module
- Main risk: Training cost and diffusion speed. Phase 1 must stand alone as a finished project.

## Phases
1. Baseline fusion detector on KITTI / nuScenes-mini
2. Stress testing: night, noise, sensor dropout
3. Diffusion low-light enhancement module
4. Uncertainty estimation, ablations, write-up

## Out of scope
- (fill in)

## Success criteria
- (fill in, with numbers)
