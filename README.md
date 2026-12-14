# Pilot–Aircraft Stability Analysis in MATLAB

This project uses transfer functions to model a pilot, elevator servo, and
aircraft in a closed feedback loop. It varies two pilot model parameters,
τ₁ and τ₂, and checks the closed-loop poles to map the stability region.

The script compares two parameter settings with step-response plots.
The setting (τ₁, τ₂) = (1, 1) is stable, while (5, 0.25) is unstable.

## How to run

Open `pilot_aircraft_stability.m` in MATLAB and click **Run**.
The script requires Control System Toolbox and generates a stability map
and two step-response plots.
