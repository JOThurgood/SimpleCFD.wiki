# Overview 

This is a version of the Cell Centred Approximate Projection Solver [CCAPS](https://github.com/JOThurgood/SimpleCFD/wiki/CCAPS-:-Cell-Centred-Approximate-Projection-Solver) for the specific case of a time-independent background state in hydrostatic equilibrium (HSE). It allows for atmospheric compression / expansion effects, and so is not fully incompressible (but is still "sound-proof"). 

The code has been split into different versions because tracking options for the various classes of model equations and extra physics options was becoming unwieldy. Given the main objectives of SimpleCFD, the extra reproduction of core code is acceptable given the gains in clarity, etc.

# Model / Algorithm 
`ccaps_atm_const` solves the equations:

BLAH! 

Using (more-or-less) the method outlined in [Chapter 15 of this book.](http://bender.astro.sunysb.edu/hydro_by_example/CompHydroTutorial.pdf) 

**For further details (such as how to build, run, setup a problem) see also the [main CCAPS wiki.](https://github.com/JOThurgood/SimpleCFD/wiki/CCAPS-:-Cell-Centred-Approximate-Projection-Solver)**

# Test cases

These tests are built in and can be configured in `initial_conditions.f90` and `control.f90`.

## Homogeneous sanity checks
The code can run the same homogeneous density cases (minion and shear) as the main CCAPS code and finds agreement. 

## Maintenance of a stable atmosphere 

## Rayleigh Taylor Instability 

Can be run for an RTI and compared to CCAPS_vardens (ADD LINK), which is a variable density / no background state solver. Put figures here.

## Buoyant bubble 

Can also be compared to CCAPS_vardens. Put figures here. 