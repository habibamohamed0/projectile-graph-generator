# Projectile Motion Simulation (Python)

## Overview
This is a computational physics simulation built in Python that models the trajectory of a projectile under the influence of gravity. 

**Note:** This was a Semester 1  physics project. The primary goal was to explore data visualization and scientific computing by translating standard kinematics equations into a programmatic model. 

The script calculates and plots spatial data for an object's flight path, comparing how different launch angles affect both the maximum distance and the total time of flight.

## Features
*   **Interactive Parameters:** Prompts the user to input a custom initial velocity via the console.
*   **Multi-Trajectory Visualization:** Automatically simulates and plots three distinct launch angles (30°, 45°, and 60°) simultaneously for direct comparison.
*   **Flight Time Calculation:** Dynamically computes the total time of flight for each angle and displays the precise time (rounded to two decimal places) inside the graph's legend.
*   **Scientific Plotting:** Utilizes Matplotlib to generate a comprehensive 2D grid graph tracking distance (x-axis) versus height (y-axis).

## Technologies Used
*   **Language:** Python 3
*   **Libraries:** 
    *   `numpy` (for trigonometric calculations and linear space array generation)
    *   `matplotlib.pyplot` (for plotting and rendering the visual graph)
