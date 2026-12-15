---
layout: page
title: Physical Side-Channel Vulnerabilities in Heterogeneous 3-D ICs
permalink: /3d-physical-security/
nav: false
description: Investigating non-invasive electromagnetic side channels and the security implications of local energy harvesting in vertically integrated systems.
toc:
  sidebar: left
---

[Heterogeneous 3-D IC security]({{ '/projects/3d-security/' | relative_url }}) · [3-D NoC security]({{ '/3d-noc-security/' | relative_url }})

## Research motivation and threat model

Heterogeneous integration enables CMOS and non-CMOS technologies to coexist within the same stack. Although separating functionality across dies can complicate conventional reverse engineering, the close proximity of these dies introduces physical coupling mechanisms that can expose information about the operation of neighboring circuitry. The use of third-party fabrication or packaging facilities also creates the possibility that untrusted circuitry is integrated into a stack.

In *Harnessing Heterogeneity for Targeted Attacks on 3-D ICs* (GLSVLSI 2024), Aversa and Savidis present a simulation-based feasibility study of a non-invasive electromagnetic (EM) side channel in a heterogeneous 3-D IC. The study examines two complementary physical phenomena: electromagnetic coupling associated with switching activity on a victim die and thermoelectric energy harvesting within the stack. The proposed sensing concept does not require direct probing of the victim's signal wires or a connection to its power supply.

<div class="row justify-content-sm-center">
  <div class="col-sm-12 mt-3 mt-md-0">
    {% include figure.liquid path="assets/img/projects/3d-security/physical-stack.png" alt="Stack-level illustration of a victim die adjacent to an electromagnetic sensing die and a thermoelectric generator die." title="Heterogeneous stack considered in the published study" class="img-fluid rounded z-depth-1" zoomable=true %}
  </div>
</div>
<div class="caption">
  Conceptual heterogeneous stack investigated in the GLSVLSI 2024 study. The illustration separates the victim die, sensing circuitry, and thermoelectric energy-harvesting circuitry.
</div>

## Simulation-based feasibility analysis

### Thermoelectric energy harvesting

Temperature gradients in a 3-D IC can be converted into an electrical potential through the Seebeck effect. The paper investigates a thin-film thermoelectric generator (TEG) as an independent local energy source and evaluates the generated voltage under an imposed temperature difference. The significance of this result is that monitoring only the victim die's supply current may not reveal activity in an independently powered sensing circuit.

<div class="row justify-content-sm-center">
  <div class="col-sm-6 mt-3 mt-md-0">
    {% include figure.liquid path="assets/img/projects/3d-security/teg-temperature.png" alt="Simulated temperature distribution of the thermoelectric generator array." title="Simulated temperature distribution of the thermoelectric generator array." class="img-fluid rounded z-depth-1" zoomable=true %}
  </div>
  <div class="col-sm-6 mt-3 mt-md-0">
    {% include figure.liquid path="assets/img/projects/3d-security/teg-voltage.png" alt="Simulated voltage distribution of the thermoelectric generator array." title="Simulated voltage distribution of the thermoelectric generator array." class="img-fluid rounded z-depth-1" zoomable=true %}
  </div>
</div>
<div class="caption">
  Published temperature (left) and voltage (right) distributions from the TEG simulation. These are simulated fields, not measurements of a fabricated device.
</div>

### Electromagnetic coupling

Switching activity produces time-varying electromagnetic fields. The study models the interaction between an active interconnect and an on-chip inductive sensor on an adjacent die. Simulations demonstrate that the induced signal changes in response to switching activity and that relative positioning affects the observed magnetic field.

<div class="row justify-content-sm-center">
  <div class="col-sm-6 mt-3 mt-md-0">
    {% include figure.liquid path="assets/img/projects/3d-security/em-centered.png" alt="Simulated magnetic-field distribution for the centered active-wire case." title="Simulated magnetic-field distribution for the centered active-wire case." class="img-fluid rounded z-depth-1" zoomable=true %}
  </div>
  <div class="col-sm-6 mt-3 mt-md-0">
    {% include figure.liquid path="assets/img/projects/3d-security/em-offset.png" alt="Simulated magnetic-field distribution for the offset active-wire case." title="Simulated magnetic-field distribution for the offset active-wire case." class="img-fluid rounded z-depth-1" zoomable=true %}
  </div>
</div>
<div class="caption">
  Published simulation of the magnetic-field distribution for two relative wire and sensor positions. The figure illustrates physical coupling rather than recovered information.
</div>

The results establish the feasibility of the constituent sensing and energy-harvesting mechanisms under the modeled conditions. The paper does not report a fabricated end-to-end attack or demonstrated recovery of a cryptographic secret. The distinction is important when interpreting the scope of the work.

## Security implications and countermeasures

The study motivates assessment of inter-die electromagnetic coupling, temperature gradients, and the trustworthiness of integrated components alongside traditional logical-interface security. The paper discusses electromagnetic shielding, techniques that attenuate sensitive emission signatures, and monitoring approaches as potential countermeasures. Their effectiveness against the proposed heterogeneous threat requires further evaluation.

Unlike the [NoC routing project]({{ '/3d-noc-security/' | relative_url }}), this work concerns physical interactions between neighboring dies, not the routing of packets through potentially compromised communication resources.

## Publication

A. Aversa and I. Savidis, [Harnessing Heterogeneity for Targeted Attacks on 3-D ICs](https://doi.org/10.1145/3649476.3660385), *Proceedings of the ACM Great Lakes Symposium on VLSI (GLSVLSI)*, 2024, pp. 246–251.
