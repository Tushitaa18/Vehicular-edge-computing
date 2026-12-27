# MobiGuard-VEC: A Task Offloading Framework for Vehicular Edge Computing Using SUMO Simulation

Reproducible simulation pipeline and evaluation suite for **MobiGuard-VEC**, built with **Eclipse SUMO 1.18.0**, **TraCI**, and **Python** for a 5 km bidirectional highway.

## Overview
MobiGuard-VEC evaluates deadline- and contact-aware task offloading across:
- **Traffic densities:** 100, 200, 300, 400, and 500 vehicles (Krauss car-following, 60–110 km/h, `Δt = 0.2 s`, base seed `42`)
- **RSU deployments:** 5, 10, and 15 evenly spaced RSUs (15 configurations, 75 total runs)
- **Workload:** 7,707 synthetic Poisson tasks (`λ = 0.02 tasks/s/vehicle`) across 4 profiles (Lightweight, Compute-Intensive, Data-Intensive, Balanced)
- **Routing strategies compared:** `Local_Only`, `Nearest_RSU`, `Least_Loaded_RSU`, `Minimum_Completion_Time`, and `MobiGuard_VEC` (with feasibility gating against task deadline and remaining RSU contact time minus a `0.5 s` margin, plus local fallback)

## Repository Structure
- `Vehicular_edge.ipynb` — Simulation, contact-duration/censoring audit, FCFS scheduling, and visualization pipeline
- `MobiGuard_VEC/` — Exported simulation artifacts (verify exact folder names in your repo)
- `MobiGuard_VEC_Preliminary_Results/` — Consolidated 75-run CSV summaries
- `MobiGuard_VEC_Research_Visualizations/` — Exported plots and diagnostics

## Setup & Reproduction
1. Install **Eclipse SUMO 1.18.0** and `sumo-tools`, then set `SUMO_HOME=/usr/share/sumo` (adjust for your OS).
2. Install Python dependencies (`numpy`, `pandas`, `matplotlib`, `seaborn`, `traci`).
3. Run the notebook/scripts sequentially with `RANDOM_SEED = 42` so trajectory generation precedes task assignment.

## Academic Context
- **Author:** Tushitaa Narayan Ojha
- **Supervisor:** Prof. Dilip Senapati
- **Program:** M.Sc. in Computer Science, Department of Computer Science, University of Delhi (December 2026)
