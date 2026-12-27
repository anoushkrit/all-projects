# Talk2Point

_Feb - May 2024_

Text-guided editing of 3D point clouds, made more granular and region-specific.

## Approach

- Modified the tokenization of ChangeIt3D, using the ShapeTalk dataset, to learn more granular patch embeddings for text-based point cloud reconstruction.
- SDFusion is used to reconstruct point clouds from scratch.

**Stack:** Python, PyTorch, Open3D
