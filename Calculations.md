The simulations of nuclear synthesis for NSM and MRSN are performed with [_WinNet_ package](https://github.com/nuc-astro/WinNet). Since simulation with only one trajectory is inefficient, we perform calculations for 10 different trajectories for each astrophysical site, which are then averaged over to obtain reliable information on nuclear synthesis of these systems. For both sites, we also enable the inclusion of nuclear heating and neutrino reactions. 

### Magneto-Rotational Driven Supernova (MRSN)
- _WinNet_ provides a neutron-rich trajectory of a magneto-rotational driven supernova (35OC-Rs) the directory `Example_MRSN_r_process_obergaulinger.par`. 
- In order to create multiple trajectories that are reasonable for this environment, we fit the temperature and density to functions of time. Then the parameters of these functions are increased/decrease between 1-5%. 
- We will utilize _analytic_ mode in _WinNet_ for thermodynamic conditions to pass in directly the parameters for time dependence of temperatures and densities. 

### Neutron-Star Merger (NSM)
- There exist already 10 trajectories from the simulation `Example_NSM_disk_wu`. Thus we will utilize these parameter files for our simulations. 
- However, the example did not turn on neutrino reaction, so we will turn on this option together with nuclear heating as stated above.