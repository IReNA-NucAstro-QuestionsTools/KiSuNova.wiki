# Neutron Star Mergers

After including the proposed modification to the NSM example from _WinNet_ - neutrino reactions on nucleons and heavy nuclei - the mass fractions of all isotopes and the abundances of elements produced in this explosive environment are examined, see figure <a href="#ref1">(1)</a>. In total, 285129 reactions occur after the merge, among which are 206570 neutrino reactions on nuclei.
<p align="center"> 
<img alt="mass_elem_all_trajec_nsm_irena25" src="https://github.com/user-attachments/assets/95bd4712-018b-4e8b-82ba-27b8364d4050" />
<br>
<img alt="mass_elem_avg_dev_nsm_irena25" src="https://github.com/user-attachments/assets/f797d91d-52f3-4d77-a1f7-502a377fe204" />
</p>

Figure <a name="ref1"></a>1: Nuclei synthesized in the kilonova explosion simulations. Figure shows mass fraction as a function of the mass number (orange series, left-hand side plots) and abundance as a function of the atomic number (blue series, right-hand side plots). Average series is the average over all trajectories; uncertainty band is the standard deviation over all trajectories. 10 trajectories are taken into account, provided by WinNet's example. 

From figure <a href="#ref1">(1)</a> one can observe that the majority of nuclei formed in NSM have a mass number between 50 and 200 and atomic number between 20 and 80. A notable feature worth pointing out is the presence of uranium and thorium features in NSM. There is also another key feature that is related to the absence of Z = 43 (technetium, Tc) and Z = 61 (promethium, Pm). We will discuss this matter later in this section.

We also study the effect of the inclusion of neutrino reactions in our simulation compared with the original _WinNet_ example. The results indicate that there are no significant differences between calculations with and without the neutrino reactions. Moreover, the simulations take much longer time, thus we recommend carefully considering what to include in simulations to balance between spending computational resources and learning new knowledge. 

# Magneto-Rotational Driven Supernova

To study the nuclei formed via the r-process in MRSN, eight new trajectories (temperature-density profiles) are implemented based on the _WinNet_ example. Figures <a href="#ref2">(2)</a> and <a href="#ref3">(3)</a> show the fitting of the data provided by _WinNet_: the data is fitted with the expressions suggested in reference <a href="#ref5">[5]</a>.
<p align="center"> <img alt="fit_density_irena25" src="https://github.com/user-attachments/assets/bc0c5038-4add-4de4-b557-3d0290c35630" /> </p>

Figure <a name="ref2"></a>2: Density, $\rho$, as a function of time for the example trajectory provided by _WinNet_ fitted to the expression below. After some time, the uncertainty becomes too small and it is not visible in the plot.

$$
\rho(t) = \begin{cases}\rho_0 \mathrm{e}^{-t/\tau_\rho} \, & \text{if } t \leq 3\tau_\rho \\
\rho_0 \left( \dfrac{3\tau_\rho}{\mathrm{e}t} \right)^4 \, & \text{if } t > 3\tau_\rho
\end{cases} \text{ with } \rho_0=10^{8.7\pm0.1} \text{ g/cm}^3 \text{ and } \tau_\rho=(0.16\pm0.01) \text{ s  .}
$$

<p align="center"> <img alt="fit_temp_irena25" src="https://github.com/user-attachments/assets/91804241-2719-4f0d-ac5a-df4a525a5ced" /> </p>

Figure <a name="ref3"></a>3: Temperature, $T$, as a function of time for the example trajectory provided by _WinNet_ fitted to the expression below. Note that though it is plotted, the uncertainty is too small to be visible in the plot.

$$
T(t) = 
\begin{cases}
T_0 \mathrm{e}^{-t/\tau_T}, & \text{if } t \leq 3\tau_T \\
T_0 \left( \dfrac{3\tau_T}{\mathrm{e}t} \right)^{2.5}, & \text{if } t > 3\tau_T
\end{cases} \text{ with } T_0=(41.2\pm0.5) \text{ GK and } \tau_T=(0.28 \pm 0.01) \text{ s  .}
$$ 

To generate the new trajectories, we vary both $\tau_T$ and $\tau_\rho$ by a maximal amount of $\pm 5$ % on their original values. After generating these, the mass fractions and abundance of the nuclei produced in this explosive environment are studied.
<p align="center"> 
<img alt="mass_elem_all_trajec_nsm_irena25" src="https://github.com/user-attachments/assets/2c1b31ae-9654-4306-ad0f-da65c550b389" /> <br>
<img alt="mass_elem_avg_dev_nsm_irena25" src="https://github.com/user-attachments/assets/268ab401-4bff-477d-bfa5-eeaab37560b3" /> </p>

Figure <a name="ref4"></a>4: Nuclei synthesized in our simulations of the magneto-rotational driven supernova explosion. Figure shows mass fraction as a function of the mass number (orange series, left-hand side plots) and abundance as a function of the atomic number (blue series, right-hand side plots). Average series is the average over all trajectories; Uncertainty band is the standard deviation over all trajectories. In total, 8 trajectories are considered, generated as described above. 

From figure [(4)](https://github.com/IReNA-NucAstro-QuestionsTools/KiSuNova/wiki/Results#ref4) one can observe that the majority of nuclei formed in MRSN have a mass number between 10 and 200 and atomic number between 8 and 80. It is relevant to note the absence of actinides in MRSN. Similarly to NSM, there is also another key feature that is related to the absence of Z = 43 (technetium, Tc) and Z = 61 (promethium, Pm).

It can also be observed that varying the parameters does not shift the peaks of the mass fractions and abundances, but only changes their magnitudes. 

# Comparison

As our probe is centered on understanding the origin of matters in the universe, we also compare the mass fractions and element abundances for both NSM and MRSN in order to understand in which astrophysical environments light and heavy nuclei are produced, see figure <a href="#ref5">(5)</a>.
 
<p align="center">   
<img alt="Avarages" src="https://github.com/user-attachments/assets/9250a7cb-a4ed-44c2-98f5-50e35d8330bf" />
</p>

Figure <a name="ref5"></a>5: Nuclei synthesized in both the neutron star mergers (NSM, green series) and magneto-rotational driven supernova (MRSN, purple series) explosion simulations. The figure illustrates mass fraction as a function of the mass number (left-hand side plot) and abundance as a function of the atomic number (right-hand side plot). The lines shown are the average over all trajectories. 8 trajectories are considered for MRSN and 10 for NSM, as described before. 


Currently, the consensus in the physical community is that heavy nuclei, such as lanthanides and actinides, are primarily produced in neutron star mergers <a href="#ref6">[6]</a>. The results in this work (figure <a href="#ref6">(5)</a>) are in accordance with this, since it is evident that neutron star mergers (NSM) produce heavier nuclei. Key features of Z = 90 and 92 (thorium and uranium) are found in the NSM calculations, whereas they are not synthesized in MRSN explosion.

Another feature worth mentioning from our simulations is that elements Z = 43 (technetium, Tc) and Z = 61 (promethium, Pm) are absent in both the astrophysical environments studied. It might be an interesting question from both theoretical and experimental points of view to investigate the justification behind this observation. Nevertheless, we would like to suggest these have low abundances due to the fact there are no stable isotopes for both these elements.


# Free Neutron Mass Fraction

<p align="center">   
 <img alt="TimevsY_good" src="https://github.com/user-attachments/assets/86de8e73-72e0-48ea-acdf-2b5d75a810e9" /> </p>

Figure <a name="ref7"></a>6: Time evolution of the free neutron mass fraction for both neutron star mergers (NSM) and magneto-rotational driven supernova (MRSN). As we use several trajectories for both NSM and MRSN, the shaded zones cover the mass fractions of all trajectories for each astrophysical site.


As the neutron capture reaction rate plays an important role on the r-process, it is possible to correlate the mass fraction of neutrons available with the ability to produce heavier nuclei. Hence, as we are studying two different astrophysical sites which are pointed out as locals of heavy nuclei production via r-process, we compared the time evolution of free neutron fraction, it means the free neutron mass fraction, in both sites (figure <a href="#ref7">[6]</a>). As it can be seen, the band for NSM hovers above that for MRSN between 1 s and 1000 s and drops below after that. We believe this is reflected in the fact that NSM is able to synthesize superheavy elements which have captured the majority of neutrons available in the environment. 

--


<a name="ref5"></a> [5] J. Kuske. _Impact of Astrophysical and Nuclear Uncertainties on Nucleosynthesis in Neutron Star Mergers_. 2022. Master Thesis – Physics Department, Institute of Nuclear Physics, Theoretical Astrophysics, Technische Universität Darmstadt, Darmstadt, 2022.


<a name="ref6"></a> [6] D. Kasen, et al. [_Origin of the heavy elements in binary neutron-star mergers from a gravitational-wave event_](https://www.nature.com/articles/nature24453). Nature 551.7678 (2017): 80-84.