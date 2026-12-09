---
layout: project
title: MAE 2020 Bridge Design
description: Design a bridge that satisfy the specifications while minimizing the amout of materials
featured: false   # change to true to always show this project on your home page
image: /assets/images/Bridge-trusses-types.png
---
<br>
**Handwritten calculations and process**

![Process and Calculations page 1]({{ '/assets/images/Bridge-work-pg1.jpeg' | relative_url }})

![Process and Calculations page 2]({{ '/assets/images/Bridge-work-pg2.jpeg' | relative_url }})

**Bridge Design Process**

When coming up with a design for the bridge, I wanted to stick with a simple but sturdy design that is seen all around the world: a normal truss design with zig-zaging trusses as supports (I learned that this is called a Warren Truss). I would first set the base of the triangles to be 4m long (as the span of the bridge needs to be 12m long and I designed it to have three members on the bottom of the bridge), the I set an arbitrary height between 2-3m.

When selecting the material, I decided to go with structural steel, which is something that was widely used for bridges. As for the cross-section geometry, I wanted to keep it simple as a rectangle. However, as I was thinking about it I realized that a solid tube would be way too heavy, so I decided to make it hollow tubes instead. 

Structural Steel Properties

| Property | Value |
|---|---:|
| Yield strength | 250 MPa |
| Elastic modulus | 200 GPa |
| Density | 7860 kg/m³ |
| Shear yield strength | 145 MPa |

Now to actually decide on the cross-section geometry, I first found the forces in the truss members without accounting for the truss weights. I found that truss BD and DF (symmetric) are the governing members (although it is true that CE carries more force, it is a tension member which are generally governed by yielding, while compression members can fail through buckling before reaching the material's yield strength.). I then found the minimum moment of inertia according to the limiting members, then searched online for hollow square tubes that have moment of inertia larger than the minimum value.

Hollow Square Steel Tube Cross Section

| Cross-section property | Value |
|---|---:|
| Outer dimensions | 55 × 55 mm |
| Wall thickness | 1.5 mm |
| Cross-sectional area, A| 321 mm² |
| Second moment of area, I | 153,300 mm⁴ |
| Weight per unit length | 24.72 N/m |

After finding a geometry that matches my requirements, I redid the member force analysis for the structure, this time including the weights of the members. 

Positive values represent tension, while negative values represent compression.

| Member(s) | Axial Force (N) | Type |
|---|---:|---|
| AB, FG | 6,910 | Compression |
| BC, EF | 6,745 | Tension |
| CD, DE | 114 | Compression |
| BD, DF | 8,530 | Compression |
| AC, EG | 4,317 | Tension |
| CE | 8,601 | Tension |

Finally I started checking to make sure my design works. I checked whether the structure satisfies the required minimum factor of safety of 2.0. For the factor of safety check, I checked failure by yielding for members in tension, and failure by buckling for members in compression. 

| Failure Mode | Governing Member | Factor of Safety | Required FS |
|---|---|---:|---:|
| Tensile yielding | CE | 9.33 | 2.0 |
| Compressive buckling | BD, DF | 2.22 | 2.0 |

Both calculated factors of safety exceed the required minimum of 2.0.

Finally, I checked the vertical deflection to make sure that it did not exceed the max 25mm.

| Member | Actual Force| Virtual Force|
|---|---:|---:|
| AB,FG | -6,910 | -0.6403 |
| AC,EG | 4,317 | 0.4000 |
| BC,EF | 6,745 | 0.6403 |
| BD,DF | -8,530 | -0.8000 |
| CD,DE | -114 | -0.6403 |
| CE | 8,601 | 1.2000 |

Calculating deflection: 

| Quantity | Value |
|---|---:|
| Calculated deflection at D | 2.6 mm |
| Maximum allowable deflection | 25 mm |

Since the calculated deflection is less than the allowable 25 mm, the truss satisfies the deflection requirement.