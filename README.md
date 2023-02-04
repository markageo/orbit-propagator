# orbit-propagator

A Keplerian orbit propagator written in MATLAB, with optional J2 perturbations. I originally wrote it for my undergraduate honours thesis, as part of my work on the TOLIMAN mission.

## What it does

- **`main.m`** propagates an orbit from TLE-style orbital elements. It plots the trajectory in the inertial (ECI) and Earth-fixed (ECEF) frames, plots the ground trace, and calculates the fraction of time spent in eclipse.

<p align="center">
<img src="images/ground_trace.png" alt="Ground trace plot" width="700"><br>
</p>

<p align="center"><em>Ground trace plot of satellite over earh. Read traces indicate the satellite is in sunlight, while black traces indicate the satellite is in eclipse.</em></p>


- **`viewing_time_heatmap.m`** calculates how long a satellite can observe Alpha Centauri per orbit, across a year of Sun positions and all orbital plane orientations (RAAN). Observations only count when the telescope points far enough away from the Sun and Earth.

<p align="center">
<img src="images/sun_heatmap.png" alt="Viewing time in sunlight" width="700"><br>
<img src="images/eclipse_heatmap.png" alt="Viewing time in eclipse" width="700">
</p>

<p align="center"><em>Alpha Centauri viewing time per orbit while the satellite is in sunlight (top) and in eclipse (bottom), against the Sun's right ascension (SRA) and the orbit's RAAN.</em></p>

## How it works

1. The initial elements are converted to classical orbital elements in SI units.
2. At each timestep, Kepler's equation is solved with Newton-Raphson iteration to get the satellite's true anomaly. If perturbations are enabled, J2 drift is applied to the RAAN, argument of perigee and mean motion.
3. The elements are converted to ECI position and velocity, then to ECEF and latitude/longitude.
4. A line-of-sight test between the satellite and the Sun determines when the satellite is in eclipse.
5. Viewing times of a target (such as Alpha Centauri) are computed by comparing line-of-sight vectors with minimum allowed angled between the sun and earth.

## Usage

Set the orbital elements at the top of either script, then run it in MATLAB from the repo root.
