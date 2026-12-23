---
title: 'PREP: Predictive Polymorphic Memory for Long-form Egocentric Videos'
authors: Lorenzo Venturoli, Nikola Popovic, Alessio Tonioni, Yongqin Xian, Luc Van Gool, Federico Tombari, Danda Pani Paudel
collection: publications
permalink: /publication/prep-predictive-polymorphic-memory-for-long-form-egocentric-videos
excerpt: Long-form memory is crucial for egocentric video understanding and its applications in augmented reality and robotics, since questions often hinge on ...
date: 2026-12-22
venue: ArXiv
paperurl: https://arxiv.org/pdf/2611.37686.pdf
citation: 'Lorenzo Venturoli, Nikola Popovic, **Alessio Tonioni**, Yongqin Xian, Luc Van Gool, Federico Tombari, Danda Pani Paudel. "PREP: Predictive Polymorphic Memory for Long-form Egocentric Videos." ArXiv, 2026.'
pubtype: review
---

## Abstract

Long-form memory is crucial for egocentric video understanding and its applications in augmented reality and robotics, since questions often hinge on what happened, who was involved, when, and where, minutes or hours earlier. However, existing memory methods are too specialized. Episodic methods lose visual and spatial detail, while spatial methods ignore events and time. None holistically outperforms a general-purpose vision-language model (VLM), and most cannot process streaming video or require hundreds of megabytes per hour. We propose PREP, a streaming memory framework with two branches. The polymorphic branch organizes memory as an evolving tree of concepts, from one-time events to abstract routines. The predictive branch poses challenges about incoming frames, answers them from memory, and forwards the results to the polymorphic branch, which incorporates missing information or reinforces existing knowledge. Built entirely from training-free VLM agents, PREP achieves state-of-the-art results on five episodic and spatial egocentric benchmarks, runs on streaming video in real time, and uses under 1MB/hour of storage. Our analysis shows that PREP retrieves correct evidence more often than competing methods, while nodes summarizing recurring patterns improve accuracy and efficiency. Project page: http://prep.insait.ai.

| [Paper](https://arxiv.org/pdf/2611.37686.pdf) |
