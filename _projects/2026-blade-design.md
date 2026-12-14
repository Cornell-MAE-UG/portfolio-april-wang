---
layout: project
title: Wind Turbine Blade Design
description: MAE 4272 Wind Turbine Blade Design, Testing, and Analysis
technologies: [LabView VI, XFLR5, MATLAB, Fusion]
image: /assets/images/wind-turbine-blade-power-curves.png
---
**Project Overview:**<br>
The final project for MAE 4272 Fluids and Heat Transfer Laboratory was to design and test the blades of a small-scale wind turbine. Throughout the semester, several labs leading up to this project had provided a deeper understanding of airfoils and fluid flow through an experimental lens. These included building a pressure transducer and building a LabView Virtual Instrument (VI) to measure wind velocity from a pitot-static tube, generating power curves from testing a small-scale wind turbine in a wind tunnel, and developing an engineering model to estimate aerodynamic and structural loads on a wind turbine. The goal of the final project was to combine this accumulated knowledge to design, test, and analyze a blade from start to finish. 

**Design Process:**<br>
Given some fixed parameters, including max span and axial extent, material properties, operating rpm and torque limits from the testing setup, and operating wind speed from a Weibull distribution, my group chose an objective to maximize average power production under the Weibull distribution. To do this, we designed our blade to maximize power output at a target velocity of 5.35 m/s (the speed that contributes most towards power contribution), while also ensuring our blade remained within the operating limits and structurally sound at all wind speeds we would test. 

![XFLR5 plots]({{ "/assets/images/wind-turbine-blade-xflr5-plots.png" | relative_url }}){: .inline-image-l style="width: 250px; margin-right: 25px"}

Having some prior information from testing and analyzing a blade with the same design constraints, we attempted to optimize key airfoil parameters to generate maximum power at our target speed, including span, chamber, orientation, taper, and twist. We chose the SD7003 for our airfoil profile, which is positively chambered and had the highest lift-to-drag ratio at our expected Reynolds number out of the airfoils we analyzed in XFLR5. We also chose the pitch distribution so that the angle of attack would remain constant along the blade span, ideally at the angle of attack that our profile generates the most lift-to-drag. To ensure our design would remain within the operating limits of 3.5 N·cm torque and 2000 rpm and not break given the material properties, we estimated the net aerodynamic torque and bending stress that the blade would experience using aerodynamic and beam theory.

![Blade CAD]({{ "/assets/images/wind-turbine-blade-CAD.jpg" | relative_url }}){: .inline-image-r style="width: 150px; "}

We made the CAD of the blade in Fusion by lofting airfoil profiles at several points along the span, which we submitted for external 3D printing.

<div style="clear: left"></div>

**Testing Summary:**<br> 
To assess our blade performance, we developed an experimental protocol. Our goal was to test whether our blade would reach our expected power of 2.7 W at the design wind speed, whether our blade efficiency would peak near the expected wind speed of 5.35 m/s and near the design tip speed ratio (TSR), and whether our blade would operate within the operating limits of 2000 rpm and 3.5 N-cm. The experimental setup included a wind turbine, a torque-brake that applied an opposing torque on the blade to simulate power production, and a LabView VI setup that could output the brake torque , the rotation rate  (converted from rpm to rad/s), wind speed U, and power generated P. We collected these values at four wind speeds, incrementing the torque brake voltage until our blade stalled. From there, we could plot the power curves of power vs. rotation rate at each wind speed as well as efficiency curves of Cp vs. TSR to analyze our blade’s performance.

![Power Curves]({{ "/assets/images/wind-turbine-blade-power-curves.png" | relative_url }}){: .inline-image-r style="width: 250px; "}

Our blade was designed to maximize power at a design wind speed of 5.35 m/s and tip speed ratio of λ = 5, but it did not meet these goals. At the design wind speed, it produced 1.3 W (Cₚ ≈ 0.14), about half of our 2.7 W target, and it stalled near λ ≈ 7 before reaching its design operating point. Its efficiency also increased with wind speed, so when weighted by the Weibull distribution, its contribution to average power peaked near 5.6 m/s instead of at the design wind speed, capturing about 52% of our target within the tested range. The design stayed within the brake torque limit but required operating above 2000 rpm. Overall, the blade produced useful power, but not at the conditions it was designed for.

**My Role:**<br> 
During the project process, every group member contributed pretty evenly. We collectively decided on our objective, chose an airfoil profile, decided on our experimental protocol, and conducted testing. I worked on the script to check that our blade design would remain within operating limits and focused on that portion for the final report.
