# Turbulence at Finite Reynolds Number & Chaos in the Kuramoto–Sivashinsky Equation  

## Overview

This project combines:

1. Experimental turbulence analysis at finite Reynolds number  
2. Nonlinear dynamics and chaos analysis of the Kuramoto–Sivashinsky equation (KSE)

The goal is to test Kolmogorov's K41 theory on real data and to investigate how chaotic dynamics are organized by invariant structures (equilibria and unstable periodic orbits).

# Part I — Finite Reynolds Number Turbulence

## Objectives

- Compute turbulence intensity and correlation lengths  
- Estimate integral and Kolmogorov scales  
- Compute and normalize the energy spectrum  
- Verify K41 scaling laws  
- Analyze structure functions and intermittency  

## Key Results

- Energy spectrum shows clear −5/3 inertial range scaling
- Second-order structure function scales ≈ l^(2/3)
- Third-order structure function supports the 4/5 law
- Flatness increases at small scales → evidence of intermittency
- Dissipation rate estimates from multiple methods are consistent

As Reynolds number increases:
- Inertial range widens
- Intermittency becomes stronger
- K41 agreement improves

# Part II — Chaos & Skeleton of the Attractor (KSE)

## Objectives

- Compute Lyapunov exponents  
- Estimate Lyapunov time  
- Identify equilibrium solutions  
- Detect unstable periodic orbits (UPOs)  
- Interpret invariant sets as the "skeleton" of chaos  

## Main Results

### Lyapunov Spectrum
- One positive exponent → chaotic dynamics  
- One zero exponent → time-shift symmetry  
- Lyapunov time ≈ 20 time units  

### Equilibria
Multiple unstable fixed points found.
Some are repeatedly shadowed by the chaotic trajectory → dynamically relevant.

### Unstable Periodic Orbits (UPOs)
- 5 distinct UPOs detected
- All unstable (large Floquet multipliers)
- Floquet times comparable to Lyapunov time

UPOs act as **building blocks of the attractor**, organizing the chaotic motion.

## Numerical Methods

- FFT-based spectral energy computation  
- Structure function implementation  
- Lyapunov exponent calculation via QR re-orthonormalization  
- Newton-type searches for equilibria and periodic orbits  
- Stability analysis via Floquet multipliers 
