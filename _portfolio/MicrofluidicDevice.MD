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

PFF allows precise control of laminar flow of various particles, such as erythrocytes. One 2005 study successfully utilized asymmetric pinched flow fractionation (AsPFF) to separate erythrocytes from blood ([Takagi et al., 2005](https://dx.doi.org/10.1039/b501885d)).

PFF combats clogging from traditional techniques such as filters, which hold back what they can't pass. Retained particles accumulate on the surface and decrease flow. Although PFF doesn't typically require regular cleaning like filters, it can still experience blockages, which led to the development of AsPFF.

## Design

<figure style="text-align: center;">
  <div style="display: flex; gap: 10px;">
    <img src="/assets/img/MF_Mold.jpeg" alt="Resin-printed mold" style="width: 50%;">
    <img src="/assets/img/MF_Cast.jpeg" alt="Cast PDMS device" style="width: 50%;">
  </div>
  <figcaption>Device mold (left) and cast (right). The mold was resin-printed via a Form 4 printer and then cast using PDMS.</figcaption>
</figure>

<figure style="text-align: center;">
  <div style="position: relative; width: 80%; margin: 0 auto; padding-bottom: 45%; height: 0; overflow: hidden;">
    <iframe
      src="https://www.youtube.com/embed/8S6DUHDhT3E"
      title="Pinch flow fractionation device separating particles"
      style="position: absolute; top: 0; left: 0; width: 100%; height: 100%;"
      frameborder="0"
      allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture"
      allowfullscreen>
    </iframe>
  </div>
  <figcaption>Video demonstration of the device. The large particles are orange and the small particles are green. In the first half of the video, the large particles successfully exit through the middle outlet channel. It may be difficult to see the small particles. There were some inconsistencies in the particles' paths as well as bubbles, which are likely due to the enhancement segment and miscalculated outlet rates. 
</figcaption>
</figure>

For my project, I designed a chip capable of separating particles of two size ranges: 
1. 52 - 63 &mu;m 
2. 125 - 150 &mu;m 

To maximize the distance between the particles' centers and the wall, y<sub>EPFF</sub>, I aimed to maximize the R<sub>E</sub> (the total hydraulic resistance of the sink segment) and d<sub>E</sub> (the width of the wide segment). This came from the equation
$$y_{EPFF} = \left(\frac{R_E}{R_S} + 1\right)\frac{d_E}{w_p}\, r_p$$

To calculate the hydraulic resistance for a rectangle, the following equation was used: 
$$R = \frac{12 \mu L}{1 - 0.63\,(h/w)} \cdot \frac{1}{h^3 w}$$

R<sub>E</sub> is calculated by adding the resistances of the narrow and wide segments. I therefore aimed to maximize their lengths. I found that the narrow length matters more because a narrow width results in a smaller denominator than a wide width and therefore larger hydraulic resistance.

I minimized the narrow width by selecting the closest start to be the maximum diameter particle edge $$(broad\,width - y_{pos,max} + \frac{max\,dia}{2})$$. I chose not to minimize wide width because although it would increase R<sub>wide</sub> by a little bit, it would cut d<sub>E</sub> linearly. 

I selected sink length and sink width to minimize in order to minimize the R<sub>s</sub> and w<sub>p</sub>. I also kept channel height at 300 &mu;m to ensure proper bonding. 

To allow for the particles to rise/fall, the distances between the enhancement section and the pinch/outlet tunnels were multiplied by the width by 1.25x. One study claimed it only needed to be 1x, while my professor's guess was 3x. To maximize lengths, I selected a multiplier closer to 1. Below is a drawing depicting my chip's final dimensions.   

<figure style="text-align: center;">
  <img src="/assets/img/mf_dimension_sketch.png" alt="Sketch showing critical dimensions of channels" width="60%">
  <figcaption>Critical dimensions of the channels in mm.</figcaption>
</figure>

## Fabrication Instructions

Important steps for creating a μfluidic device with resin printing:

###### Printing the mold

- The bottom of the mold's surface should be parallel to the print bed to prevent layer lines
- The height of the mold should not be below 100 micrometers
- Never touch the inside of the mold

###### Bonding requirements

- Channels must be at least 3 mm away from the device's edge to provide sufficient surface area to bond the perimeter of the device to the glass slide
- There must be at least 1.5 mm between channels to allow for proper bonding

###### Post-processing

- Do not exceed 15 total minutes of washing in IPA; the resin may absorb it
- To dry, lean upside down at an angle until it has a homogeneous sheen (~30 minutes)
- To cure, leave the supports on and cure for 60 seconds; overcuring can cause warping
- Remove the support material after curing


