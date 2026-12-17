---
title:          RVCBench Benchmarking the Robustness of Voice Cloning Across Modern Audio Generation Models  
date:           2026-12-10 00:01:00 +0800
selected:       true
pub:            "NeurIPS DB Track"
# pub_pre:        "Submitted to "
# pub_post:       'Under review.'
pub_last:       '<span class="badge badge-pill badge-custom badge-warning">Poster</span>'
pub_date:       "2026"

abstract: >-
        Modern voice cloning, also known as zero-shot text-to-speech (TTS), can synthesize speech that closely matches a target speaker from only seconds of reference audio, enabling applications such as personalized speech interfaces and dubbing. In practice, these systems often face noisy reference audio, imperfect text prompts, multilingual and long-form generation, post-processing, and adversarial perturbations, all of which can weaken robustness. Despite rapid progress in codec-token language models and diffusion-based TTS, robustness under realistic deployment shifts remains underexplored. This paper introduces RVCBench, a comprehensive dataset and benchmark for evaluating robustness in voice cloning. RVCBench provides task-aligned tests covering controlled text-audio pairing, multilingual and long-form scenarios, expressive prompts, post-processing conditions, and passive or proactive audio perturbations. Across 18 robustness evaluations, 225 speakers, and 14,370 utterances, RVCBench supports unified evaluation of input sensitivity, generation stability, output resilience, perturbation robustness, speaker similarity, and deepfake detectability. We evaluate 18 representative open-source voice cloning models and reveal systematic vulnerabilities in content consistency, speaker similarity, long-form stability, post-processing resilience, adversarial robustness, and detector-facing separability. We release the code and dataset to support reproducible evaluation and future research on robust voice cloning, speech synthesis, and audio generation. 
cover:          assets/images/covers/RVCBench.png
authors:
  - Ruinan Jin*
  - Xinting Liao*†
  - Hanlin Yu
  - Deval Pandya
  - Xiaoxiao Li
  
has_eq_contrib:
  true
links:
  Code:  https://github.com/Nanboy-Ronan/RVCBench
  Paper: https://openreview.net/pdf?id=ByGhl9qdO1
#  Poster: assets/images/poster/icml2024-ws.jpeg
  Cite: assets/bibtex/rvcben.bib
---
