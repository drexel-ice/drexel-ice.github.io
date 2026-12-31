---
layout: page
title: Hardware Security Vulnerabilities in Heterogeneous 3-D Integrated Circuits
dropdown_label: Heterogeneous 3-D IC Security
dropdown_children:
  - title: Physical Side-Channel Vulnerabilities
    permalink: /3d-physical-security/
  - title: 3-D NoC Security
    permalink: /3d-noc-security/
permalink: /projects/3d-security/
description: Characterizing security risks introduced by heterogeneous integration and developing security-aware design methodologies for three-dimensional integrated circuits.
img: assets/img/projects/3d-security/heterogeneous-integration.png
importance: 4
category: active
research_area: hardware-security
toc:
  sidebar: left
---

Heterogeneous three-dimensional integrated circuits (3-D ICs) combine dies fabricated at different technology nodes or with different functional capabilities within a single vertical stack. This approach provides opportunities to improve performance, energy efficiency, integration density, and functionality. However, it also introduces security challenges associated with physical proximity, inter-die communication, and the integration of dies from manufacturing facilities with different levels of trust.

Research at the ICE Laboratory investigates these vulnerabilities and develops design methodologies that account for the trustworthiness of heterogeneous components. The objective is to preserve the advantages of heterogeneous integration while limiting the opportunities for malicious circuitry to observe or disrupt system operation.

<div class="row justify-content-sm-center">
  <div class="col-sm-12 mt-3 mt-md-0">
    {% include figure.liquid path="assets/img/projects/3d-security/heterogeneous-integration.png" alt="Three stacked integrated circuits illustrating homogeneous integration, process-node heterogeneity, and functional heterogeneity." title="Configurations of 3-D integrated circuits" class="img-fluid rounded z-depth-1" zoomable=true %}
  </div>
</div>
<div class="caption">
  Homogeneous, process-node heterogeneous, and functionally heterogeneous 3-D IC configurations (Aversa and Savidis, GLSVLSI 2024).
</div>

## Research directions

### Physical side-channel vulnerabilities

The close physical proximity of stacked dies creates coupling mechanisms that are not captured by an analysis of logical interfaces alone. Our GLSVLSI 2024 research examines the feasibility of non-invasive electromagnetic sensing across adjacent dies and the implications of local energy harvesting for the detection of malicious circuitry. The study motivates security analysis that considers the physical as well as the logical interactions between dies.

→ **[Physical Side-Channel Vulnerabilities in Heterogeneous 3-D ICs]({{ '/3d-physical-security/' | relative_url }})**

### Security-aware routing in 3-D networks-on-chip

Communication in a heterogeneous 3-D network-on-chip (NoC) can traverse dies that differ in both performance and manufacturing trust. Our research explores how routing decisions can limit the traversal of potentially compromised resources by sensitive packets while preserving the performance benefits of heterogeneous integration. Published work on priority-based routing is complemented by ongoing research on packet exposure-aware routing.

→ **[Security-Aware Routing in Heterogeneous 3-D Networks-on-Chip]({{ '/3d-noc-security/' | relative_url }})**

## Research perspective

These projects address distinct security mechanisms. Physical side channels arise from interactions between neighboring dies even in the absence of intentional communication; routing security addresses the resources through which packets are transmitted. Both motivate incorporating security into the architectural and physical design decisions made during heterogeneous integration. Routing countermeasures should not be interpreted as mitigation of electromagnetic side channels.

## Selected publications

- A. Aversa and I. Savidis, [Harnessing Heterogeneity for Targeted Attacks on 3-D ICs](https://doi.org/10.1145/3649476.3660385), GLSVLSI, 2024.
- A. Aversa, H. I. Reefat, N. Karimi, and I. Savidis, [Avoiding Malicious Nodes of a 3-D NoC with Security-Aware Priority-Based Routing](https://doi.org/10.1145/3716368.3735242), GLSVLSI, 2025.

Research contact: [Alec Aversa]({{ '/team/alec-aversa/' | relative_url }}) · [All laboratory publications]({{ '/publications/' | relative_url }})
