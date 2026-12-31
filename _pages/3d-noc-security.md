---
layout: page
title: Security-Aware Routing in Heterogeneous 3-D Networks-on-Chip
permalink: /3d-noc-security/
nav: false
description: Developing routing methodologies that reduce the exposure of security-sensitive packets to potentially compromised dies while retaining the performance benefits of heterogeneous integration.
toc:
  sidebar: left
---

[Heterogeneous 3-D IC security]({{ '/projects/3d-security/' | relative_url }}) · [Physical side-channel vulnerabilities]({{ '/3d-physical-security/' | relative_url }})

## Heterogeneous NoC architectures

A network-on-chip (NoC) provides a scalable communication infrastructure for processing elements distributed throughout an integrated system. In a heterogeneous 3-D NoC, the router density and operating frequency can differ between dies fabricated at different technology nodes. Unequal router counts lead to vertically partially connected architectures, in which only selected routers provide communication between adjacent dies.

Technology-aware routing exploits faster routers on advanced dies to reduce communication latency. However, when an advanced die is fabricated by an untrusted foundry, selecting a route based solely on performance can increase the exposure of sensitive packets to potentially compromised communication resources.

<div class="row justify-content-sm-center">
  <div class="col-sm-8 mt-3 mt-md-0">
    {% include figure.liquid path="assets/img/projects/3d-security/noc-topology.png" alt="Three-tier heterogeneous mesh with a denser bottom die and selected vertical links." title="Vertically partially connected 3-D NoC" class="img-fluid rounded z-depth-1" zoomable=true %}
  </div>
</div>
<div class="caption">
  Heterogeneous 3-D NoC topology generated using Ratatoskr (GLSVLSI 2025). The denser advanced die is shown at the bottom in this example.
</div>

## Threat model and security objective

The GLSVLSI 2025 study considers a heterogeneous NoC in which one die is supplied by an untrusted foundry and the remaining dies are trusted. An unknown number of nodes on the untrusted die may contain malicious circuitry that observes packet information, corrupts payloads, or increases communication latency. Because the untrusted foundry can alter security mechanisms implemented on its die, such mechanisms cannot be assumed reliable. The routing methodology therefore places its security preference on trusted resources.

The untrusted die is assumed to use a more advanced technology node, providing faster and denser routers than the trusted dies. The objective is not to prohibit all traversal of this die, but to reduce the traversal of sensitive packets while preserving access to its performance advantages for less sensitive traffic.

<div class="row justify-content-sm-center">
  <div class="col-sm-12 mt-3 mt-md-0">
    {% include figure.liquid path="assets/img/projects/3d-security/noc-threat-model.png" alt="Side-by-side three-dimensional NoCs showing selected potentially malicious components and an entire potentially compromised die." title="Component-level and die-level trust models" class="img-fluid rounded z-depth-1" zoomable=true %}
  </div>
</div>
<div class="caption">
  Conceptual comparison of component-level and die-level trust boundaries from the unpublished SPEAR-3D manuscript. In the die-level model, every component on the untrusted die is treated as potentially compromised, not necessarily actively malicious.
</div>

## Technology-aware routing baselines

Traditional dimension-order routing (XYZ) traverses the spatial dimensions in sequence. In a heterogeneous network, adaptations are needed to account for unequal router counts and partial vertical connectivity. Technology-aware alternatives exploit the advanced die: Z⁺(XY)Z⁻ directs traffic toward the advanced die for planar routing when possible, whereas ZXYZ uses a threshold incorporating die frequency, flit-processing latency, and inter-router distance to decide whether a detour through an advanced die is beneficial.

<div class="row justify-content-sm-center">
  <div class="col-sm-12 mt-3 mt-md-0">
    {% include figure.liquid path="assets/img/projects/3d-security/routing-baselines-trimmed.jpg" alt="Three three-dimensional network routing examples for XYZ, Z-plus XY Z-minus, and ZXYZ routing." title="Heterogeneous routing algorithms" class="img-fluid rounded z-depth-1" zoomable=true %}
  </div>
</div>
<div class="caption">
  Published routing examples: (a) XYZ, (b) Z⁺(XY)Z⁻, and (c) ZXYZ. The ZXYZ example illustrates alternative paths depending on the predicted performance benefit (GLSVLSI 2025).
</div>

These baselines motivate a security-aware routing policy: a lower-latency route is not necessarily desirable for every packet when the available dies differ in trustworthiness.

## Security-aware priority-based routing (GLSVLSI 2025)

Aversa and colleagues introduced a security-aware extension of ZXYZ routing that distinguishes four packet priority levels, from 0 (lowest) to 3 (highest). Packet priority represents the desired degree of protection. The routing cost metric combines priority, normalized source-to-destination distance, router buffer utilization, and the number of available routing directions. Its value determines whether to favor the performance-oriented ZXYZ route or the trusted-plane XYZ route.

Higher priority strengthens the preference for trusted communication resources; lower-priority packets retain greater access to the advanced die. The methodology reduces expected traversal of the untrusted die rather than guaranteeing that every sensitive packet avoids it.

<div class="row justify-content-sm-center">
  <div class="col-sm-12 mt-3 mt-md-0">
    {% include figure.liquid path="assets/img/projects/3d-security/priority-routing.png" alt="Four example routes for packet priorities zero through three, with higher priorities avoiding more malicious nodes." title="Priority-dependent path selection" class="img-fluid rounded z-depth-1" zoomable=true %}
  </div>
</div>
<div class="caption">
  Published illustrative paths for packet priorities 0–3. Higher-priority packets preferentially traverse trusted resources (GLSVLSI 2025).
</div>

### Evaluation framework

The published evaluation uses Ratatoskr with uniformly distributed synthetic traffic. Two trusted 28 nm dies contain 5 × 5 routers each and operate at 333 MHz; the untrusted 16 nm die contains 9 × 9 routers and operates at 1 GHz. The study varies untrusted-die placement (bottom, middle, or top), packet generation rate, packet size (8, 16, or 32 flits), priority distribution, and five random traffic seeds. An important assumption is that priority-3 packets originate only on trusted dies.

The security metric is the traversal of routers within the untrusted die, evaluated by packet priority. Average packet latency and dynamic network power quantify the associated performance and power tradeoffs. Standard ZXYZ routing is the comparison baseline.

### Published security results

Across the three evaluated priority distributions, priority-3 packets traverse **82.46% fewer untrusted-die hops on average** relative to standard ZXYZ. The reduction depends on the proportion of high-priority traffic: **95.96%** when priority-3 traffic is 10% of packets, **79.89%** for an equal distribution, and **71.53%** when priority-3 traffic is 40%. Priority-2 traffic exhibits a 23.01% average reduction, while lower-priority traffic uses the untrusted die more frequently.

<div class="row justify-content-sm-center">
  <div class="col-sm-12 mt-3 mt-md-0">
    {% include figure.liquid path="assets/img/projects/3d-security/priority-security.png" alt="Nine bar charts comparing untrusted-die hop percentages across priority levels, die placements, and priority distributions." title="Published security evaluation" class="img-fluid rounded z-depth-1" zoomable=true %}
  </div>
</div>
<div class="caption">
  Percentage of hops in the untrusted die for standard and priority-based ZXYZ routing, across die positions and priority distributions (GLSVLSI 2025). The metric is a proxy for exposure, not a measured probability of successful compromise.
</div>

### Published performance and power results

Steering sensitive traffic toward slower trusted dies increases average packet latency relative to standard ZXYZ. The paper reports an average increase below 14% across the evaluated scenarios. With the untrusted die in the middle and a 40/30/20/10 distribution (priorities 0 through 3), the increase is 4.53%. Dynamic power increases by less than 4.46% across the evaluated scenarios.

<div class="row justify-content-sm-center">
  <div class="col-sm-12 mt-3 mt-md-0">
    {% include figure.liquid path="assets/img/projects/3d-security/priority-latency.png" alt="Nine plots comparing average packet latency over packet generation rate for standard and priority-based ZXYZ routing." title="Published packet-latency evaluation" class="img-fluid rounded z-depth-1" zoomable=true %}
  </div>
</div>
<div class="caption">
  Average packet latency by packet generation rate, die position, and priority distribution, averaged across seeds and packet sizes (GLSVLSI 2025).
</div>

<div class="row justify-content-sm-center">
  <div class="col-sm-12 mt-3 mt-md-0">
    {% include figure.liquid path="assets/img/projects/3d-security/priority-power.png" alt="Nine plots comparing dynamic network power over packet generation rate for standard and priority-based ZXYZ routing." title="Published dynamic-power evaluation" class="img-fluid rounded z-depth-1" zoomable=true %}
  </div>
</div>
<div class="caption">
  Dynamic NoC power under the same configurations (GLSVLSI 2025).
</div>

These results characterize the security–performance tradeoff under the simulated configurations; they are not a guarantee of confidentiality, integrity, or availability in an arbitrary deployed network.

## Ongoing research: SPEAR-3D

*Security-, Priority-, and Exposure-Aware Routing (SPEAR-3D)* extends the published priority-based approach by treating packet exposure as an explicit routing objective. Exposure is defined as the number of router hops traversed within the untrusted die. Paths between the same endpoints can therefore expose packets to different numbers of potentially compromised resources.

<div class="row justify-content-sm-center">
  <div class="col-sm-12 mt-3 mt-md-0">
    {% include figure.liquid path="assets/img/projects/3d-security/packet-exposure.png" alt="Four paths between common endpoints showing seven, five, three, and one untrusted-router hops." title="Conceptual packet exposure" class="img-fluid rounded z-depth-1" zoomable=true %}
  </div>
</div>
<div class="caption">
  Conceptual illustration from the unpublished SPEAR-3D manuscript. The numbers label example path lengths through potentially untrusted routers, not experimental measurements.
</div>

The ongoing work investigates priority-dependent exposure budgets and packet-level exposure accounting as a means to regulate the use of untrusted communication resources while maintaining access to performance-oriented paths for less sensitive traffic. The study evaluates the resulting security, latency, and power tradeoffs across heterogeneous configurations.

**Publication status:** unpublished journal manuscript. Experimental results and detailed implementation are not presented here.

## Related collaborative research: TARN

In complementary work led by H. I. Reefat, TARN (Trust Aware Routing to Enhance Security in 3D Network-on-Chips) uses distributed trust scores based on packet-handling history to route around suspected malicious nodes and mitigate packet-dropping attacks. This component-level approach addresses a different threat model from the die-level trust assumptions in the priority-based routing study.

## Publications

- A. Aversa, H. I. Reefat, N. Karimi, and I. Savidis, [Avoiding Malicious Nodes of a 3-D NoC with Security-Aware Priority-Based Routing](https://doi.org/10.1145/3716368.3735242), *Proceedings of the ACM Great Lakes Symposium on VLSI (GLSVLSI)*, 2025, pp. 478–485.
- H. I. Reefat, A. Aversa, I. Savidis, and N. Karimi, [TARN: Trust Aware Routing to Enhance Security in 3D Network-on-Chips](https://doi.org/10.23919/DATE64628.2025.10992948), *Proceedings of the Design, Automation & Test in Europe Conference (DATE)*, 2025, pp. 1–7.

[Researcher profile: Alec Aversa]({{ '/team/alec-aversa/' | relative_url }}) · [All laboratory publications]({{ '/publications/' | relative_url }})
