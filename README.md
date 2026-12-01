# Simple Pendulum Simulation Using the Fourth-Order Runge–Kutta Method (RK4)

## Project Overview

This project investigates the oscillatory motion of a simple pendulum by numerically solving its equation of motion using the Fourth-Order Runge–Kutta (RK4) method in Python.

Unlike the small-angle approximation, which assumes that angular displacement is sufficiently small, this simulation uses the full nonlinear equation of motion:

\[
\frac{d^2\theta}{dt^2}=-\frac{g}{L}\sin\theta
\]

The second-order differential equation is converted into two coupled first-order differential equations and solved numerically using RK4.

## Methodology

The simulation calculates the angular displacement and angular velocity at successive time intervals using four intermediate slope estimates at each step. NumPy is used for numerical calculations, while Python's mathematical functions handle the trigonometric operations.

The oscillation period is determined through peak detection by identifying consecutive maximum angular displacements in the simulated motion. Since the pendulum initially starts from its maximum angular displacement with zero angular velocity, the time of its first subsequent positive maximum provides an estimate of one complete period.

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

## Expected Outcome

The project aims to evaluate the accuracy and reliability of RK4 in modelling simple harmonic and nonlinear oscillatory motion through comparisons between numerical calculations, analytical solutions, and experimental data.
