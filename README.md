# Electronic Band Structure of Graphene

This repository contains a Jupyter notebook exploring the electronic band structure of graphene, the famous 2D material that played a central role in the 2016 Nobel Prize in Physics.

- Author: Gustavo Aguilar

## Overview

Graphene is a single layer of carbon atoms arranged in a hexagonal (honeycomb) lattice. Its unique electronic properties including linear dispersion (Dirac cones) near the Fermi level make it a fascinating system for studying 2D physics, Dirac fermions, and topological aspects of matter.

This notebook starts with simple 1D models (free electrons and electrons in a periodic potential) and then builds up to the tight-binding model for graphene. It calculates and visualizes the band structure, showing the characteristic Dirac points where the valence and conduction bands touch. The material is a perfect example of how topology and band structure can lead to interesting electronic behavior (massless Dirac fermions, high mobility, etc.).

The work connects directly to the 2016 Nobel Prize awarded to David Thouless, Duncan Haldane, and Michael Kosterlitz “for theoretical discoveries of topological phase transitions and topological phases of matter.” Graphene is one of the most studied real-world systems exhibiting topological features in its band structure.

## Physics / Math Background

### 1D Models
- **Free electrons**: Parabolic dispersion E(k) = ħ²k² / 2m (plane-wave solutions).
- **Quasi-free electrons**: Periodic lattice potential opens energy gaps at Brillouin zone boundaries (nearly-free electron model).

### Graphene Tight-Binding Model
Graphene consists of two interpenetrating triangular sublattices (A and B). Using the tight-binding approximation with nearest-neighbor hopping (parameter t), the Hamiltonian in momentum space is a 2×2 matrix. Diagonalizing it yields the famous dispersion relation:

E(𝐤) = ± t |1 + e^{i𝐤·𝐚₁} + e^{i𝐤·𝐚₂}|

Near the K and K' points (Dirac points) in the Brillouin zone, the dispersion becomes linear: E ≈ ± v_F |𝐤 - 𝐊|, where v_F is the Fermi velocity. This linear (conical) band structure is responsible for many of graphene’s exotic properties.

## Methods

- **1D band structure calculations**: Free and nearly-free electron models.
- **Graphene tight-binding model**: Construction of the 2×2 Hamiltonian in reciprocal space.
- **Visualization**: Energy bands along high-symmetry paths in the Brillouin zone, contour plots of the dispersion, and highlighting of the Dirac cones.
- **Languages and Libraries**:
  - Python 3
  - NumPy — numerical computations and array handling
  - Matplotlib — plotting band structures and Brillouin zone

## Results

The notebook produces:

- Comparison of 1D free-electron and periodic-potential band structures.
- Full tight-binding band structure of graphene showing the π and π* bands.
- Linear dispersion (Dirac cones) near the K and K' points.
- Visualization of the hexagonal Brillouin zone with high-symmetry points (Γ, M, K).

<img width="714" height="142" alt="Screenshot 2026-04-07 at 5 14 26 PM" src="https://github.com/user-attachments/assets/50f7f829-7a98-40a0-aad3-67531615e62c" />

<img width="715" height="376" alt="Screenshot 2026-04-07 at 5 14 42 PM" src="https://github.com/user-attachments/assets/f3cf0333-4c3c-4e8e-a5d7-3b9dfab5bca3" />


<img width="698" height="373" alt="Screenshot 2026-04-07 at 5 15 03 PM" src="https://github.com/user-attachments/assets/2d0e75b6-1743-4732-8dbe-5c79b51df2f7" />


<img width="539" height="559" alt="Screenshot 2026-04-07 at 5 15 50 PM" src="https://github.com/user-attachments/assets/5f7d70f8-a8f1-4207-92f0-38af5631b98b" />


<img width="705" height="377" alt="Screenshot 2026-04-07 at 5 17 03 PM" src="https://github.com/user-attachments/assets/d3b43c2d-ce2c-4f4e-88fe-aa38a76de470" />



<img width="713" height="393" alt="Screenshot 2026-04-07 at 5 17 30 PM" src="https://github.com/user-attachments/assets/861fe588-2500-4f05-9e6d-baecffd97efb" />



<img width="712" height="390" alt="Screenshot 2026-04-07 at 5 18 01 PM" src="https://github.com/user-attachments/assets/7265f92e-bf0e-4a0d-ab70-85dfb8b884d3" />



<img width="713" height="374" alt="Screenshot 2026-04-07 at 5 18 17 PM" src="https://github.com/user-attachments/assets/c6d39336-44cf-4690-a0c5-cfebe0018c7a" />


