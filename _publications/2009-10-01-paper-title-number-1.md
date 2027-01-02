---
title: "Reliability-Aware Temporal Multimodal Fusion of LiDAR and 4D Radar for Adverse-Weather 3D Object Detection"
collection: publications
category: conferences
excerpt: 'Robust 3D object detection under adverse weather conditions is critical for safe autonomous driving. Weather-robust 4D Radar can effectively mitigate challenges such as the loss of foreground points that occur with LiDAR under adverse weather conditions. Nevertheless, 4D Radar suffers from limitations such as low resolution, which makes LiDAR and 4D Radar fusion still struggle to fully observe targets under adverse weather conditions in individual frames. To address the limitations of individual observations, this work presents the first multi-frame temporal information fusion for LiDAR-4D Radar 3D object detection in adverse weather. However, multi-frame temporal fusion of LiDAR and 4D Radar in adverse weather faces two key challenges: the accumulation of temporal noises and unreliable historical observations. Consequently, naive temporal fusion of LiDAR and 4D Radar brings little or no gain and can even underperform the single-frame baseline. To address these challenges, we propose TMF, a multi-frame temporal fusion framework for adverse-weather 3D object detection. First, instead of treating all frames as equally valid evidence, the Temporal Radar Denoising (TRD) block performs reliability-aware temporal reweighting, discounting clutter at aggregation time so that noise no longer accumulates across frames. Subsequently, the Radar-Guided Temporal Compensation (RGTC) block performs sparsity-guided cross-modal retrieval, querying historical LiDAR features where 4D Radar reveals missing observations, and the Degradation-aware Gated Prior Fusion (DGPF) block gates the retrieved features against the current frame to focus on the important information. Extensive experiments on the K-Radar dataset demonstrate the effectiveness of TMF under adverse weather conditions, achieving an average 
 gain of 6.49% over the original L4DR in adverse weather.'
date: 2027-04-30
venue: 'Fifteenth International Conference on Learning Representations (ICLR 2027, CCF-A)'
slidesurl: '[https://academicpages.github.io/files/slides1.pdf](https://arxiv.org/abs/2612.41717)'
<!-- bibtexurl: 'https://academicpages.github.io/files/bibtex1.bib' -->
citation: '@misc{tmf,
      title={Reliability-Aware Temporal Multimodal Fusion of LiDAR and 4D Radar for Adverse-Weather 3D Object Detection}, 
      author={<strong>Weikang Gu</strong>, Hongwei Lin, Xiaolu Chen, Xun Huang, Zhihong Liu, Chenglu Wen, and Cheng Wang},
      year={2026},
      eprint={2612.41717},
      archivePrefix={arXiv},
      primaryClass={cs.CV},
      url={https://arxiv.org/abs/2612.41717}, 
}'
---
The contents above will be part of a list of publications, if the user clicks the link for the publication than the contents of section will be rendered as a full page, allowing you to provide more information about the paper for the reader. When publications are displayed as a single page, the contents of the above "citation" field will automatically be included below this section in a smaller font.
