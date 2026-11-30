---
title: "Attention Is All You Need"
authors: "Vaswani et al."
year: 2017
venue: "NeurIPS"
url: "https://arxiv.org/pdf/1706.03762.pdf"
date_read: 2026-11-27
---

# Attention Is All You Need

The Transformer was the first sequence transduction model based entirely on self-attention, enabling parallelized training across sequence positions.

## Takeaways

It uses multi-head self-attention built on Scaled Dot-Product Attention. Scaling dot products by `1/sqrt(d_k)` prevents large magnitudes from pushing softmax into regions with vanishing gradients, while multiple heads let the model attend to different representation subspaces at once.

Positional encodings (matching $d_{\text{model}}$ and added element-wise to token embeddings) inject sequence order, since self-attention has no notion of position (permutation-invariant).

## Citation
```bibtex
@article{vaswani2017attention,
  title   = {Attention Is All You Need},
  author  = {Ashish Vaswani and Noam Shazeer and Niki Parmar and Jakob Uszkoreit and Llion Jones and Aidan N. Gomez and Lukasz Kaiser and Illia Polosukhin},
  year    = {2017},
  journal = {NeurIPS},
  url     = {https://arxiv.org/pdf/1706.03762.pdf}
}
```
