---
title: "SuperGlue: Learning Feature Matching with Graph Neural Networks"
authors: "Sarlin et al."
year: 2020
venue: "CVPR"
url: "https://arxiv.org/pdf/1911.11763v2.pdf"
date_read: 2026-12-05
---

# SuperGlue: Learning Feature Matching with Graph Neural Networks
![alt text](image-1.png)

SuperGlue combines Graph Neural Networks (deep learning) and Optimal Transport (classical optimization) to perform Local Feature Matching as part of a Simultaneous Localization and Mapping (SLAM) pipeline.

Inside SLAM, SuperGlue acts as the middle-end matcher between the Detector & Descriptor front-end and the back-end Optimizer.

In front-end keypoint detection and local description, the best results were achieved using SuperPoint (CNN), as opposed to SIFT and ORB.

The GNN alternates between self-attention, to aggregate spatial context within the same image, and cross-attention, to compare candidate matches across both views.

### Architecture
![alt text](image-2.png)
SuperGlue is made up of two major components:
- Attentional GNN: uses a keypoint encoder to map keypoint positions and their descriptors into a single vector, and then uses alternating self and cross attention layers to create more powerful representations.
![alt text](image-4.png)
- Optimal matching layer: creates an M x N score matrix, augments it with dustbins, then finds the optimal partial assigment using the Sinkhorn algorithm.

### Conclusion
SuperGlue demonstrates the power of attention-based graph neural networks for local feature matching.

SuperGlue achieves significant performance improvement over existing approaches and can run in real time.

## Citation
```bibtex
@article{sarlin2020superglue,
  title   = {SuperGlue: Learning Feature Matching with Graph Neural Networks},
  author  = {Paul-Edouard Sarlin and Daniel DeTone and Tomasz Malisiewicz and Andrew Rabinovich},
  year    = {2020},
  journal = {CVPR},
  url     = {https://arxiv.org/pdf/1911.11763v2.pdf}
}
```
