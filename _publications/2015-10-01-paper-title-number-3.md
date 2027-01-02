---
title: "GPI-Net++: Gestalt-inspired bidirectional Parallel Interaction Network with inlier candidate expansion for robust point cloud registration"
collection: publications
category: manuscripts
permalink: /publication/gpinet++/
authors: '<strong>Weikang Gu</strong>, Mingyue Han, Li Xue, Heng Dong, Changcai Yang, Riqing Chen, Lifang Wei<sup><i class="far fa-envelope" aria-hidden="true"></i></sup>'
overview: '/image/gpinet1.png'
date: 2026-12-31
venue: 'Pattern Recognition'
venue_short: 'PR 2026'
venue_rank: 'CAS Rank Q1, Top, CCF-B, IF=9.1'
paperurl: 'https://www.sciencedirect.com/science/article/pii/S0031320326011404'
codeurl: 'https://github.com/gwk429/GPI-Net-plus'
---
Accurate identification of high-quality correspondences is essential for feature-based point cloud registration. However, relying solely on single-match associations to generate correspondences often yields a sparse set of inliers, which undermines the effectiveness of feature learning and fails to provide sufficient support for accurate transformation matrix estimation, particularly in low-overlap scenarios. Therefore, we propose a novel Gestalt-inspired bidirectional Parallel Interaction Network with inlier candidate expansion (GPI-Net++). It significantly increases the density and diversity of potential inliers, thereby promoting more effective feature interaction. Specifically, we introduce an Inlier Candidate Expansion (ICE) strategy, which leverages mutual top-$k$ nearest neighbor matching to substantially improve inlier coverage in overlapping regions.
To further refine the representation, an Orthogonal Integration (OI) strategy based on a projection mechanism is proposed to reduce redundancy and generate a compact and consistent structure from the candidate correspondences. 
Meanwhile, we incorporate a Dual-axis Attention Mining (DAM) block to extract geometric features from correspondences by exploring complementary information from correspondences and feature channels.
Additionally, a Dual-path Multi-Granularity parallel interaction aggregation (DMG) block adopts a coarse-to-fine and fine-to-coarse strategy to promote cross-granularity feature interaction. Extensive experiments on various challenging tasks demonstrate better performance of our GPI-Net++ in comparison to existing methods.
