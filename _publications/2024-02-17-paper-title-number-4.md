---
title: "G-GTNet: Gestalt-inspired graph transformer network for robust point cloud registration"
collection: publications
category: manuscripts
permalink: /publication/g-gtnet/
authors: '<strong>Weikang Gu</strong>, Mingyue Han, Li Xue, Jiaming Yu, Heng Dong, Changcai Yang, Riqing Chen, Lifang Wei<sup><i class="far fa-envelope" aria-hidden="true"></i></sup>'
overview: '/image/ggtnet.png'
date: 2025-11-04
venue: 'Knowledge-Based Systems'
venue_short: 'KBS 2025'
venue_rank: 'CAS Rank Q1, Top, CCF-C, IF=8.0'
paperurl: 'https://www.sciencedirect.com/science/article/pii/S0950705125014893'
codeurl: 'https://github.com/gwk429/G-GTNet'
---
Removing outliers is of paramount importance in the process of feature-based point cloud registration. However, it is still extremely challenging due to the high proportion of outliers, and the estimation of the accurate transmission matrix depends on the distribution of the inliers. The effective extraction of contextual information (local view) and the acquisition of full structural information (global view) influence the identification of inliers. Inspired by Gestalt principles in handling local and global relationships, we propose a Gestalt-inspired Graph Transformer Network (G-GTNet) for robust point cloud registration. G-GTNet extracts broader and more reliable contextual information while effectively aggregating both local and global features. Specifically, adhering to Gestalt principles, we design a multi-granularity aggregation (MGA) block that refines feature maps through a cascaded expanding path to acquire contextual details and promote information exchange among correspondences. In addition, to establish a consensus mechanism between local and global information, we introduce a global consensus attention (GCA) block. Similarly, the GCA follows Gestalt principles to optimally integrate local details and information about global structure, which allows it to gather information on a larger scale. 
Furthermore, a dependable seed selection (DSS) block is designed to filter out reliable and evenly distributed correspondences by distinguishing outliers and inliers more efficiently. Extensive experiments demonstrate that G-GTNet achieves better performance than state-of-the-art methods. It exhibits competitive performance and robustness in both outlier removal and pose estimation tasks across various public datasets with diverse feature descriptors. Notably, our proposed G-GTNet achieves an RR of 84.36\% on the 3DMatch using FPFH descriptor, surpassing SC2-PCR by 1.33%.
