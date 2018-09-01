# advect_1d_FD.f90

Solves the 1D linear advection equation

<a href="https://www.codecogs.com/eqnedit.php?latex=a_t&space;&plus;&space;u&space;a_x&space;=&space;0" target="_blank"><img src="https://latex.codecogs.com/gif.latex?a_t&space;&plus;&space;u&space;a_x&space;=&space;0" title="a_t + u a_x = 0" /></a>

in a finite domain subject to periodic boundary conditions with first order finite differencing schemes.  

User can choose to use either an upwind method, or FTCS (forward time centred space). One of those choices is a bad idea!

The main use of this code is to

1. Demonstrate that FTCS is unconditionally unstable regardless of CFL condition (i.e. choice on timestep)
2. Demonstrate that upwinding is stable for C <= 1
3. Demonstrate that C=1 for upwinding produces a perfect translation of the initial condition
4. Demonstrate that C<1 introduces numerical diffusion of the profile during the evolution  


