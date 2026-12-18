---
title: "Generative Design Skateboard Truck Hangar"
excerpt: "Lightweight skateboard truck hangar with an integrated motor mount created from generative design in Fusion 360. Designs in two materials, AlSi10Mg and 17-4 PH stainless steel, are compared."
header:
  image: /assets/img/longboardtruckturning.gif
  teaser: /assets/img/longboardtruckturning.gif

---
 
This design project used generative design (GD) in Fusion 360 to create a lightweight skateboard truck hangar with an integrated motor mount for a Flipsky 6374 motor. Two generative studies were run with identical load cases, one in AlSi10Mg and one in 17-4 PH stainless steel, and the outcomes were compared on mass, stress, safety factor, and displacement. The selected design was printed as a polymer SLS (pSLS) model and fitted to a skateboard deck to check pivot clearance and belt drive alignment.
 
## Fusion 360 Models
 
#### AlSi10Mg
<iframe src="https://vanderbilt643.autodesk360.com/shares/public/SH0b002QT4f665d759cf5889dd0dcfea7149?mode=embed" width="640" height="480" allowfullscreen="true" webkitallowfullscreen="true" mozallowfullscreen="true"  frameborder="0"></iframe>
 
#### 17-4 PH
<iframe src="https://vanderbilt643.autodesk360.com/shares/public/SH0b002QT4f665d759cf580eb0abca986775?mode=embed" width="640" height="480" allowfullscreen="true" webkitallowfullscreen="true" mozallowfullscreen="true"  frameborder="0"></iframe>
 
## Assembly
Rendering of the completed longboard assembly with the generative design trucks.
 
<figure style="text-align: center;">
  <div style="display: flex; gap: 10px; align-items: stretch;">
    <iframe src="https://vanderbilt643.autodesk360.com/shares/public/SH0b002QT4f665d759cfab1458180eb7e32f?mode=embed"
            style="width: 50%; height: 400px; border: 0;"
            allowfullscreen="true" webkitallowfullscreen="true" mozallowfullscreen="true" frameborder="0"></iframe>
    <img src="/assets/img/GD_Render.jpeg" alt="Render of hangar assembly" style="width: 50%; height: 400px; object-fit: cover;">
  </div>
  <figcaption>CAD rendering of the longboard assembly (left) and a rendering (right).</figcaption>
</figure>
 
## Printed Model
<figure style="text-align: center;">
  <div style="display: flex; gap: 10px;">
    <img src="/assets/img/GD_Assembly_1.jpeg" alt="Printed assembly picture 1" style="width: 33%;">
    <img src="/assets/img/GD_Assembly_2.jpeg" alt="Printed assembly picture 2" style="width: 33%;">
    <img src="/assets/img/GD_Hangar.jpeg" alt="Picture of printed hangar" style="width: 33%;">
  </div>
  <figcaption>Device mold (left) and cast (right). The mold was resin-printed via a Form 4 printer and then cast using PDMS.</figcaption>
</figure>
 
## Demonstrations

<figure style="text-align: center;">
  <div style="display: flex; gap: 10px; align-items: flex-start;">
    <div style="width: 50%;">
      <img src="/assets/img/GD_Turning.gif" alt="Truck turning on the deck" style="width: 100%;">
      <p><strong>Turning:</strong> the truck pivots with enough clearance around the pivot point.</p>
    </div>
    <div style="width: 50%;">
      <img src="/assets/img/GD_MotorVid.gif" alt="Motor driving the pulley, belt, and wheels" style="width: 100%;">
      <p><strong>Drivetrain:</strong> the motor rotating the pulley, belt, and wheels.</p>
    </div>
  </div>
</figure>
 
## Applied Forces
 
| Force Name | Magnitude | Location | Rationale |
| ---------- | --------- | -------- | --------- |
| Rider weight | ~490 N (245 N per axle end) | Vertical on each axle end | A 100 kg rider is ~980 N, split between the front and rear trucks. The ground pushes up through the wheels into the axle ends. |
| Skateboard weight | ~25 N per truck, plus ~8 N for the motor | Downward on axle ends; motor weight at the motor plate | Deck, battery, and motor weight should be accounted for. |
| Motor torque | 8 Nm | About the motor shaft axis, applied to the motor mounting holes/plate | Torque at the motor mount represents belt-driven propulsion. A Flipsky 6374 with 8 Nm of torque is used. |
| Turning/carving | ~245 N | Horizontal along the axle axis at the axle ends (one end for worst case) | Lateral load at the axle represents turning or carving. It bends the axle ends relative to the pivot and kingpin. |
| Belt tension | F = 8 Nm / motor pulley pitch radius (500 N for a 15 T 5M pulley, 16 mm radius) | Along the belt direction, at the motor pulley and the wheel pulley/axle end | The belt carries the motor torque as a tangential force, so it pulls on the axle and on the mount. |
| Braking | 8 Nm reverse or ~150 N longitudinal | Reverse torque at the motor plate; longitudinal force at the axle ends | Decelerating at ~0.3 g reverses the torque direction and puts different stresses on the motor mount. |
 
## Discussion
 
### Powder Bed Fusion and Generative Design
 
Generative design (GD) is a powerful design tool used in additive manufacturing, primarily for topologically optimizing parts. It uses various algorithms to propose possible geometries given a set of constraints, such as load cases, structural constraints, and preserve/obstacle geometries. Powder bed fusion (PBF) is one of the only methods that can realize these organic geometries, which are often nearly impossible to machine conventionally. This combination is especially applicable in aerospace and automotive industries, where weight is a crucial parameter.
 
In addition to topological optimization, part reduction is another benefit of pairing GD and PBF. One study from 2023 evaluated its effectiveness in an aerospace case study. Because laser powder bed fusion (L-PBF) cost depends on material volume and size rather than geometric complexity, designers can merge multiple conventionally manufactured pieces into one printed component. GE has produced more than 30,000 LEAP engine fuel nozzles with a 25% reduction in mass and a 20-to-1 reduction in components using this strategy. Consolidation eliminates fasteners, joints, and assembly labor, while removing potential failure points. ([Pilagatti et al., 2023](https://doi.org/10.1007/s00170-023-11259-7))
 
A specific automotive example not covered in class is General Motors' seat belt bracket, developed with Autodesk using Fusion 360 generative design. The bracket was additively manufactured and replaces 8 separate parts sourced from multiple vendors, while being 40% lighter and 20% stronger than the bracket used in GM cars. Consolidation also removes the stamping dies for each stamped part, the welding, and the logistics of shipping multiple parts between suppliers. Since PBF cost depends on material volume rather than complexity, merging the assembly into one organic geometry becomes economically viable. ([Autodesk, 2018](https://www.autodesk.com/autodesk-university/ko/node/706)) It should be noted that this was a proof-of-concept part rather than a part in mass production.
 
### Load Cases
 
Load cases are extremely important for the algorithms to understand how forces affect the design, because the generative solver only places material where the loads require it. Inaccurate or missing loads produce a part that is either over-built or unsafe in the situations that were not modeled.
 
The forces were chosen by considering everything that acts on a truck during use: the rider and board weight transferred through the axle ends, the motor torque at the mount, the belt tension that torque creates, lateral loads from carving, and braking. A 100 kg rider (~980 N) was split between the front and rear trucks, and the motor torque was taken from the Flipsky 6374 rating of 8 Nm. Belt tension was calculated from that torque and the 16 mm pitch radius of the 15 T 5M pulley, which gives about 500 N.
 
The process could be improved by measuring real loads with strain gauges or accelerometers during riding, running combined load cases rather than isolated ones, and including dynamic loads such as impacts and bumps. The impact case was removed from this study so the mass was not inflated too much, but a real product would need it, along with a fatigue analysis, since a truck sees repeated loading on every ride.
 
### ALSi10Mg and 17-4 PH Comparison
 
| | AlSi10Mg | 17-4 PH |
| --- | :---: | :---: |
| Volume (mm³) | 50,025 | 49,692 |
| Mass (kg) | 0.134 | 0.388 |
| Max von Mises (MPa) | 58.8 | 61.6 |
| Min safety factor | 4.09 | 9.74 |
| Max displacement (mm) | 0.997 | 0.337 |
 
The two designs share nearly the same volume. The AlSi10Mg part is about a third of the 17-4 PH design's mass because of steel's higher density. Since steel has a higher yield strength than aluminum and the designs share similar maximum von Mises stresses, the safety factor is much larger for the 17-4 PH design. I favored the aluminum design because its safety factor is closest to the minimum requirement of 2, implying less over-built material. Both designs meet the requirements, but aluminum does it at about a third of the mass. It is important to note, however, that the displacement of the aluminum design is about three times higher, meaning loads can cause more severe misalignment of the wheels, motor, and belt.
 
### Critique of Generative Design
 
GD, although an incredibly effective tool for topology optimization, depends on manufacturing context when assessing practical value. The geometries it produces often cannot be made economically with conventional machining. PBF prints require a significant amount of time and labor in post-processing. Support removal, heat treatment, and finishing can offset the weight and performance savings associated with GD parts. Results also depend heavily on accurate loads and constraints and on the analysis methods used, and they still require judgment when choosing between several outcomes. Therefore, GD is most worthwhile for low-volume, high-value parts where weight reduction or part consolidation outweighs these costs.
 
### Applications
 
GD is most useful in applications that are strongly affected by weight, performance, or part count.
 
* **E-mobility:** lightweight components such as arms, frames, and mounts directly affect battery life or payload. The skateboard hangar falls under this category.
* **Aerospace:** reducing the mass of a bracket or fitting can cut fuel use or add payload. High part cost is also more acceptable.
* **High-performance automotive:** weight and stiffness heavily affect lap time. Production is usually one-off, meaning tooling and per-part speed matter less.
* **Thermal and fluid components:** thermal analysis can be used to design for better temperature distribution. For example, CPU cooler thermal resistance decreased by 55% after applying GD.

 
