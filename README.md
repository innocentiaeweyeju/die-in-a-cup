# Die-in-a-Cup Simulation - Machine Dynamics Final Project

## Project Overview

For my Theory of Machine Dynamics final project, I animated a die's physical behavior when placed in a cup subject to external forces, leveraging Euler-Lagrange equations, the Hamiltonian function and rigid body transformations in the process.

To calculate the constraints and impact update laws, I utilized rigid body transformations to express the positions of each corner of the die in the coordinate frame of the cup by multiplying each die corner's position vector by the transformation matrix from die frame to cup frame. This allowed me to define 16 inequality constraints.

<p align="center">
<img width="509" height="315" alt="Screen Shot 2026-12-05 at 5 35 36 PM" src="https://github.com/user-attachments/assets/a1685f1d-7252-4743-b3cb-cac1b47fadcf" />


For internal impacts, I used the principle of conservation of momentum with a constraint impulse, lambda (λ). I substituted generalized velocities before and after impact into the derivative of the Lagrangian, computed the difference (Δ(dL/dq_dot)), and matched it to the constraint force directions scaled by λ.

This way, the simulation could react to collisions realistically while enforcing the geometric constraints derived from the drawing.

When the die’s corners approach the edges of the cup, the simulation detects those moments using my constraint functions, then updates the system’s velocities according to my impact update laws. The result is a “bouncing” behavior that visually resembles an elastic collision.

<p align="center">

https://github.com/user-attachments/assets/71070470-9f91-4ca1-b6f1-41cd189fc32e

All code can be found above this project overview.
