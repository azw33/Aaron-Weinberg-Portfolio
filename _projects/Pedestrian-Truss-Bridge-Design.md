---
layout: project
title: Pedestrian Truss Bridge Design
description: Lightweight 12 m truss bridge for an Ithaca gorge, designed for minimum weight at a factor of safety of 2
featured: true
image: /assets/images/dimensioned.jpg

---
## Design Objectives

The goal was to design a planar, pin-jointed truss bridge across a narrow gorge in Ithaca that safely carries pedestrians while using as little material as possible.
Parameter: Specification
'''
Span: 12 m
Truss height: 2.0–3.0 m
Bridge width: 2.0 m
Maximum vertical load: 30 kN (uniformly distributed)
Minimum factor of safety: 2.0
Maximum vertical deflection: 25 mm
Supports: Pin and roller
'''

The load is shared symmetrically between two longitudinal trusses, and the final check includes the self-weight of the members.

## Initial Sketches and Truss Geometry
I started with the two traditional chord-form trusses to narrow down from. The Howe approach puts the long members in compression, which can result in buckling. Warren, on the other hand, drops the verticals and alternates tension and compression diagonals, so it needs fewer members per panel. I decided to go with the Warren approach for this reason.

![Initial design sketches]({{ "/assets/images/initial.jpg" | relative_url }}){: style="width: 100%"}
*Figure 1: Initial design sketches.*

![Bridge cross-section]({{ "/assets/images/cross.png" | relative_url }}){: .inline-image-r style="width: 250px"}
*Figure 2: The Warren with n panels has n + 1 bottom joints and n top joints (j = 2n+1), n bottom-chord members, n−1 top-chord members and 2n diagonals (m = 4n−1). With a pin (2 reactions) and a roller (1 reaction), m+r = 4n+2 = 2j. For n=6 that gives 23+3 = 26 = 2×13, so the truss is statically determinate.*

## Dimensioned Engineering Drawing
![Dimensioned engineering drawing]({{ "/assets/images/dimensioned.jpg" | relative_url }}){: style="width: 100%"}
*Figure 3: Bottom-chord joints 1-7 sit at 2.00 m spacing. Top-chord joints 8-13 sit at the panel midpoints (x = 1, 3, …, 11 m), 2.00 m above. Every diagonal member is 2.236 m and makes a 63.43-degree angle.*

## Free-Body Diagrams
Each truss carries 1.25 kN per meter. I split that load between the bottom joints based on how much deck each joint holds up: 2.000 m for the middle joints and 1.000 m for the two end joints. Each member's own weight (density × area × length × g) is split in half between its two end joints.
'''
Middle bottom joint: P = 1.25 kN/m × 2.00 m = 2.50 kN from people + truss weight → PL1 = 2.50 kN + 19.7 N = 2.52 kN
End joint: PL0 = 1.25 × 1.00 = 1.25 kN + 12.8 N = 1.26 kN 
Total weight of the truss members (one truss) = 282 N
'''

![Free-body diagram of one truss]({{ "/assets/images/forces.jpg" | relative_url }}){: style="width: 100%"} 
*Figure 4. Free-body diagram of one whole truss, with the load at every joint (people + truss weight) and the support reactions.*
'''
ΣFx = 0: Ax = 0 (no sideways load)
ΣM1 = 0, and the bridge is symmetric: Ay = Ly = half the total load = 7.641 kN each
'''
![Joint free-body diagrams]({{ "/assets/images/fbd.png" | relative_url }}){: style="width: 100%"} 
*Figure 5. Free-body diagrams of single joints for the method of joints. Unknown member forces are drawn as tension, so a negative answer means the member is actually in compression. Section a–a cuts the truss in two as a second check.*

## Member Force Analysis
I solved every joint by hand, starting at the pin 1 and working to the right. Each joint has only two unknown forces, so ΣFx = 0 and ΣFy = 0 are enough. Symmetry was used to solve the rest:

![Member forces]({{ "/assets/images/members.jpg" | relative_url }}){: style="width: 100%"}
*Figure 6. Force in each member, in kN (people + truss weight)*
'''
FS check (need FS >= 2.0)
Material: 6061-T6 aluminum, E = 68.9 GPa, Fy = 241 MPa
1) Tension members - 1.000in x 0.065in, A = 123.2 mm^2
   Capacity = Fy x A = 241 MPa x 123.2 mm^2 = 29.69 kN
   Worst: F3,4, F = 10.83 kN
   FS = 29.69 / 10.83 = 2.74
2) Compression members -  2.500in x 0.065in, I = 153,502 mm^4, r = 21.9 mm
   Buckling load: Pcr = pi^2xExI/ L^2
   Top chord, L = 2.000 m:  Pcr = 26.10 kN
   Diagonals, L = 2.236 m:  Pcr = 20.88 kN
   Top chord: F11,10, F = 11.46 kN -> FS = 26.10 / 11.46 = 2.28
   Diagonal:  F1,13, F = 7.13 kN -> FS = 20.88 / 7.13 = 2.93
'''
   All are above the minimum FS


## Material and Cross-Section Selection
I chose 6061-T6 aluminum for a few reasons. Tension members need to be strong for their weight (yield strength ÷ density). Compression members fail by buckling, which depends on stiffness (E), so they need to be stiff for their weight. Aluminum beats steel on both.
'''
σ = F/A = 10.83 kN / 123.2 mm^2 = 87.9 MPa for the tension member and σ = 11.46 kN / 320.8 mm^2 = 35.7 MPa
'''
**Material Comparison**
Al 6061-T6: E = 68.9 GPa, Fy = 241 MPa, p = 2700 kg/m^3, Fy/p = 89.3, p/(E^1/2) = 10.29 * 10^-3, Truss mass = 28.7 kg, Deflection = 18.9 mm
Steel A500-C: E = 200 GPa, Fy = 317 MPa, p = 7850 kg/m^3, Fy/p = 40.4, p/(E^1/2) = 17.55 * 10^-3, Truss mass = 65.4 kg, Deflection = 7.5 mm

**Use of round tubes:** A round tube is equally hard to buckle in every direction. It also puts the material far from the center, which makes it stiff for its weight.

To keep the design simple, I used only two tube sizes. All tension members use the smallest tube, Ø1.000″ × 0.065″, which is already strong enough. All compression members use Ø2.500″ × 0.065″, because they have to resist buckling

## Vertical Deflection
I used the unit-load (virtual work) method. First, I put a load of 1 pointing down at the middle bottom joint (joint 4) and found the force n in each member from that load. Then:
Deflection = Σ n·N·L / (A·E)
Here N is the real member force, and L, A and E are the member's length, cross-sectional area, and stiffness (Young's modulus). The load is spread evenly, so the bridge sags most in the middle.

Total deflection = 18.88mm <= 25mm so works within given constraints. 

## Total Structural Mass
'''
m = Σ ρ*Ai*Li, with ρ = 2700 kg/m^3
m = 2*(3.99 + 8.66 + 3.87 + 4.46 + 7.75) = 57.5kg
'''
## Design Iterations
I compared the Howe and the Warren truss. Both had 6 panels, a height of 2.0 m, and the same tube rule where there is one small tube size for the tension members and one larger size for the compression members. Both versions passed the factor of safety of 2.0 and the 25 mm sag limit, so the deciding factor was weight.

The Howe truss weighed 40.4 kg per truss and the Warren weighed 28.7 kg. The Howe was heavier because its long diagonals are in compression. Long compression members buckle easily, so the Howe needed a bigger 3.000" × 0.083" tube for them, while the Warren only needed 2.500" × 0.065" tubes. Since it was lighter, I chose the Warren for the final design.

## Final Design and Recommendations
**Final Design**
![Final design]({{ "/assets/images/final.jpg" | relative_url }}){: style="width: 100%"} Mass/Truss = 28.7kg, min FS = 2.28, deflection at midspan = 18.9mm

**Engineering Recommendations**
- Joints: Connect members with bolted plates at all 13 joints, with the member center lines meeting at one point so the joints act like the pins I assumed.
- Deck weight: I used the assignment's 30 kN as the total load. A real deck, cross beams and wind bracing add weight and need to be designed separately.
- Corrosion: 6061-T6 holds up well outdoors. Keep it from touching steel parts directly (use stainless bolts and insulating washers), because the two metals together corrode.
