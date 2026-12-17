---
title: "Pinch Flow Fractionation Device"
excerpt: "Resin-printed microfluidic device that uses enhanced pinch flow fractionation to separate particles by size."
header:
  image: /assets/img/MF_Setup.jpeg
  teaser: /assets/img/MF_Setup.jpeg

---

## Introduction

#### What is pinch flow fractionation?

Pinch flow fractionation (PFF) continuously separates nanometer- to micrometer-sized particles by size. To achieve this separation, a device requires a few things: a particle-containing inlet, a buffer inlet, a pinched section, a broadened segment for the separation to occur, and respective outlets.

#### How does it work?

The two inlets intersect at the pinch segment where the particles align against one of the walls. Since a particle's center cannot get closer to the wall than its own radius, particles of different radii are separated. As the particles travel past the pinch section, they are further separated due to the broadening of the laminar flow sheet.

#### How does enhanced pinch flow further separate particles?

The separation can be amplified by dividing the broadening section into a sink and an enhancing segment via a snakelike structure. The structure essentially creates another pinch section to expand the particle-containing flow sheet, increasing the distance between the different particles. The distribution of hydraulic resistances ensures the split in paths of the buffer and particle-containing fluid.

#### Application and benefits over traditional techniques

PFF allows precise control of laminar flow of various particles, such as erythrocytes. One 2005 study successfully utilized asymmetric pinched flow fractionation (AsPFF) to separate erythrocytes from blood ([Takagi et al., 2005](PASTE_LINK_HERE)).

PFF combats clogging from traditional techniques such as filters, which hold back what they can't pass. Retained particles accumulate on the surface and decrease flow. Although PFF doesn't typically require regular cleaning like filters, it can still experience blockages, which led to the development of AsPFF.

## Design

To maximize the distance between the centers of particles and the wall, y<sub>EPFF</sub>, I aimed to maximize the R<sub>E</sub> and d<sub>E</sub>. This came from the equation $$R (\frac{R<sub>E</sub>}{R<sub>s</sub>} + 1) \frac{d<sub>E</sub>}{w<sub>p</sub>} r<sub>p</sub> $$

- Max. narrow and wide lengths
  - Narrow length matters more because narrow width makes a smaller denominator than wide width and therefore larger hydraulic resistance.
- Min. narrow width
  - Narrow: selected closest start to max diameter particle edge (broad_width - y_pos_max + max_dia / 2)
  - Wide width is the same thing as dE but I don't care about minimizing width b/c R_E = R_narrow + R_wide, and resistance falls roughly as 1/w, so the wide section contributes very little. Making it narrower adds a bit of R_E but cuts d_E linearly.

I want to minimize the RS and wp.

- Min. sink length
- Max. sink width

#### Notes

To allow for the particles to rise/fall, the distances between the enhancement section and the pinch/outlet tunnels were multiplied by the width by 1.25x because one of the papers says it is 1x but Prof. Florian says it's 3 but then revised it and was like oh it's closer than I though it was.

I kind of stopped caring about the max diameter particle after the enhancement section (just placed the outlet separation at the midpoint between the large and small particle

#### Critical dimensions

<div style="text-align: center;">
  <img src="/assets/img/mf_dimension_sketch.png" alt="Sketch showing critical dimensions of channels" width="60%">
</div>

## Fabrication Instructions

Most important steps for creating a μfluidic device with resin printing:

#### Printing the mold

- The bottom of the mold's surface should be parallel to the print bed to prevent layer lines
- The height of the mold should not be below 100 micrometers
- Never touch the inside of the mold

#### Bonding requirements

- Channels must be at least 3 mm away from the device's edge to provide sufficient surface area to bond the perimeter of the device to the glass slide
- There must be at least 1.5 mm between channels to allow for proper bonding

#### Post-processing

- Do not exceed 15 total minutes of washing in IPA; the resin may absorb it
- To dry, lean upside down at an angle until it has a homogeneous sheen (~30 minutes)
- To cure, leave the supports on and cure for 60 seconds; overcuring can cause warping
- Remove the support material after curing
