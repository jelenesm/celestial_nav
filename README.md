# Celestial Navigation

Notebooks on orbital mechanics — from launching off Earth into low Earth orbit, to flying a real porkchop-optimized round trip to Mars on actual elliptical heliocentric orbits.

![Earth → Mars → Earth round-trip animation](earth_mars_animation.gif)

## Notebooks

### [earth_mars_trajectory.ipynb](earth_mars_trajectory.ipynb) — Earth ↔ Mars round-trip

Models a spacecraft mission from Earth to Mars and back using **real elliptical heliocentric orbits** (eccentricities $e_\oplus = 0.0167$, $e_\mathrm{Mars} = 0.0934$, with the actual longitudes of perihelion) and solves the **Lambert problem** for each transfer leg.

Covers:
- Two-body Keplerian motion and Kepler's equation (time → position on each ellipse)
- The Hohmann transfer as an idealized closed-form reference (~2,946 / 2,650 m/s, ~259-day TOF)
- Lambert's problem in the universal-variable formulation with Stumpff functions
- A 2D **porkchop scan** over (launch date, time of flight) to find the minimum-Δv launch window
- A round-trip profile — Earth → Mars → wait → Mars → Earth — with the wait time and cycle length falling out of a second porkchop scan
- Animated visualizations of the actual eccentric trajectories (above)

### [launch_to_orbit.ipynb](launch_to_orbit.ipynb) — Launch to LEO

A 2D simulation of a rocket launch from Earth's surface to low Earth orbit, with an animation overlaying trajectories at progressively lower Δv budgets — showing how insufficient Δv causes the rocket to arc back into the surface instead of achieving orbit.

Two-body Keplerian motion around a point-mass Earth, no atmosphere, with a simple linear-time pitch program rotating thrust from vertical to horizontal. Thrust shuts off when accumulated Δv reaches the target, exposing the orbital threshold around ~10 km/s in this single-burn model.
