---
title: 'EgoIDK: Benchmarking Abstention under Missing Visual Evidence in Egocentric Videos'
authors: Davide Berasi, Luca Zanella, Yongqin Xian, Alessio Tonioni, Elisa Ricci, Massimiliano Mancini
collection: publications
permalink: /publication/egoidk-benchmarking-abstention-under-missing-visual-evidence-in-egocentric-videos
excerpt: 'Video question answering typically assumes that every question can be answered. However, egocentric videos often violate this assumption: wearable cam...'
date: 2026-12-22
venue: ArXiv
paperurl: https://arxiv.org/pdf/2612.11598.pdf
citation: 'Davide Berasi, Luca Zanella, Yongqin Xian, **Alessio Tonioni**, Elisa Ricci, Massimiliano Mancini. "EgoIDK: Benchmarking Abstention under Missing Visual Evidence in Egocentric Videos." ArXiv, 2026.'
pubtype: review
---

## Abstract

Video question answering typically assumes that every question can be answered. However, egocentric videos often violate this assumption: wearable cameras leave relevant details out of frame, occluded, or blurred, so a reliable assistant must abstain rather than guess. Yet existing benchmarks ignore such naturally unanswerable cases, and instead construct unanswerability through false premises or synthetic manipulations. We identify an overlooked source of naturally missing evidence in the #unsure tags that Ego4D narrators used to mark visual details they could not identify. Using this signal, we introduce EgoIDK, a benchmark of 490 videos with human-verified questions about real events, balanced between answerable and unanswerable cases, and annotated with reasons for unanswerability. Across 18 multimodal models, the best open model abstains on fewer than half of unanswerable questions, and even the strongest proprietary model answers nearly one in four. In contrast, models easily reject false premises, highlighting how existing benchmarks overestimate abstention. Neither model scale, reasoning, nor larger input budget closes the gap, leaving abstention under missing visual evidence an open challenge. The benchmark and code are public.

| [Paper](https://arxiv.org/pdf/2612.11598.pdf) |
