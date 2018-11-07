## Overview

CCAPS solves the incompressible flow equations 

`put equations here`

using a "projection method". 

In short, it consists of (1) an explicit treatment of the advection using a dimensionally-unspilt, second-order accurate finite volume method (Godunov? double check) and (2) simultaneous projection of the resulting velocities onto the constraint manifold and pressure update by the solution of a Poisson equation (at both the half-and full time levels).

### Using the code

* No post-compile input decks - user setup required before compilation (don't worry, its lightweight and compiles fast)
* User should principally edit two files to configure a simulation
* `initial_conditions.f90` - set your conditions on the velocity field and other simulation data in a simple loop, or select pre-configured test cases.
* `control.f90` - user control variables and options (e.g., end time, max number of steps, grid and domain size, slope limiters ...)
* IO is basic at the moment - typical simple python image plots dumped at end of run. See `diagnostics.f90` and the files in `python_plotting` for ideas if you need to modify.
* To build it type `make`
* To remove the compiled binary and the output data, type `make clean`
* To use debugging flags uncomment the relevant lines in `makefile`

### The Algorithm

Currently, more-or-less as described in Chapter 14 of this excellent book http://bender.astro.sunysb.edu/hydro_by_example/CompHydroTutorial.pdf

However, because I haven't yet written a multigrid solver, the poisson equations are solved via Gauss-Seidel iteration. This seems just as good in terms of errors but is _much worse_ in terms of iterations required for each projection.

## Test Cases

### Minions' Convergence Test

A simple doubly-periodic velocity field that has an analytical solution (simple translation in time). Allows computation of an error norm relative to the analytical solution, to act as a convergence test.

The following plot shows the L2 norm of CCAPS running with no gradient limiters:

image

which confirms the code has second-order convergence (the slope shown is the expected second order slope based on the error in the lowest resolution case).

### Double-periodic shear layer

 

### Future expansion

* Intend to add viscosity and other effects to continue learning about projection methods
* non-periodic boundaries
