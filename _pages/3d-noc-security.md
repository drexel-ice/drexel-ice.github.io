---
layout: page
title: Security-Aware Routing in Heterogeneous 3-D Networks-on-Chip
permalink: /3d-noc-security/
nav: false
description: Packet priority helps a router decide when to bypass a faster die from an untrusted source.
toc:
  sidebar: left
---

[Heterogeneous 3-D IC security]({{ '/projects/3d-security/' | relative_url }}) · [Physical side channels]({{ '/3d-physical-security/' | relative_url }})

## When is the faster path worth taking?

Consider two nodes on a trusted die. A packet can stay on that die or move
vertically, cross a faster tier, and return. The second path can save time,
but every hop on the faster tier gives a potentially compromised router an
opportunity to inspect or disrupt the packet.

<div class="row justify-content-sm-center">
    <div class="col-sm-12 mt-3 mt-md-0">
        {% include figure.liquid path="assets/img/projects/3d-security/routes.svg" alt="A solid path stays on a trusted die. A dashed path visits a faster untrusted die and returns to the same destination." title="Two routes connect the same endpoints" class="img-fluid rounded z-depth-1" zoomable=true %}
    </div>
</div>
<div class="caption">
    Two routes connect the same endpoints. Only the dashed route uses routers on the untrusted die.
</div>

## Priority-based routing at GLSVLSI 2025

Alec Aversa and colleagues adapted ZXYZ routing, which allows a packet to
change tiers before and after traveling in the horizontal plane. At each
routing decision, the algorithm weighs packet priority, router utilization,
distance to the destination, and direction of travel.

The same source and destination can therefore yield different routes.
A high-priority packet favors trusted routers. A lower-priority packet can
use spare capacity on the faster die, leaving more of the trusted network
available for sensitive traffic.

### How much traffic crossed the untrusted die?

The researchers counted hops on the untrusted die in a simulated three-tier
network. Compared with standard ZXYZ routing, the highest-priority packets
made **82.46% fewer hops on the untrusted die** on average across the three
priority distributions tested.

The traffic mix mattered. When the highest priority accounted for 10% of
packets, the reduction averaged **95.96%**. When that share rose to 40%,
the reduction averaged **71.53%**. These figures measure exposure to
untrusted routers. They do not measure the probability of an attack.

For the 40/30/20/10 mix (lowest to highest priority) with the untrusted die
in the middle, average packet latency increased **4.53%** over standard ZXYZ.
This illustrates the cost of steering sensitive packets away from a faster tier.

A. Aversa, H. I. Reefat, N. Karimi, and I. Savidis.
[Avoiding Malicious Nodes of a 3-D NoC with Security-Aware Priority-Based Routing](https://doi.org/10.1145/3716368.3735242).
ACM Great Lakes Symposium on VLSI (GLSVLSI), 2025, pp. 478–485.

## SPEAR-3D (unpublished)

This ongoing work asks how a router can account for the exposure a packet
has already accumulated along its path. SPEAR-3D explores a priority-dependent
limit on how much of the journey can pass through untrusted resources.

## Related work

[**TARN**](https://doi.org/10.23919/DATE64628.2025.10992948) (H. I. Reefat, A. Aversa,
I. Savidis, and N. Karimi, DATE 2025) uses trust scores shared among neighboring
routers to steer packets around suspected malicious nodes.
