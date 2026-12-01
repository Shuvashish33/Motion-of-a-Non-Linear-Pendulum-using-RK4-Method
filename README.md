# Simple Pendulum Simulation Using the Fourth-Order Runge–Kutta Method (RK4)

## Project Overview

This project simulates the motion of a simple pendulum by numerically solving its nonlinear equation of motion using the fourth-order Runge–Kutta (RK4) method in Python.

The equation of motion is:

$$
\frac{d^2\theta}{dt^2}=-\frac{g}{L}\sin\theta
$$

To implement the RK4 method, the second-order differential equation is converted into two coupled first-order differential equations by defining:

$$
u=\theta,\qquad v=\frac{d\theta}{dt}
$$

The resulting system is:

$$
\frac{du}{dt}=v
$$

$$
\frac{dv}{dt}=-\frac{g}{L}\sin u
$$

These equations are solved numerically using RK4 to calculate the angular displacement and angular velocity at successive time steps.
## Objectives

- Implement the fourth-order Runge–Kutta method to solve a nonlinear differential equation.
- Simulate the angular displacement and velocity of a simple pendulum over time.
- Determine the oscillation period numerically using peak detection.
- Investigate the influence of time-step size and initial angular displacement on numerical accuracy.
- Compare numerical results with analytical predictions and experimental measurements.
- Examine the limitations of the small-angle approximation and the effects of larger initial angular displacements.

## Tools and Technologies

- Python
- NumPy
- Matplotlib (for visualization)

## Methodology

The simulation was implemented in Python using NumPy for numerical calculations. The initial conditions were set to an angular displacement of 1 radian (approximately 57.3°) and zero initial angular velocity.

The angular displacement was recorded throughout the simulation. The oscillation period was estimated using peak detection: since the pendulum starts at its maximum displacement, the time of the first subsequent maximum was taken as one complete period.

## Results and Validation

The simulation was performed using the following parameters:

- Pendulum length: 0.60 m
- Gravitational acceleration: 9.99 m/s²
- Initial angular displacement: 1 radian
- Initial angular velocity: 0 rad/s

To evaluate the numerical solution, the simulated period was compared with the nonlinear analytical prediction:

$$
T=4\sqrt{\frac{L}{g}}K\left(\sin\frac{\theta_0}{2}\right)
$$

where $K$ is the complete elliptic integral of the first kind and $\theta_0$ is the initial angular displacement.

The analytical period was calculated as approximately **1.641973 s**.

Two different time steps were investigated:

| Method | Time Step | Calculated Period |
|---|---:|---:|
| RK4 | 0.01 s | 1.640 s |
| RK4 | 0.001 s | 1.642 s |
| Nonlinear analytical | — | 1.641973 s |

With a time step of 0.01 s, the numerical result differed from the analytical prediction by approximately **0.1202%**. Reducing the time step to 0.001 s decreased the difference to approximately **0.0016%**.

This improvement demonstrates numerical convergence: reducing the integration time step brought the calculated period closer to the nonlinear analytical prediction.

## Limitations

Experimental validation could not be performed because the available experimental dataset did not specify the initial angular displacement. This information is essential because the period of a nonlinear pendulum depends on its initial amplitude. Without knowing the experimental release angle, a reliable comparison with our simulation, which uses an initial displacement of 1 radian, cannot be established.

Furthermore, the simulation assumes an ideal simple pendulum and does not account for effects such as air resistance, friction at the pivot, or the physical dimensions of the bob.

## Conclusion

The project demonstrates the application of the fourth-order Runge–Kutta method to the numerical solution of a nonlinear pendulum system. The simulated period showed very close agreement with the nonlinear analytical prediction. In particular, reducing the time step from 0.01 s to 0.001 s improved the agreement from approximately 0.1202% to 0.0016%.

These results support the accuracy of the RK4 implementation for the selected parameters and demonstrate the importance of time-step selection in numerical integration.
