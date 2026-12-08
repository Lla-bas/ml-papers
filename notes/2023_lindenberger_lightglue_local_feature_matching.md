---
title: "LightGlue: Local Feature Matching at Light Speed"
authors: "Lindenberger et al."
year: 2023
venue: "ICCV"
url: "https://openaccess.thecvf.com/content/ICCV2023/papers/Lindenberger_LightGlue_Local_Feature_Matching_at_Light_Speed_ICCV_2023_paper.pdf"
date_read: 2026-12-05
---

# LightGlue: Local Feature Matching at Light Speed
![alt text](image-5.png)

LightGlue predicts a partial assignment between two sets of local features extracted from images A and B. It improves SuperGlue's design to become faster, more accurate, and much easier to train (2 GPU-days vs 7+ days for pre-training), serving as a drop-in replacement for local feature matchers in latency-sensitive pipelines like SLAM.

LightGlue is **adaptive to the difficulty of each image pair**: easy pairs exit after only a few layers, while unmatchable points are pruned early.

### Architecture
LightGlue consists of a stack of L identical layers (each with self-attention and cross-attention), a per-layer confidence classifier, and a lightweight matching head.

- **Rotary Positional Encoding (RoPE)**: SuperGlue used absolute positional encoding fused once at the input (which deeper layers tend to forget), LightGlue injects relative 2D positions via rotary embeddings at every self-attention layer.

- **Bidirectional cross-attention**: Computes only keys so the attention score matrix is symmetric and computed once for both `A ← B` and `B ← A`, cutting cross-attention compute by 2×.

- **Lightweight matching head**: Replaces SuperGlue Sinkhorn optimal transport + dustbin with: a pairwise similarity matrix and a per-point matchability score. It is faster, gives cleaner gradients, and runs and supervise at every layer.

- **Adaptive depth**: After each layer, a compact MLP predicts a confidence score `c` for each point. Inference halts early once a sufficient fraction `α` of points are confident.

![alt text](image-7.png)

- **Adaptive width**: Points that are both confident and unmatchable are discarded from subsequent layers, reducing the quadratic cost of attention without hurting accuracy.

![alt text](image-6.png)

### Conclusion
LightGlue combines modern Transformer improvements, confidence-based early exit and point pruning to provide a faster, more accurate and easier to train plug-and-play replacement for SuperGlue.

## Citation
```bibtex
@article{lindenberger2023lightglue,
  title   = {LightGlue: Local Feature Matching at Light Speed},
  author  = {Philipp Lindenberger and Paul-Edouard Sarlin and Marc Pollefeys},
  year    = {2023},
  journal = {ICCV},
  url     = {https://openaccess.thecvf.com/content/ICCV2023/papers/Lindenberger_LightGlue_Local_Feature_Matching_at_Light_Speed_ICCV_2023_paper.pdf}
}
```
