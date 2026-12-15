---
layout: page
title: Physical Side Channels in Heterogeneous 3-D ICs
permalink: /3d-physical-security/
nav: false
description: A sensor on one die can detect switching activity on a neighboring die without touching its signal wires.
toc:
  sidebar: left
---

[Heterogeneous 3-D IC security]({{ '/projects/3d-security/' | relative_url }}) · [3-D NoC security]({{ '/3d-noc-security/' | relative_url }})

## Can a neighboring die sense computation?

Current changes as a circuit switches. Those changes produce a time-varying magnetic
field that extends beyond the wire. In a tightly stacked IC, an inductor on an
adjacent die can pick up that variation. This gives the neighboring die a way to
observe activity outside the stack's intended communication interfaces.

In their **GLSVLSI 2024** paper, Alec Aversa and Ioannis Savidis studied two
questions together. Could a neighboring die sense this field, and could it do so
without drawing power from the monitored circuit's supply?

<div class="row justify-content-sm-center">
    <div class="col-sm-12 mt-3 mt-md-0">
        {% include figure.liquid path="assets/img/projects/3d-security/physical.svg" alt="A changing magnetic field links a switching wire to an inductor. A thermoelectric generator supplies the sensor." title="The signal and the power come from different sources" class="img-fluid rounded z-depth-1" zoomable=true %}
    </div>
</div>
<div class="caption">
    The signal and the power come from different sources. The sensor responds to a magnetic field and draws energy from a temperature difference.
</div>

## What the simulations establish

**Sensing.** The researchers modeled an active wire and an on-chip inductor.
They compared the magnetic field with the wire centered over the sensor and
offset from it. The induced current provides a signal tied to activity on the
wire. Recovering the underlying data would require further analysis.

**Power.** A separate thermal simulation examined a thin-film thermoelectric
generator. A temperature difference across its thermocouples produces a voltage
that a booster raises to supply the sensing circuit. This local power source
makes a change in current on the monitored supply a less reliable warning sign.

Together, the simulations show why a security review should consider sensor
placement and temperature gradients alongside electrical connections. The
[3-D NoC study]({{ '/3d-noc-security/' | relative_url }}) examines a separate
case in which information travels through an untrusted router.

## Publication

A. Aversa and I. Savidis.
[Harnessing Heterogeneity for Targeted Attacks on 3-D ICs](https://doi.org/10.1145/3649476.3660385).
ACM Great Lakes Symposium on VLSI (GLSVLSI), 2024.
