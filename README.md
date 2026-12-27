# MobiGuard-VEC: A Task Offloading Framework for Vehicular Edge Computing Using SUMO Simulation

Reproducible simulation pipeline and evaluation suite for **MobiGuard-VEC**, built with **Eclipse SUMO 1.18.0**, **TraCI**, and **Python** for a 5 km bidirectional highway.

## Overview
MobiGuard-VEC evaluates deadline- and contact-aware task offloading across:
- **Traffic densities:** 100, 200, 300, 400, and 500 vehicles (Krauss car-following, 60–110 km/h, `Δt = 0.2 s`, base seed `42`)
- **RSU deployments:** 5, 10, and 15 evenly spaced RSUs (15 configurations, 75 total runs)
- **Workload:** 7,707 synthetic Poisson tasks (`λ = 0.02 tasks/s/vehicle`) across 4 profiles (Lightweight, Compute-Intensive, Data-Intensive, Balanced)
- **Routing strategies compared:** `Local_Only`, `Nearest_RSU`, `Least_Loaded_RSU`, `Minimum_Completion_Time`, and `MobiGuard_VEC` (with feasibility gating against task deadline and remaining RSU contact time minus a `0.5 s` margin, plus local fallback)

<div align="center">

# 🚗⚡ MobiGuard-VEC
### Mobility- & Deadline-Aware Task Offloading for Vehicular Edge Computing

[![SUMO 1.18.0](https://img.shields.io/badge/SUMO-1.18.0-007ACC?style=for-the-badge)](https://eclipse.dev/sumo/)
[![Python](https://img.shields.io/badge/Python-3.10%2B-3776AB?style=for-the-badge&logo=python&logoColor=white)](https://www.python.org/)
[![Runs](https://img.shields.io/badge/Experiments-75%20Runs%20(Seed%2042)-2EA043?style=for-the-badge)](#benchmark-snapshot)
[![University of Delhi](https://img.shields.io/badge/University%20of%20Delhi-M.Sc.%20CS-6B21A8?style=for-the-badge)](#academic-context)

**A reproducible Eclipse SUMO + TraCI + Python simulation framework that knows *when* to offload to a Roadside Unit—and *when* to keep a task safely on the car.**

</div>

---

## 💡 Why MobiGuard-VEC?

On a busy highway (**60–110 km/h**), connected vehicles flash past Roadside Units (RSUs) in seconds. Always sending tasks to the nearest RSU triggers two classic failures:
1. **Queue Meltdown** — Shared FCFS queues back up fast under heavy traffic.
2. **Mid-Task Disconnects** — Cars exit the RSU coverage zone before their offloaded job finishes.

**MobiGuard-VEC** acts as a lightweight **feasibility gatekeeper** with a local fallback valve: before offloading a job, it checks whether a candidate RSU can finish **before both the task deadline and the remaining contact window (minus a `0.5 s` safety margin)**. If no RSU looks safe, the job runs onboard instead.

---

## 🔄 Pipeline at a Glance


[ Eclipse SUMO 1.18.0 ] ──► [ TraCI Position Sampling (Δt = 0.2 s) ]
        5 km Highway               100–500 Vehicles, Krauss Model
                                            │
                                            ▼
[ 75-Run Audit & Plots ] ◄── [ MobiGuard-VEC Routing & FCFS Queue ] ◄── [ RSU Contact & Censoring ]
  Pareto, CDF, Gap Audit      Deadline + Sojourn Check + Fallback        5 / 10 / 15 RSUs + Interpolation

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
