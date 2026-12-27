---
layout: page
title: PhD Project
permalink: /projects/phd/
back_url: /projects/
back_text: All projects
description: >
  Davide Cortinovis's PhD project at the University of Trento: how action
  shapes the organization of object representations in visual cortex and in
  artificial neural networks.
---


<p class="meta">University of Trento · Center for Mind/Brain Sciences · 2021–2025 · Supervised by Stefania Bracci</p>

### Action-related organization of object representations in human visual cortex and topographic models

Our brain is rich in topographic maps, from the orientation-selective pinwheels in primary visual cortex, to the tonotopic maps in auditory cortex and the body-part organization of motor cortex. In occipitotemporal cortex (OTC), objects are also laid out along a few spatial principles: there are areas selective for faces, bodies and scenes, and broader maps that separate animate from inanimate things, and big objects from small ones. Visual cortex is also divided into multiple streams, each with a distinct computational goal: a ventral stream proposed to support mainly object recognition, and a lateral stream proposed to support interaction with objects. In my work, I proposed that, to understand how object responses are organized in OTC, we need to introduce a novel dimension: action. This dimension depends on how our body parts interact with distinct objects, and is independent of canonical dimensions such as shape, animacy and real-world size.

Recently, topographic artificial neural networks have been proposed as models of the spatial organization of visual cortex. In my work, I always compare the organization of these biologically inspired models with that of visual cortex, to reveal what they capture and where they still fall short of explaining the brain.

### Action topography in visual cortex and topographic deep neural networks

This study provides direct evidence for an action-related topographic dimension in visual cortex. Using fMRI, I showed participants images of body parts and inanimate objects (controlled for shape) that differ in how much they afford action. The left lateral OTC showed a smooth gradient for action: the extent of the clusters responding to each object category, and their functional selectivity, are directly related to the amount of action information that category conveys. Hands and tools, the end-effectors we use to act on the environment, showed the largest clusters, which partially overlapped. Bodies and manipulable objects, which carry an intermediate level of action information, showed smaller clusters and weaker selectivity, and faces and scenes, with little to no action information, showed none. This effect was specific to left lateral OTC: ventral cortex and the right hemisphere were instead organized mainly by animacy. Object responses within topographic networks were divided only by animacy, with no action-related organization.

<figure class="page-figure">
  <a href="{{ site.baseurl }}/img/projects/action-topography-tdann.png" target="_blank" rel="noopener"><img src="{{ site.baseurl }}/img/projects/action-topography-tdann.png" alt="Left: schematic of left lateral occipitotemporal cortex with overlapping clusters for tools, manipulable objects, hands and bodies, and an arrow marking the action gradient. Right: a sheet of units from a topographic neural network, split into an inanimate half and an animate half." loading="lazy"></a>
  <figcaption>Left: in left lateral occipitotemporal cortex, clusters for tools, manipulable objects, hands and bodies follow an action gradient (schematic; positions approximate). Right: in a topographic deep neural network (TDANN), units are organized by animacy only, with no action-related organization (schematic).</figcaption>
</figure>

<p class="link-row"><a href="https://www.nature.com/articles/s41467-025-67855-6">Paper · Nature Communications, 2025</a></p>

### Object dimensions underlying food responses in visual cortex

Two brain areas respond selectively to food, one ventral and one lateral. Across two fMRI experiments, I found that ventral food responses track surface properties such as colour and the statistics of food arranged in groups, while lateral food responses align with action properties that food shares with other graspable objects. Topographic networks also formed two clusters of food-selective units, which separated by how they responded to groups of items.

<p class="link-row"><a href="https://www.biorxiv.org/content/10.64898/2026.08.24.746622v1">Preprint · bioRxiv, 2026</a></p>

### Characterizing response profiles in body-, hand- and tool-selective visual cortex with brain encoding models

In this study, we collected hours of fMRI data from three participants, identified areas that responded selectively to whole bodies, hands and tools, and used these data to train encoding models. We then tested the encoding models on millions of novel images and probed their functional responses.

First, our functional selectivity analysis confirms that body-, hand- and tool-selective areas in visual cortex are separable and highly selective for their preferred category.

Second, the encoding models allowed us to generalize these results: even when tested with millions of novel images, the models trained on these areas recovered the expected selectivity. For example, the model of a hand-selective area responded strongly to hands and less to other object categories, including other body parts.

Third, and most importantly, we tested for functional differences between areas that respond to the same category: why do we have more than one hand-selective area? By exploiting the encoding models, we found dissociable responses from models trained on different hand and tool areas across visual cortex.

The code is available on [OSF](https://osf.io/7r9tv/overview). You can also download our encoding models and play around with them in MATLAB, testing their responses to any images you like!

<p class="link-row"><a href="https://www.biorxiv.org/content/10.64898/2026.04.09.717525v1.abstract">Preprint · bioRxiv, 2026</a></p>

<p class="link-row">
  <a href="https://iris.unitn.it/bitstream/11572/483110/1/PhD_Thesis_Cortinovis.pdf">Read the thesis (PDF)</a>
  <a href="https://direct.mit.edu/jocn/article/37/3/515/125486">Related: Tool representations in human visual cortex · J Cogn Neurosci, 2025</a>
</p>
