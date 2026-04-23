# Awesome Graph-Agnostic Clustering [![Awesome](https://awesome.re/badge.svg)](https://awesome.re)

> A curated list of papers, code, and resources on **graph-agnostic clustering** —
> unsupervised clustering methods that work across graphs with arbitrary topology
> (homophilic or heterophilic), without assumptions baked into a single graph instance.

<p align="center">
  <a href="https://awesome.re"><img src="https://awesome.re/badge.svg" alt="Awesome" /></a>
  <img src="https://img.shields.io/badge/PRs-welcome-brightgreen.svg" alt="PRs welcome" />
  <a href="LICENSE"><img src="https://licensebuttons.net/p/zero/1.0/80x15.png" alt="CC0" /></a>
</p>

---

## 📖 What is Graph-Agnostic Clustering?

Classical deep graph clustering methods implicitly assume **homophily** — the property that
connected nodes share labels. When this assumption breaks down (heterophilic graphs,
mixed neighbourhoods, noisy connectivity), cluster-propagation pipelines degrade silently.

**Graph-agnostic clustering** seeks methods that remain robust across the full spectrum of
graph structures: homophilic, heterophilic, and everything in between. This list curates work
at and around that goal — including foundational GNN primitives, heterophilic GNNs, deep graph
clustering methods, and related topics in propagation, diffusion, and uncertainty.

---

## 📚 Contents

- [Graph-Agnostic Clustering](#graph-agnostic-clustering)
- [Heterophilic Graph Clustering](#heterophilic-graph-clustering)
- [Deep Graph Clustering](#deep-graph-clustering)
- [Heterophilic GNNs (Supervised)](#heterophilic-gnns-supervised)
- [Graph Structure Learning & Rewiring](#graph-structure-learning--rewiring)
- [Graph Diffusion & ODEs](#graph-diffusion--odes)
- [Label Propagation & Graph Self-Training](#label-propagation--graph-self-training)
- [Calibration & Uncertainty on Graphs](#calibration--uncertainty-on-graphs)
- [Multi-View Clustering](#multi-view-clustering)
- [Foundational GNN Primitives](#foundational-gnn-primitives)
- [Surveys & Benchmarks](#surveys--benchmarks)
- [Tools & Libraries](#tools--libraries)
- [Related Awesome Lists](#related-awesome-lists)
- [Contributing](#contributing)

---

## Graph-Agnostic Clustering

> Methods that explicitly aim to work across homophilic and heterophilic graphs.

- **Beyond Homophily: Reconstructing Structure for Graph-agnostic Clustering** · *Pan, Kang, ICML 2023* · [arxiv](https://arxiv.org/abs/2305.02931)
- **Provable Filter for Real-world Graph Clustering** · *Li et al., 2024* · [arxiv](https://arxiv.org/abs/2403.03666)
- **Diffusion-based Graph-agnostic Clustering** · *Xie, Yang, Wang, WWW 2025* · [doi](https://doi.org/10.1145/3696410.3714652)
- **Trustworthy Neighborhoods Mining: Homophily-Aware Neutral Contrastive Learning for Graph Clustering** · *Peng et al., 2025* · [arxiv](https://arxiv.org/abs/2512.15027)

---

## Heterophilic Graph Clustering

> Clustering methods designed for, or evaluated primarily on, heterophilic graphs.

- **Homophily-enhanced Structure Learning for Graph Clustering (HoLe)** · *Zhao et al., 2023* · [arxiv](https://arxiv.org/abs/2308.05309)
- **SiMilarity-Enhanced Homophily for Multi-View Heterophilous Graph Clustering (SMHGC)** · *Chen et al., 2024* · [arxiv](https://arxiv.org/abs/2410.03596)
- **Robust Graph Structure Learning under Heterophily** · *Xie, Chen, Kang, Neural Networks 2025* · [arxiv](https://arxiv.org/abs/2403.03659)
- **HeNCler: Node Clustering in Heterophilous Graphs via Learned Asymmetric Similarity** · *Achten et al., ICANN 2025* · [arxiv](https://arxiv.org/abs/2405.17050)
- **Disentangling Homophily and Heterophily in Multimodal Graph Clustering (DMGC)** · *Guo et al., ACM MM 2025* · [arxiv](https://arxiv.org/abs/2507.15253)

---

## Deep Graph Clustering

> General-purpose deep graph clustering methods that downstream graph-agnostic work builds on.

- **Graph Clustering with Graph Neural Networks (DMoN)** · *Tsitsulin, Palowitch, Perozzi, Müller, JMLR 2023* · [arxiv](https://arxiv.org/abs/2006.16904)
- **DGCluster: A Neural Framework for Attributed Graph Clustering via Modularity Maximization** · *Bhowmick, Kosan, Huang, Singh, Medya, AAAI 2024* · [arxiv](https://arxiv.org/abs/2312.12697)

---

## Heterophilic GNNs (Supervised)

> Supervised GNN methods addressing heterophily — a key backbone area for graph-agnostic work.

- **Beyond Homophily in Graph Neural Networks: Current Limitations and Effective Designs (H2GCN)** · *Zhu et al., NeurIPS 2020* · [arxiv](https://arxiv.org/abs/2006.11468)
- **Adaptive Universal Generalized PageRank Graph Neural Network (GPR-GNN)** · *Chien et al., ICLR 2021* · [arxiv](https://arxiv.org/abs/2006.07988)
- **Revisiting Heterophily for Graph Neural Networks** · *Luan et al., NeurIPS 2022* · [arxiv](https://arxiv.org/abs/2210.07606)
- **Understanding Heterophily for Graph Neural Networks** · *Wang, Guo, Yang, Wang, ICML 2024* · [arxiv](https://arxiv.org/abs/2401.09125)
- **Resurrecting Label Propagation for Graphs with Heterophily and Label Noise (R²LP)** · *Cheng et al., KDD 2024* · [arxiv](https://arxiv.org/abs/2310.16560)
- **Multi-Track Message Passing: Tackling Oversmoothing and Oversquashing via Preventing Heterophily Mixing** · *Pei et al., ICML 2024* · [paper](https://www.semanticscholar.org/paper/272330284)
- **Mitigating Oversmoothing Through Reverse Process of GNNs for Heterophilic Graphs** · *Park, Heo, Kim, ICML 2024* · [arxiv](https://arxiv.org/abs/2403.10543)

---

## Graph Structure Learning & Rewiring

> Methods that modify graph topology to improve downstream clustering / learning.

- **Understanding Over-Squashing and Bottlenecks on Graphs via Curvature** · *Topping et al., ICLR 2022* · [arxiv](https://arxiv.org/abs/2111.14522)
- **DiffWire: Inductive Graph Rewiring via the Lovász Bound** · *Arnaiz-Rodríguez et al., LoG 2022* · [arxiv](https://arxiv.org/abs/2206.07369)
- **Uncertainty-Aware Graph Structure Learning (UnGSL)** · *Zhao et al., WWW 2025* · [arxiv](https://arxiv.org/abs/2502.12618)

---

## Graph Diffusion & ODEs

> Continuous-time, diffusion, and ODE-based formulations of graph learning.

- **A Generalized Neural Diffusion Framework on Graphs (HiD-Net)** · *Li, Wang, Liu, Shi, AAAI 2024* · [arxiv](https://arxiv.org/abs/2312.08616)
- **Convection-Diffusion Equation: A Theoretically Certified Framework for Neural Networks (CDE)** · *Wang, Bao, Shi, IEEE TPAMI 2024* · [arxiv](https://arxiv.org/abs/2403.15726)
- **Graph ODEs and Beyond: A Comprehensive Survey** · *Liu et al., 2025* · [arxiv](https://arxiv.org/abs/2503.23167)

---

## Label Propagation & Graph Self-Training

> Propagation-based and pseudo-label approaches closely related to cluster propagation.

- **Learning with Local and Global Consistency** · *Zhou, Bousquet, Lal, Weston, Schölkopf, NeurIPS 2003* · [paper](https://proceedings.neurips.cc/paper/2003/hash/87682805257e619d49b8e0dfdc14affa-Abstract.html) &nbsp;`classic`
- **Predict then Propagate: Graph Neural Networks meet Personalized PageRank (APPNP)** · *Klicpera, Bojchevski, Günnemann, ICLR 2018* · [arxiv](https://arxiv.org/abs/1810.05997)
- **BANGS: Game-Theoretic Node Selection for Graph Self-Training** · *Wang, Liu, Medya, Yu, ICLR 2025* · [arxiv](https://arxiv.org/abs/2410.09348)

---

## Calibration & Uncertainty on Graphs

> Calibration, uncertainty estimation, and conformal prediction on graph models.

- **Confidence-based Graph Convolutional Networks for Semi-Supervised Learning** · *Vashishth, Yadav, Bhandari, Talukdar, AISTATS 2019* · [arxiv](https://arxiv.org/abs/1901.08255)
- **Towards Calibrated Deep Clustering Network** · *Jia, Cheng, Liu, Hou, ICLR 2025* · [arxiv](https://arxiv.org/abs/2403.02998)
- **Evidential Uncertainty Probes for Graph Neural Networks** · *Yu et al., AISTATS 2025* · [arxiv](https://arxiv.org/abs/2503.08097)
- **Residual Reweighted Conformal Prediction for Graph Neural Networks** · *Zhang et al., UAI 2025* · [arxiv](https://arxiv.org/abs/2506.07854)
- **Hierarchical Uncertainty-Aware Graph Neural Network** · *Hu et al., CIKM 2025* · [arxiv](https://arxiv.org/abs/2504.19820)

---

## Multi-View Clustering

> Related work on multi-view clustering methods relevant to multi-modal graph settings.

- **COPER: Correlation-Based Permutations for Multi-View Clustering** · *Eisenberg, Svirsky, Lindenbaum, ICLR 2025* · [arxiv](https://arxiv.org/abs/2402.16383)
- **ROLL: Robust Noisy Pseudo-label Learning for Multi-View Clustering with Noisy Correspondence** · *Sun et al., CVPR 2025* · [paper](https://openaccess.thecvf.com/content/CVPR2025/html/Sun_ROLL_Robust_Noisy_Pseudo-label_Learning_for_Multi-View_Clustering_with_Noisy_CVPR_2025_paper.html)

---

## Foundational GNN Primitives

> Core architectures that downstream graph-agnostic clustering work builds on.

- **Variational Graph Auto-Encoders (VGAE)** · *Kipf, Welling, 2016* · [arxiv](https://arxiv.org/abs/1611.07308)
- **Graph Attention Networks (GAT)** · *Veličković et al., ICLR 2018* · [arxiv](https://arxiv.org/abs/1710.10903)
- **Deep Graph Infomax (DGI)** · *Veličković et al., ICLR 2019* · [arxiv](https://arxiv.org/abs/1809.10341)
- **Simplifying Graph Convolutional Networks (SGC)** · *Wu et al., ICML 2019* · [arxiv](https://arxiv.org/abs/1902.07153)

---

## Surveys & Benchmarks

- **A Critical Look at the Evaluation of GNNs under Heterophily: Are We Really Making Progress?** · *Platonov, Kuznedelev, Diskin, Babenko, Prokhorenkova, ICLR 2023* · [arxiv](https://arxiv.org/abs/2302.11640) &nbsp;`benchmark critique`
- **The Heterophilic Graph Learning Handbook** · *Luan et al., 2024* · [arxiv](https://arxiv.org/abs/2407.09618) &nbsp;`survey`
- **Bridging Academia and Industry: A Comprehensive Benchmark for Attributed Graph Clustering (PyAGC)** · *Liu et al., 2026* · [arxiv](https://arxiv.org/abs/2602.08519) &nbsp;`benchmark`
- **Beyond the Academic Monoculture: A Unified Framework and Industrial Perspective for Attributed Graph Clustering** · *Liu et al., 2026* · [arxiv](https://arxiv.org/abs/2603.20829) &nbsp;`survey`

---

## Tools & Libraries

- [**PyTorch Geometric (PyG)**](https://pytorch-geometric.readthedocs.io/) — De-facto PyTorch GNN library.
- [**Deep Graph Library (DGL)**](https://www.dgl.ai/) — Multi-framework GNN library.
- [**NetworkX**](https://networkx.org/) — Graph creation, manipulation, and analysis in pure Python.
- [**Spektral**](https://graphneural.network/) — GNN library in TensorFlow / Keras.
- [**Open Graph Benchmark (OGB)**](https://ogb.stanford.edu/) — Diverse graph datasets across scales and domains.
- [**TUDataset**](https://chrsmrrs.github.io/datasets/) — Graph classification benchmark collection.

---

## Related Awesome Lists

- [GNNPapers](https://github.com/thunlp/GNNPapers) — Must-read GNN papers, maintained by THUNLP.
- [graph-based-deep-learning-literature](https://github.com/naganandy/graph-based-deep-learning-literature) — Extensive, venue-organised GNN bibliography.
- [awesome-graph-classification](https://github.com/benedekrozemberczki/awesome-graph-classification)
- [awesome-self-supervised-gnn](https://github.com/ChandlerBang/awesome-self-supervised-gnn)

---

## Contributing

Contributions are warmly welcomed. The list aims for depth over breadth — include a paper only
if it meaningfully advances understanding of graph-agnostic clustering, or directly supports it
as a prerequisite.

Entry format:

```markdown
- **Paper Title** · *First Author et al., Venue Year* · [arxiv](https://arxiv.org/abs/XXXX.XXXXX)
```

See [CONTRIBUTING.md](CONTRIBUTING.md) for full guidelines.

---

## License

[![CC0](https://licensebuttons.net/p/zero/1.0/88x31.png)](LICENSE)

To the extent possible under law, the maintainers have waived all copyright and related rights
to this list. See [LICENSE](LICENSE).

---

<p align="center">
  <sub>Maintained by <a href="https://github.com/Haili321">Haili Yuan</a> · PhD in Graph-Agnostic Clustering @ University of Warwick</sub>
</p>
