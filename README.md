# Electronic Band Structure of Graphene

This repository contains a Jupyter notebook exploring the electronic band structure of graphene — the famous 2D material that played a central role in the **2016 Nobel Prize in Physics** (David Thouless, Duncan Haldane, and Michael Kosterlitz) for theoretical discoveries of topological phase transitions and topological phases of matter.

- Author: Gustavo Aguilar

## Overview

Graphene is a single layer of carbon atoms arranged in a hexagonal (honeycomb) lattice. Its unique electronic properties — linear dispersion relation near the Dirac points, massless Dirac fermions, and topological features — make it one of the most studied 2D materials.

This notebook begins with simple 1D models (free electrons and electrons in a periodic potential) and progresses to the tight-binding model for graphene. It visualizes the band structure, highlights the Dirac cones, and shows the hexagonal Brillouin zone.

## Physics / Math Background

### 1D Models
- **Free electrons**: Parabolic dispersion $E(k) = \frac{\hbar^2 k^2}{2m}$.
- **Quasi-free electrons**: Periodic potential opens band gaps at Brillouin zone boundaries.

### Graphene Tight-Binding Model
Graphene has two sublattices (A and B). The nearest-neighbor tight-binding Hamiltonian leads to the dispersion:

 $E(\mathbf{k}) = \pm t \left| 1 + e^{i \mathbf{k} \cdot \mathbf{a}_1} + e^{i \mathbf{k} \cdot \mathbf{a}_2} \right|$.

Near the K and K' points the bands touch linearly, giving the famous Dirac cones.

## Methods

- Numerical construction of the tight-binding Hamiltonian in reciprocal space.
- Evaluation of energy bands along high-symmetry paths (Γ → M → K → Γ).
- Visualization of the full 2D dispersion and Dirac points.
- **Libraries**: Python, NumPy, Matplotlib.

## Results

The notebook produces several key plots:

### 1D Potential and Wavefunctions
**Insert image from Cell 6** (periodic potential with atomic positions)

**Insert image from Cell 8** (1D band structure with gaps)

### Graphene Lattice and Brillouin Zone
**Insert image from Cell 15 or 20** (graphene lattice / moiré lattice visualization if present, or the real-space honeycomb lattice)

**Insert image from Cell 23** (Brillouin zone with high-symmetry points and path)

### Band Structure Plots
**Insert image from Cell 27** (full tight-binding band structure along high-symmetry path)

**Insert image from Cell 28** (zoom or 3D view of the Dirac cones if generated)

**Insert image from Cell 35 or 41** (contour plot or additional dispersion visualization)

**Insert image from Cell 47** (final band structure or Dirac point highlight)

These plots clearly show:
- Linear dispersion (Dirac cones) at the K and K' points.
- Valence and conduction bands touching at the Fermi level (zero bandgap semimetal behavior).
- Hexagonal symmetry of the Brillouin zone.
