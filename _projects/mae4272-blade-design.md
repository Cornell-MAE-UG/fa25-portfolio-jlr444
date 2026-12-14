---
layout: project
title: Small Wind Turbine Blade Design
description: MAE 4272 Fluids and Heat Transfer Lab Design Project
technologies: [CAD, Blade element design, Wind tunnel testing, Data analysis, 3D printing (Accura 25)]
image: /assets/images/blade-cad.png
---

## Project overview

In MAE 4272 (Fluids and Heat Transfer Laboratory), my team of four was asked to design, 3D print and wind-tunnel test a three-blade rotor for a small wind turbine. The goal was to get as much mechanical power as possible at one fixed rotational speed, in a wind environment described by a Weibull distribution with an average speed of 4.59 m/s. The blades had to fit strict limits: at most 6 in long, at most 2 in of axial extent, a design speed of no more than 2,000 rpm, and loads within the 3.5 N·cm rating of the test rig's magnetic particle brake. Our target was about 3.0 W at 1,890 rpm.

## Design process

We chose a NACA 4412 airfoil because published small-turbine studies and our own earlier lift measurements showed it performs well at small angles of attack. The blade was built from eight radial stations. The chord is wide at the root, where the blade moves slowly and carries the highest bending load, and tapers toward the tip to reduce drag. The twist decreases from 30° at the root to 2.5° at the tip so that each section meets the relative wind at a useful angle. The final 5.854 in blade met every geometric limit, and a bending analysis gave a peak stress of 1.86 MPa, a factor of safety of about 30 for the printed resin.

![CAD model of the final blade]({{ "/assets/images/blade-cad.png" | relative_url }})
*Final blade geometry in CAD: eight radial stations, tapered chord and 30° to 2.5° twist.*

## Testing summary

We tested the rotor in the wind tunnel at three wind speeds: 4.30, 4.59 and 4.92 m/s, just below, at and just above the design condition. At each speed we started with almost no brake load and stepped the brake voltage up, recording rotor speed, torque and Pitot-tube wind speed at each step. From those measurements we calculated shaft power, power coefficient and tip speed ratio. Peak power was 0.47, 0.52 and 0.75 W at the three wind speeds, all at around 1,050–1,170 rpm rather than the 1,890 rpm we designed for. The power coefficient held steady at about 0.11 across all three runs, compared with the 0.55 we predicted. The blades stayed fully intact up to 2,487 rpm while several other teams' blades failed. The main lesson was that the reference design we adapted came from a much larger rotor running at higher Reynolds numbers. Its airfoil data overpredicted what our small blade could produce, and a second iteration would redesign the twist and chord using data for our actual operating conditions.

![Shaft power versus rotor speed at three wind speeds]({{ "/assets/images/blade-power-curve.png" | relative_url }})
*Measured shaft power versus rotor speed. Filled markers show the peak power at each wind speed.*

## My contribution

I worked on wind tunnel testing and data analysis. During testing, I helped run the brake-load sweeps at each wind speed and record rotor speed, torque and wind speed. Afterward, I processed the data: converting torque to SI units, calculating shaft power, power coefficient and tip speed ratio, and plotting power against rotor speed to find each run's peak operating point. I also compared those results with our design predictions to explain why the rotor peaked at a lower speed and power than expected.
