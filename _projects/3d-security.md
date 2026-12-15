---
layout: page
title: Hardware Security Vulnerabilities in Heterogeneous 3-D Integrated Circuits
dropdown_label: Heterogeneous 3-D IC Security
dropdown_children:
  - title: Physical Side Channels
    permalink: /3d-physical-security/
  - title: 3-D NoC Security
    permalink: /3d-noc-security/
description: What can one die learn about another through physical proximity or through the packets it carries?
img: assets/img/projects/3d-security/stack.svg
importance: 4
category: active
research_area: hardware-security
toc:
  sidebar: left
---

A heterogeneous 3-D integrated circuit stacks dies built with different technologies.
A designer might use a fast logic die to move data between slower tiers. If that die
comes from an untrusted supplier, two questions arise. Can it observe activity on a
neighboring die even when the two exchange no data? When it carries traffic, which
packets pass through its routers?

<div class="row justify-content-sm-center">
    <div class="col-sm-12 mt-3 mt-md-0">
        {% include figure.liquid path="assets/img/projects/3d-security/stack.svg" alt="Stacked dies with magnetic coupling at left and a packet path across tiers at right." title="A neighboring die can sense activity across a physical gap" class="img-fluid rounded z-depth-1" zoomable=true %}
    </div>
</div>
<div class="caption">
    A neighboring die can sense activity across a physical gap. A router sees the packets that travel through it.
</div>

## [Physical side channels]({{ '/3d-physical-security/' | relative_url }})

In the **GLSVLSI 2024** study, [Alec Aversa]({{ '/team/alec-aversa/' | relative_url }})
and Ioannis Savidis investigated how a sensor on one die could pick up the magnetic
field produced by switching activity on another. The study also examined how heat
in the stack could power the sensor.

## [Security-aware routing in 3-D networks-on-chip]({{ '/3d-noc-security/' | relative_url }})

The **GLSVLSI 2025** study led by Aversa asked when a packet should bypass a faster,
untrusted tier. The routing algorithm gives sensitive traffic preference on trusted
paths. Its evaluation measures how often packets traverse untrusted routers and
what that choice costs in latency and power.

The two studies address different design decisions. Changing a packet's route
can limit which routers handle it. The physical coupling between neighboring dies
remains even if no packets travel between them.
