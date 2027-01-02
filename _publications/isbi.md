---
title: "OpenEEG: Uncertainty-Aware Open Set Learning for EEG-Based Brain Disorders Diagnosis"
collection: publications
category: conferences
permalink: /publication/openeeg/
authors: 'Li Xue, <strong>Weikang Gu</strong>, Jiaming Yu, Xuemei Qiu, Tao Wu, Lifang Wei<sup><i class="far fa-envelope" aria-hidden="true"></i></sup>'
overview: '/image/openeeg.png'
date: 2026-04-11
venue: 'IEEE 23rd International Symposium on Biomedical Imaging'
venue_short: ' ISBI 2026'
venue_rank: 'EI'
paperurl: 'https://ieeexplore.ieee.org/document/11515523'
codeurl: 'coming-soon'
---
Deep learning models for EEG-based brain disorder diagnosis have shown promise, but their clinical utility is hampered by the restrictive closed-set assumption and an inability to quantify predictive uncertainty. This limitation leads to overconfident misclassifications of both unseen disorders and challenging known cases, posing significant safety risks. To address these issues, we propose OpenEEG, an uncertainty-aware open-set learning framework designed to simultaneously reject unknown disease categories and quantify the epistemic uncertainty of its predictions. OpenEEG integrates a Transformer backbone with a UA-Classifier based on evidential deep learning, which learns a Dirichlet distribution over class predictions to derive uncertainty scores. We validate our framework on multiple public EEG datasets under subjectindependent splits. The results demonstrate that OpenEEG substantially outperforms state-of-the-art methods in both closed-set classification and open-set detection. By enabling principled rejection of unknown and uncertain diagnoses, OpenEEG represents a critical step towards trustworthy and clinically deployable EEG-based diagnostic systems.

