# 🌍☀️ Three-Body Simulation: Sun–Earth–Moon System

A numerical physics simulation modeling the **gravitational dynamics** of the Sun–Earth–Moon system using **Newtonian mechanics**.  
This project demonstrates how orbital motion and energy conservation emerge from classical equations of motion solved via a **Runge–Kutta (RK4)** integration scheme.

---

## 🚀 Overview

This repository contains a Jupyter Notebook that simulates the **three-body gravitational problem** with realistic mass and distance ratios.  
It visualizes orbital trajectories and tracks the **kinetic, potential, and total energy** of the system to verify physical consistency.

---

## 🔬 Physics Background

The simulation is based on **Newton’s law of universal gravitation**:

\[
\vec{F}_{ij} = -G \frac{m_i m_j}{r_{ij}^3} \vec{r}_{ij}
\]

and the **second law of motion**:

\[
m_i \frac{d^2 \vec{r}_i}{dt^2} = \sum_{j \ne i} \vec{F}_{ij}
\]

The equations of motion are integrated numerically over time to obtain each body’s trajectory.

---

## ⚙️ Methodology

- **Integration method:** Runge–Kutta 4th order (RK4)  
- **Time step:** Adjustable (default optimized for 1 year simulation)  
- **Units:** Astronomical Units (AU), days, and solar masses  
- **Bodies:** Sun, Earth, and Moon  
- **Outputs:** Orbital trajectories, energy vs. time plots, and total energy conservation

---

## 📊 Features

✅ Realistic orbital paths  
✅ Energy conservation analysis (kinetic, potential, total)  
✅ Clean visualizations with scientific styling  
✅ Clear comments and structured sections (abstract, background, discussion)  
✅ No external dependencies beyond core Python libraries  

---

## 🧩 Usage

1. Clone this repository:
   ```bash
   git clone https://github.com/<your-username>/three-body-simulation.git
   cd three-body-simulation
   ```
2. Open the notebook:
   ```bash
   jupyter notebook three_body_sun_earth_moon_final_refined_with_energy.ipynb
   ```
3. Run all cells to reproduce the simulation and plots.

**Requirements:**
- Python ≥ 3.8  
- NumPy, Matplotlib, Jupyter  

Install dependencies:
```bash
pip install numpy matplotlib jupyter
```

---

## 📈 Results

- The notebook generates 2D orbital trajectories for the Sun–Earth–Moon system.  
- Energy plots confirm numerical stability and physical accuracy.  
- Demonstrates gravitational interactions and orbital resonance behavior.

---

## 🔭 Future Work

- Extend to **N-body** systems (e.g., adding other planets).  
- Implement **adaptive time-stepping** for precision.  
- Visualize 3D motion or relative barycentric coordinates.  
- Add comparison with real astronomical data.

---

## ✍️ Author

**Kareem Ali Al Dahshan**  
Physics & Computational Science Enthusiast  
*(Developed as part of self-driven research in celestial mechanics)*

---

## 🪐 License

This project is released under the **MIT License** — feel free to use and modify with credit.

---
