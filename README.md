<div align="center">

  <h1>L2MTrack</h1>

  <p><strong>Listen to Motion: Evidence-Gated Temporal Priors for Underwater Visual Object Tracking</strong></p>

  <p>Lingfeng Chen¹ · Yunong Wang¹ · Shibo Lu¹ · Zhihan Xu² · Yuanxin Xu¹*</p>

  <p>¹ Zhejiang University · ² Xi'an Jiaotong-Liverpool University</p>

  <p>
    <a href="https://github.com/L1ngfengChen/L2MTrack">
      <img src="https://img.shields.io/badge/GitHub-Repository-181717?style=flat-square&logo=github" alt="GitHub Repository">
    </a>
  </p>

  <p><em>Underwater Object Tracking · Single Object Tracking · Parameter-Efficient Fine-Tuning</em></p>

</div>

<p align="center">
  <img src="assets/figures/overview.png" alt="L2MTrack framework overview" width="100%">
</p>

> **L2MTrack** restores the missing state-transition term inside a one-stream tracker. A Mamba motion model and an innovation-driven gate inject temporal evidence directly into encoder attention, while **γ-LoRA** adapts the frozen backbone on a per-sample basis.

---

## Overview

One-stream trackers match the target template against each video frame independently. In underwater scenes crowded with visually similar conspecifics, this likelihood-only decision can commit to the wrong individual and become irreversible.

L2MTrack addresses this problem by introducing a **Gated Temporal Prior (GTP)**. Rather than re-ranking predictions after the response has been formed, GTP shapes the encoder response during matching through:

- **Motion Tokens** that carry trajectory context into the encoder.
- A spatial **Motion Bias** that favors positions consistent with the predicted target state.
- An **innovation-based gate** that controls how strongly the temporal prior is injected.

The same innovation statistics drive **γ-LoRA**, which dynamically rescales low-rank adaptations for each input sample. L2MTrack is instantiated on two base trackers, **L2MTrack-OS** and **L2MTrack-AR**, and achieves state-of-the-art performance on multiple underwater tracking benchmarks.

## Motivation

Without a state-transition constraint, a multimodal response can harden into an incorrect decision. Once the tracker switches to a similar distractor, later frames provide evidence around the wrong location, making the error difficult to correct.

<p align="center">
  <img src="assets/figures/motivation.png" alt="Motivating example showing target drift without a transition constraint and stable tracking with GTP" width="90%">
</p>

*On visually ambiguous underwater sequences, the injected temporal prior keeps the response on the intended target instead of committing to a nearby conspecific.*

## Method

### 1. Gated Temporal Prior (GTP)

GTP reads the recent bounding-box history and predicts the next target state with a compact **Mamba motion model**. Prediction residuals are whitened by their rolling uncertainty to form innovation statistics, which measure how consistent the trajectory is with the motion model.

These statistics control two complementary injection paths:

- **Motion Tokens** provide trajectory context at the encoder input and at intermediate depth.
- **Spatial Motion Bias** reweights attention logits around the predicted target state.

The prior therefore acts **inside the encoder while the response is being formed**, rather than as post-processing.

### 2. γ-LoRA

γ-LoRA uses the same innovation evidence to modulate the scale of LoRA updates for each sample. The backbone remains frozen, and only the GTP modules and adapters are trained.

This design surpasses full fine-tuning while training only **7.24M parameters**.

<p align="center">
  <img src="assets/figures/gtp.png" alt="Detailed architecture of the Gated Temporal Prior and gamma-LoRA" width="100%">
</p>

<details>
<summary><b>Attention visualization: with vs. without GTP</b></summary>
<p align="center">
  <img src="assets/figures/attention.png" alt="Attention heatmaps showing that GTP concentrates attention on the intended target" width="100%">
</p>
</details>

## Results

L2MTrack is evaluated on **HUT290**, **UVOT400**, and **WebUOT-1M** under the standard one-pass protocol. All values below are AUC percentages; higher is better.

| Method | HUT290 | UVOT400 | WebUOT-1M |
|---|---:|---:|---:|
| OSTrack | 48.29 | 59.96 | 56.21 |
| ARTrack | 53.61 | 64.99 | 60.12 |
| PUTrack | 59.39 | 67.18 | 63.67 |
| L2MTrack-OS | 55.47 | 65.93 | 63.80 |
| **L2MTrack-AR** | **60.29** | **72.14** | **66.45** |

**Highlights**

- L2MTrack-AR achieves the best **AUC, precision, and normalized precision** on all three benchmarks.
- On UVOT400, L2MTrack-AR improves over PUTrack by **4.96 AUC points**.
- On WebUOT-1M, L2MTrack-AR improves over PUTrack by **2.78 AUC points**.
- L2MTrack-OS remains highly competitive while using a lighter OSTrack backbone.

## Qualitative Results

The following examples cover full occlusion, similar distractors, low visibility, camouflage, and fast motion. The two L2MTrack variants preserve the intended target more reliably when appearance evidence becomes ambiguous.

<p align="center">
  <img src="assets/figures/qualitative.png" alt="Qualitative comparison of L2MTrack and existing underwater trackers on WebUOT-1M" width="100%">
</p>

## Raw Results

> **The raw results of L2MTrack will be made publicly available after the paper is accepted and published.**
>
> L2MTrack 的原始结果数据将在论文接收并发表后公开发布。

This repository will be updated with the raw results upon acceptance and publication.

## Citation

Citation details and BibTeX will be added after the paper is accepted.
