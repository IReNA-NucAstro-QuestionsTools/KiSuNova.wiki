The simulations of nuclear synthesis for NSM and MRSN are performed with [_WinNet_ package](https://github.com/nuc-astro/WinNet). Since simulations with only one trajectory lack statistical meaning, we perform calculations for different **(PD: multiple)** trajectories in each astrophysical site. These are then averaged over to obtain reliable information on nuclear synthesis of these systems, **PD: constrained by quantified uncertainties**. For both sites, we also enable the inclusion of nuclear heating, **PD: neutrino reactions on nucleons together with current reactions on heavy nuclei**.

### Neutron-Star Merger (NSM)
- There exist already 10 trajectories from the simulation `Example_NSM_disk_wu`. Thus, we will utilize these parameter files for our simulations. 
- However, the example did not turn on neutrino reaction, so we will turn on this option together with nuclear heating as stated above.
- For more extensive investigations, we refer to Wu et al. 2016 <a href="#ref1">[1]</a>, Lippuner et al. 2017 <a href="#ref1">[2]</a>.

### Magneto-Rotational Driven Supernova (MRSN)
- _WinNet_ provides a neutron-rich trajectory of a magneto-rotational driven supernova (35OC-Rs) the directory `Example_MRSN_r_process_obergaulinger.par`. 
- In order to create multiple trajectories **PD: with density and temperature that evolve in time in a reasonable manner for this dense environment**, we fit the existing temperature and density to functions of time. Then the parameters of these functions are increased/decrease **PD: by a maximal variation of 5%**. 
- The generated trajectories are then used for new simulations. 
- For more extensive investigations, we refer to Obergaulinger & Aloy 2017 <a href="#ref1">[3]</a>, Reichert et al. 2021 <a href="#ref1">[4]</a>.

--

<a name="ref1"></a> [1] Meng-Ru Wu, Rodrigo Fernández, Gabriel Martínez-Pinedo, Brian D. Metzger. [_Production of the entire range of r-process nuclides by black hole accretion disc outflows from neutron star mergers_](https://academic.oup.com/mnras/article/463/3/2323/2646574). Monthly Notices of the Royal Astronomical Society, Volume 463, Issue 3. December 2016. Pages 2323–2334. <br>
<a name="ref1"></a> [2] Jonas Lippuner, Rodrigo Fernández, Luke F. Roberts, Francois Foucart, Daniel Kasen, Brian D. Metzger, Christian D. Ott. [_Signatures of hypermassive neutron star lifetimes on r-process nucleosynthesis in the disc ejecta from neutron star mergers_](https://academic.oup.com/mnras/article/472/1/904/4079802). Monthly Notices of the Royal Astronomical Society, Volume 472, Issue 1. November 2017. Pages 904–918. 
<a name="ref1"></a> [3] M. Obergaulinger, M. Á. Aloy. [_Protomagnetar and black hole formation in high-mass stars_](https://academic.oup.com/mnrasl/article/469/1/L43/3095994). Monthly Notices of the Royal Astronomical Society: Letters, Volume 469, Issue 1. July 2017. Pages L43–L47. <br>
<a name="ref1"></a> [4] M Reichert, M Obergaulinger, M Eichler, M Á Aloy, A Arcones. [_Nucleosynthesis in magneto-rotational supernovae_](https://academic.oup.com/mnras/article/501/4/5733/6070641). Monthly Notices of the Royal Astronomical Society, Volume 501, Issue 4. March 2021. Pages 5733–5745. <br>
