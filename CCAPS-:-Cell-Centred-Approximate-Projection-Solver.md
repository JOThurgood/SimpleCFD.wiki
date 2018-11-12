# Overview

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

### Caution

* The code will let you set `dx \neq dy` in `control.f90` but some of the equations have used them, so it isn't robust for an irregular grid (yet, and likely never). 

### The Algorithm

Currently, the core algorithm is more-or-less as described in Chapter 14 of this excellent book http://bender.astro.sunysb.edu/hydro_by_example/CompHydroTutorial.pdf

However, because I haven't yet written a multigrid solver, the poisson equations are solved via Gauss-Seidel iteration. This seems just as good in terms of errors but is _much worse_ in terms of iterations required for each projection.

Viscosity is implemented as discussed in Bell, Coella and Howell 1991 (10.2514/6.1991-1560) except for using approximate projection and different gradient limiting. 


# Test Cases

These tests are built in and can be configured in `initial_conditions.f90` and `control.f90` in an obvious fashion (Minions test is the default setup).

## Inviscid tests 
### Minions' Convergence Test

A simple doubly-periodic velocity field that has an analytical solution (simple translation in time). Allows computation of an error norm relative to the analytical solution, to act as a convergence test.

The following plot shows the L2 norm of CCAPS running with no gradient limiters:
![](https://github.com/JOThurgood/SimpleCFD/blob/master/projection_methods/CCAPS/tests/minions_convergence_test/convergence.png)


which confirms the code has second-order convergence (the slope shown is the expected second order slope based on the error in the lowest resolution case).

### Double-periodic shear layer

Write something insightful about this test here.

The output at `t_end=1` with `cfl=0.8` and `nx=128` `nx=ny` 

![](https://github.com/JOThurgood/SimpleCFD/blob/master/projection_methods/CCAPS/tests/shear_test/128_output/u.png)
![](https://github.com/JOThurgood/SimpleCFD/blob/master/projection_methods/CCAPS/tests/shear_test/128_output/v.png)
![](https://github.com/JOThurgood/SimpleCFD/blob/master/projection_methods/CCAPS/tests/shear_test/128_output/curlu.png)
![](https://github.com/JOThurgood/SimpleCFD/blob/master/projection_methods/CCAPS/tests/shear_test/128_output/divu.png)

Note I haven't took care to make sure the divergent colour bars have the white set on zero, so there is an impression of lots of 'positive divergence/vorticity' outside of the shear layer concentrations - this isn't the case, its just that zero has been automatically assigned a pinkish colour instead of white. It actually does very well. 

The above can also be compared to the pyro code's results for the same problem at http://python-hydro.github.io/pyro2/incompressible_basics.html

### Gauss-Seidel pollution test

This is documented elsewhere in the wiki (except it isn't yet, so put a link here when you add a page)

## Viscous Tests

### Inviscid minion

Extension of minion's problem to viscous case . Diffuses to equilibrium, but still provides an analytical reference.

### Lid-driven cavity

### Gauss-Seidel diffusion equation test

This is documented elsewhere in the wiki (except it isn't yet, so put a link here when you add a page)


## Future expansion

* Intend to add viscosity and other effects to continue learning about projection methods
* non-periodic boundaries
