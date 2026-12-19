---
title: "Wearable Ultrasound Probe Holder"
excerpt: "Top-down modeled, 3D-printed holder that lets a nurse with a partial hand hold slim and large ultrasound probes against her palm."
header:
  image: /assets/img/Ellie_Cover.jpeg
  teaser: /assets/img/Ellie_Cover.jpeg

---

## Introduction

#### Ellie's need

Ellie is a nurse who performs ultrasounds as part of her job. Her left hand is missing fingers, but she still has all five of her metacarpals. She cannot hold a probe on her own, since her right hand is busy with other tasks during screening. Her current solution involves a lot of tape, which has two problems: the probe shifts over time as she applies pressure, and it does not look professional.

During one of her visits, Ellie laid out the design constraints:

- Fits two ultrasound probe sizes (slim and large)
- Sits close to her palm
- Has at least one degree of freedom
- Can move up and down along a patient's arm while remaining stable within her palm
- Can be cleaned with germicidal wipes

## Design

#### Interactive CAD models
<div style="display: flex; flex-wrap: wrap; gap: 10px; justify-content: center;">
  <figure style="flex: 1 1 300px; margin: 0; text-align: center;">
    <div style="position: relative; width: 100%; padding-bottom: 75%; height: 0; overflow: hidden;">
      <iframe
        src="https://vanderbilt643.autodesk360.com/shares/public/SH0b002QT4f665d759cfa07ceefb6f71cbaf?mode=embed"
        title="Slim probe holder CAD model"
        style="position: absolute; top: 0; left: 0; width: 100%; height: 100%;"
        frameborder="0"
        allowfullscreen="true"
        webkitallowfullscreen="true"
        mozallowfullscreen="true">
      </iframe>
    </div>
    <figcaption>Slim probe holder.</figcaption>
  </figure>
  <figure style="flex: 1 1 300px; margin: 0; text-align: center;">
    <div style="position: relative; width: 100%; padding-bottom: 75%; height: 0; overflow: hidden;">
      <iframe
        src="https://vanderbilt643.autodesk360.com/shares/public/SH0b002QT4f665d759cf675811ea327b257c?mode=embed"
        title="Large probe holder CAD model"
        style="position: absolute; top: 0; left: 0; width: 100%; height: 100%;"
        frameborder="0"
        allowfullscreen="true"
        webkitallowfullscreen="true"
        mozallowfullscreen="true">
      </iframe>
    </div>
    <figcaption>Large probe holder.</figcaption>
  </figure>
</div>

#### Top-down modeling

I used top-down modeling in Fusion to drive the geometry of the main components. I started with a 3D scan of Ellie's arm and palm and imported it, along with models of both probes, into a single assembly. Every part was then modeled in the context of that assembly, so the geometry follows the scan and the probes instead of being drawn in isolation.

Snap-fit parts were created to match the unique shape of each probe. A band was then created to run laterally along Ellie's arm and hold those fittings through a dovetail connection. The band slides into an opening in the probe attachment, which lets Ellie adjust where the probe sits on her palm.

The holder was modeled under the assumption that Ellie already wears a wristwatch-style strap. The new band secures to either side of that strap through top-down modeled inserts. I made internal cuts in the band where the inserts latch on, clipping the band to the existing strap.

## Printed Prototype

<figure style="text-align: center;">
  <div style="display: flex; gap: 10px;">
    <img src="/assets/img/Ellie_Printed_Parts.jpeg" alt="Printed holder parts" style="width: 50%;">
    <img src="/assets/img/Ellie_Demo.jpeg" alt="Testing holder" style="width: 50%;">
  </div>
  <figcaption>Printed holder parts (left) and testing picture (right).</figcaption>
</figure>

## Design Choices and Testing

I chose snap-fit parts to give the sturdiest possible fit for the probes. This choice has a drawback: if Ellie changes hospitals or the standard probe size changes, the fittings become useless because each one is shaped to a specific probe.

<figure style="text-align: center;">
  <div style="display: flex; gap: 10px; justify-content: center;">
    <img src="/assets/img/Ellie_Snap_Fits.jpeg" alt="Printed snap fit parts" style="width: 60%;">
  </div>
  <figcaption>Printed snap fit parts.</figcaption>
</figure>

Testing also revealed that the plastic band inserts were difficult to maneuver. Pressing them into the watch strap took more dexterity than is ideal for a user with limited use of one hand. A snap-button embedded directly in the flexible band would likely be easier to secure.

<figure style="text-align: center;">
  <div style="display: flex; gap: 10px; justify-content: center;">
    <img src="/assets/img/Ellie_Insert_GIF.gif" alt="Inserts demo" style="width:60%;">
  </div>
  <figcaption>Demonstration of how the inserts bend. Their ends hook into the internal cuts in the flexible band. </figcaption>
</figure>

## Material Choice

The holder has to withstand repeated cleaning with germicidal wipes, and the band touches skin, so material choice mattered.

- **Rigid parts:** PETG, ASA, or ABS. PETG resists alcohols and quaternary ammonium compounds ("quats"), which are common in disinfectant wipes. ASA and ABS are also tough and chemically resistant.
- **Band:** TPU, not resin. Flexible resin prints can become tacky after repeated wiping because they are hard to cure fully, and under-cured material can leach.

Before relying on any material, I would wipe a printed test part many times, letting it dry between wipes and check for tackiness, swelling, discoloration, or cracking. I would also check each probe manufacturer's list of approved disinfectants.

## Limitations and Future Work

All plastics creep over time. After enough use and cleaning cycles, the snap-fit parts will lose the dimensional accuracy they started with and the probes will fit more loosely. The same applies to the plastic band inserts, which would lose strength and eventually stop keeping the band clipped to the wristwatch strap.

With more time, I would:

- Test stiffer or more creep-resistant materials for the snap-fits, and run long-term cycling tests to measure how fit changes over time
- Replace the plastic band inserts with a snap-button embedded in the flexible band
- Explore an adjustable or modular probe cradle so one holder can accept more than one probe size
- Test cleanability on real printed parts with the actual disinfectant wipes, including how well residue can be removed from layer lines
