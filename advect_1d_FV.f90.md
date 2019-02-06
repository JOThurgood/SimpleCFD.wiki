Solves the 1D linear advection equation in conservative form
```
a_t + [f(a)]_x=0
f(a) = u*a
a=a(x,t) (user defined)
u=constant (user defined)
``` 

for given initial conditions and control variables, with periodic boundaries, using a second order finite volume predictor corrector scheme and optional gradient limiters.


The main use of this code is to:

1. C<1 demonstrate spurious oscillation (in addition to numerical diffusion). Relates to Godunov's Theorem. Easiest to see with top hat initial condition.
2. See the effect of different gradient limiters on the solution

The code is more "complicated" than it needs to be for such a simple task, which could other wise be coded as a rather simple script. It is broken into various modules and subroutines in anticipation of the requirements of a more sophisticated hydrodynamics code, where such a structure would be useful. 

Update - the code will now allow `t_end` to be set negative, and solves backwards in time. For linear advection this just amounts to choosing a negative `dt` and reversing the sense of the "upwinding" in the Riemann solve.


## User setup

### User set conditions

All modules and subroutines are self-contained within the single text file since it is so short.

It is intended the user change user_control and (if you like) initial_conditions

It is fairly self explanatory:
*list the vars


### Compiling and running the code

Since its all in one file something like this should do:

gfortran advect_1d_FV.f90 -o advect_1d_FV 

./advect_1d_FV

However, there is also a simple makefile. 

### Output 

The code saves the coordinates xb and the function a(x) as .dat files at the step it is terminating (either according to nsteps or t_end) to the current working directory. It also calls a simple python script to automatically render a simple plot of xb vs a(x). This is called "output.png" 

You should be able to quickly clean this stuff up with "make clea" and "make cleanall" 

## Examples 
### Spurious oscillations and gradient limiting

say something like "! When CFL<1, if limiters off shows spurious oscillations in addition to numerical diffusion (as opposed to just diffusion in first order method w/ appropriate upwinding?) This highlights issues relating to Godunov's theorem and that in order to have a second-order accurate solution that is monotonic (doesn't introduce new minima and maxima) that the method itself must be nonlinear. Easiest to see for tophat initial condition."

(they are original comments from the preamble) 

### Another example

### See also 
This particular code's history is an independent Fortran implementation of the algorithms discussed in Chapter 4 of this excellent book http://bender.astro.sunysb.edu/hydro_by_example/CompHydroTutorial.pdf (he also provides python scripts to do the same sort of solves if you are interested to see the different approaches). 