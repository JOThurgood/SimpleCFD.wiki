# Overview 

This is a version of the Cell Centred Approximate Projection Solver [CCAPS](https://github.com/JOThurgood/SimpleCFD/wiki/CCAPS-:-Cell-Centred-Approximate-Projection-Solver) for the specific case of a time-independent background state in hydrostatic equilibrium (HSE). It allows for atmospheric compression / expansion effects, and so is not fully incompressible (but is still "sound-proof"). 

The code has been split into different versions because tracking options for the various classes of model equations and extra physics options was becoming unwieldy. Given the main objectives of SimpleCFD, the extra reproduction of core code is acceptable given the gains in clarity, etc.

# Model / Algorithm 
`ccaps_atm_const` solves the equations:

<a href="https://www.codecogs.com/eqnedit.php?latex=\frac{\partial&space;\mathbf{u}}{\partial&space;t}&space;&plus;&space;\left(&space;\mathbf{u}\cdot\mathbf{\nabla}&space;\right&space;)\mathbf{u}&space;&plus;&space;\frac{\beta_0}{\rho}&space;\nabla&space;p^{\prime}&space;=&space;\frac{\rho^{\prime}}{\rho}&space;\mathbf{g}" target="_blank"><img src="https://latex.codecogs.com/gif.latex?\frac{\partial&space;\mathbf{u}}{\partial&space;t}&space;&plus;&space;\left(&space;\mathbf{u}\cdot\mathbf{\nabla}&space;\right&space;)\mathbf{u}&space;&plus;&space;\frac{\beta_0}{\rho}&space;\nabla&space;p^{\prime}&space;=&space;\frac{\rho^{\prime}}{\rho}&space;\mathbf{g}" title="\frac{\partial \mathbf{u}}{\partial t} + \left( \mathbf{u}\cdot\mathbf{\nabla} \right )\mathbf{u} + \frac{\beta_0}{\rho} \nabla p^{\prime} = \frac{\rho^{\prime}}{\rho} \mathbf{g}" /></a>


<a href="https://www.codecogs.com/eqnedit.php?latex=\frac{D&space;\rho}{D&space;t}&space;&plus;&space;\rho&space;\mathbf{\nabla}\cdot\mathbf{u}&space;=&space;0" target="_blank"><img src="https://latex.codecogs.com/gif.latex?\frac{D&space;\rho}{D&space;t}&space;&plus;&space;\rho&space;\mathbf{\nabla}\cdot\mathbf{u}&space;=&space;0" title="\frac{D \rho}{D t} + \rho \mathbf{\nabla}\cdot\mathbf{u} = 0" /></a>

<a href="https://www.codecogs.com/eqnedit.php?latex=\mathbf{\nabla}\cdot\left(&space;\beta_{0}&space;\mathbf{u}&space;\right)=&space;0" target="_blank"><img src="https://latex.codecogs.com/gif.latex?\mathbf{\nabla}\cdot\left(&space;\beta_{0}&space;\mathbf{u}&space;\right)=&space;0" title="\mathbf{\nabla}\cdot\left( \beta_{0} \mathbf{u} \right)= 0" /></a>

where <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\beta_{0}&space;=&space;\rho_{0}^{1/\gamma}" target="_blank"><img src="https://latex.codecogs.com/gif.latex?\inline&space;\beta_{0}&space;=&space;\rho_{0}^{1/\gamma}" title="\beta_{0} = \rho_{0}^{1/\gamma}" /></a>. 

The above are obtained from the usual equations by defining a horizontally averaged base state that consists of a "background" density which is in hydro-static equilibrium and subtracting the quantities off, i.e.

<a href="https://www.codecogs.com/eqnedit.php?latex=\rho(x,y,t)&space;=&space;\rho_{0}(y)&space;&plus;&space;\rho^\prime(x,y,t)" target="_blank"><img src="https://latex.codecogs.com/gif.latex?\rho(x,y,t)&space;=&space;\rho_{0}(y)&space;&plus;&space;\rho^\prime(x,y,t)" title="\rho(x,y,t) = \rho_{0}(y) + \rho^\prime(x,y,t)" /></a>

<a href="https://www.codecogs.com/eqnedit.php?latex=p(x,y,t)&space;=&space;p_{0}(y)&space;&plus;&space;p^\prime(x,y,t)" target="_blank"><img src="https://latex.codecogs.com/gif.latex?p(x,y,t)&space;=&space;p_{0}(y)&space;&plus;&space;p^\prime(x,y,t)" title="p(x,y,t) = p_{0}(y) + p^\prime(x,y,t)" /></a>

<a href="https://www.codecogs.com/eqnedit.php?latex=\rho_{0,j}&space;=&space;\frac{1}{N_x}\sum_{i}\rho_{ij}(t=0)" target="_blank"><img src="https://latex.codecogs.com/gif.latex?\rho_{0,j}&space;=&space;\frac{1}{N_x}\sum_{i}\rho_{ij}(t=0)" title="\rho_{0,j} = \frac{1}{N_x}\sum_{i}\rho_{ij}(t=0)" /></a>

<a href="https://www.codecogs.com/eqnedit.php?latex=\frac{d&space;p_{0}}{dy}\hat{\mathbf{y}}&space;=&space;\rho_{0}\mathbf{g}" target="_blank"><img src="https://latex.codecogs.com/gif.latex?\frac{d&space;p_{0}}{dy}\hat{\mathbf{y}}&space;=&space;\rho_{0}\mathbf{g}" title="\frac{d p_{0}}{dy}\hat{\mathbf{y}} = \rho_{0}\mathbf{g}" /></a>

and supplementing with additional correction terms for the generalised pseudo incompressible regime described in Vasil+2013 .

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