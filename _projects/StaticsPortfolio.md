---
layout: project
title: Statics Portfolio
description: Final statics project
technologies: Excel
featured: true   # change to true to always show this project on your home page
image: /assets/images/trusscover.png
imagealt: Sketch of 4 panel pratt truss
---



For this project I started by researching common types of trusses used in bridges, finding the Warren and Pratt truss. I did no more research into choosing one vs the other and chose the Pratt simply because I liked how it looked. I also decided to use pipes as my members since I knew they had high strength to weight ratios due to the material being away from the neutral axis, as well as high compressive strength along its axis which I knew would be useful since Pratt has vertical members. 

I sketched a simple Pratt truss with 4 panels and set the dimensions arbitrarily but within the constraints. I continued on to calculate the reactions at the endpoints and the forces at each joint while learning about tributary-width loading - a full unit of loading at joints with 2 horizontal members in the bottom chord, and a half unit of loading at the endpoints. Next I used the method of Joints to calculate all of the internal loads between members. I found joing 0,1,5 and 2, and used symmetry for the rest. The last thing I did by hand was calculating the factor of safety and deflection of one member(5-6). Setting some basic initial parameters for material and tube size. I found the loads due to the members connecting to joint 5 and applied half of that in my calculation. I also computed the buckling load on it which was higher than the individual forces which meant it governed. Using that I was able to get the factor of safety. Lastly I found the deflection using FfL/AE, with f being the amount the load contributes towards deformation.

This however was just enough work for one member so I needed to apply it to every one. Additionally I wanted to be able to adjust the sizes of each member to optimize for lowest mass while maintaining the FOS and deflection requirement. So using Claude I put the formulas for the one calculation into a spreadsheet that computed and compiled information for every member. This allowed me to adjust the height of the truss, the material properties, and the diameter and thickness for each member. The spreadsheet outputted the minimum factor of safety and total deflection and with a lot of testing of different values I found a pretty optimal structure. 

Using aluminum 6061, truss height of 2.50 m, and member dimensions: 
Bottom chord	30.4x0.61mm
Top chord	    75.6x1.52mm
End post	    85.7x1.72mm
Vertical	    22.6x0.46mm
Diagonal	    23.0x0.46mm

I was able to achieve a factor of safety of 2.01, and midspan deflection of 24.92 mm, and a total mass of both trusses of 36.97 kg.

The following are my hand calculations and the spreadsheet used to optimize the member sizes. 

![Page 1]({{ '/assets/images/1.jpg' | relative_url }})

![Page 2]({{ '/assets/images/2.jpg' | relative_url }})

![Page 3]({{ '/assets/images/3.jpg' | relative_url }})

![Page 4]({{ '/assets/images/4.jpg' | relative_url }})

![Page 5]({{ '/assets/images/5.jpg' | relative_url }})

![Page 6]({{ '/assets/images/6.jpg' | relative_url }})

![Spreadsheet1]({{ '/assets/images/image1.png' | relative_url }})
![Spreadsheet2]({{ '/assets/images/image.png' | relative_url }})