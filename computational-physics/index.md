---
layout: page
title: Computational Physics
subtitle: Code, algorithms and simulations for understanding the physical world
permalink: /computational-physics/
---

Computation is how we bridge the gap between theory and experiment. This section covers the tools and methods I use daily — from MDAnalysis scripts to machine learning models and Monte Carlo simulations.

<div class="subsection-grid">
  <div class="subsection-card">
    <h3>MDAnalysis Guide</h3>
    <p>Practical Python tutorials for analysing molecular dynamics trajectories using the MDAnalysis library.</p>
  </div>
  <div class="subsection-card">
    <h3>Machine Learning</h3>
    <p>Applying ML methods to molecular simulation data — from dimensionality reduction to predicting membrane properties.</p>
  </div>
  <div class="subsection-card">
    <h3>Monte Carlo Methods</h3>
    <p>Random sampling, Metropolis algorithms and their applications in statistical physics and membrane modelling.</p>
  </div>
</div>

---

## MDAnalysis Guide

MDAnalysis is a Python library for analysing molecular dynamics trajectories. It is flexible, well-documented and integrates naturally with NumPy and matplotlib.

**Planned tutorials:**

1. **Getting started** — installing MDAnalysis and loading a trajectory
2. **Atom selections** — using the selection language to pick specific molecules
3. **Measuring distances and angles** — between atoms, residues and lipid headgroups
4. **Density profiles** — computing electron density and mass density across the bilayer
5. **Order parameters** — calculating lipid tail order parameters (S_CD)
6. **Leaflet identification** — using LeafletFinder to separate upper and lower leaflets
7. **Lateral diffusion** — computing mean squared displacement and diffusion coefficients
8. **Membrane thickness** — mapping bilayer thickness across the membrane surface
9. **Custom analysis** — writing your own analysis classes

**Example snippet:**

```python
import MDAnalysis as mda
from MDAnalysis.analysis import rdf

# Load simulation
u = mda.Universe('system.tpr', 'trajectory.xtc')

# Select phosphorus atoms (headgroup markers)
phosphorus = u.select_atoms('name P')

# Print number of lipids
print(f"Number of lipids: {len(phosphorus)}")
```

*Full tutorials with example data are coming soon.*

---

## Machine Learning

Machine learning offers powerful tools for extracting patterns from the high-dimensional data produced by molecular simulations.

**Topics to be covered:**

- **Dimensionality reduction** — PCA and t-SNE applied to lipid conformations
- **Clustering** — identifying distinct membrane states from simulation trajectories
- **Neural networks** — predicting membrane properties from lipid composition
- **Autoencoders** — learning compact representations of bilayer configurations
- **Gaussian process regression** — building surrogate models for expensive simulations

Each topic will include Python code using scikit-learn, PyTorch or TensorFlow, with a focus on making the concepts accessible to physicists who are new to ML.

*First tutorials are being drafted.*

---

## Monte Carlo Methods

Monte Carlo methods use random sampling to solve problems that are deterministic in principle but intractable in practice. They are fundamental to statistical physics and are widely used in membrane modelling.

**Planned content:**

- **The Metropolis algorithm** — deriving and implementing the basic MC method
- **Ising model** — simulating phase transitions on a 2D lattice
- **Lattice models of membranes** — modelling lipid domains and phase separation
- **Wang-Landau sampling** — estimating the density of states
- **Kinetic Monte Carlo** — simulating rare events in membrane dynamics

**Example: 2D Ising model**

```python
import numpy as np

def metropolis_step(lattice, beta):
    N = lattice.shape[0]
    i, j = np.random.randint(0, N, size=2)
    spin = lattice[i, j]
    neighbours = (
        lattice[(i+1)%N, j] + lattice[(i-1)%N, j] +
        lattice[i, (j+1)%N] + lattice[i, (j-1)%N]
    )
    delta_E = 2 * spin * neighbours
    if delta_E < 0 or np.random.random() < np.exp(-beta * delta_E):
        lattice[i, j] *= -1
    return lattice
```

*Full implementations with visualisations are on the way.*
