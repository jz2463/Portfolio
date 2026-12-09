---
layout: project
title: Bridge Problem
description: Statics Project
technologies:
featured: false   # change to true to always show this project on your home page
image: /assets/images/Statics Portfolio Title Pic.png
imagealt: 
---

> The challenge:
The Ithaca community is planning to construct a lightweight pedestrian bridge across a
narrow gorge. The bridge must support pedestrians safely while minimizing the amount of
material used in its construction.
You have been hired to develop a suitable truss design.

>Assumptions:
• gravity, g = 9.81 m/s^2

>I selected Alloy-5456-H116 first because it was the least dense option, still prioritizing a lightweight structure, out of the relatively strong Aluminum section in Appendix C Typical Properties of Selected Materials Used in Engineering from Ferdinand P. Beer's textbook, Statics and Mechanics of Materials.

>I began my analysis with a Free Body Diagram and Force Member Analysis. From here I used the Factor of Safety (FOS) requirement of 2 and the material properties to solve for the smallest cross-sectional area that would pass all FOS, buckling, and deflection requirements. 

![Project Work]({{ '/assets/images/Statics Portfolio-1.png' | relative_url }})

>I began my analysis with a Free Body Diagram and Force Member Analysis. From here I used the Factor of Safety (FOS) requirement of 2 and the material properties to solve for the smallest cross-sectional area that would pass all FOS, buckling, and deflection requirements.

>Member Force Analysis was completed with the Truss Simulator for JHU Engineering Innovation (https://ei.jhu.edu/truss-simulator/).

![Project Work]({{ '/assets/images/Statics Portfolio-2.png' | relative_url }})

>I used the Unit Load Method to solve for the minimum area needed due to deflection of the truss. I used the Truss Simulator for JHU Engineering Innovation (https://ei.jhu.edu/truss-simulator/) to assist with these calculations. 

![Project Work]({{ '/assets/images/Statics Portfolio-3.png' | relative_url }})

>The joints circled are where the self weight of the members are unsupported. 

>I tested if the self weight of this truss design with W360x32.9 would pass all requirements and found that it failed the buckling FOS. To resolve this, I found a shape with a slightly higher Iy in Appendix D Properties of Rolled-Steel Shapes of Ferdinand P. Beer's textbook, Statics and Mechanics of Materials. This was W130x23.8. I redid the FOS calculations and found that this shape passed. 

![Project Work]({{ '/assets/images/Statics Portfolio-4.png' | relative_url }})

>After all requirements passed I calculations the total weight of the 2 trusses.

>My next design was meant to test if a design with more spans, thus more material but lighter material would be more advantageous. I looked through the appendix for the section with the lowest density that I thought could reasonably be a truss (ex. not rubber). This section was timber, and I started with the strongest timber with the most noted material properties, Douglas Fir. 

![Project Work]({{ '/assets/images/Statics Portfolio-5.png' | relative_url }})

>Method of Sections to find the force in the top member, or the member with the highest magnitude force going through it and thus at risk of failing. 

![Project Work]({{ '/assets/images/Statics Portfolio-6.png' | relative_url }})
![Project Work]({{ '/assets/images/Statics Portfolio-7.png' | relative_url }})
![Project Work]({{ '/assets/images/Statics Portfolio-8.png' | relative_url }})

>I found that Buckling required the largest cross-sectional area to support its requirements. Given the Iy was based on a square cross-section, I found the dimensions of the area with a square root. *The actual value of the square root would be unrealistic to machine so I rounded up to 65mmx65mm which does not harm the safety of the truss.

>All requirements were taken into account when determining the cross-sectional area; thus this material and cross-section pass.

>I then determined the total mass of this truss design. It was much less than the first design and thus is better suited for the Ithaca community.

![Project Work]({{ '/assets/images/Statics Portfolio-9.png' | relative_url }})

>My final recommendation to safely minimizing the amount of material (mass) used in its construction is using a 6-span truss with each span being 2 meters wide and 2 meters tall, with diagonals as depicted. My recommendation for material is Douglas Fir, with a cross-section of 65mmx65mm.

>All vertical and horizontal members are 2m long and all diagonal members are around 2.83m long. All members have the same cross-section of 65mmx65mm.

