# Neutron Star Mergers

After including the proposed modification to the NSM example from _WinNet_ - neutrino reactions PD: on nucleons and heavy nuclei - the mass fractions PD: of all isotopes and the abundances of elements produced in this explosive environment are examined, see Fig. <a href="#ref1">(1)</a></sup>. In total, 285129 reactions occur after the merge, among which are 206570 neutrino reactions on nuclei.
<p align="center"> 
<img alt="mass_elem_all_trajec_nsm_irena25" src="https://github.com/user-attachments/assets/95bd4712-018b-4e8b-82ba-27b8364d4050" />
<br>
<img alt="mass_elem_avg_dev_nsm_irena25" src="https://github.com/user-attachments/assets/f797d91d-52f3-4d77-a1f7-502a377fe204" />
</p>
Figure <a name="ref1"></a>1: Nuclei synthesized in the kilonova explosions simulated. Figure shows mass fraction as a function of the mass number (orange series, left-hand side plots) and abundance as a function of the atomic number (blue series, right-hand side plots). Average series is the average over all trajectories; uncertainty band is the standard deviation over all trajectories. 10 trajectories were considered, provided by WinNet's example. 

PD: comment more on the results. 

PD: We also study the effect of the inclusion of neutrino reactions in our simulation compared with the original _WinNet_ example. The results indicate that there are no significant differences between calculations with and without the neutrino reactions. Moreover, the simulations take much longer time, thus we recommend carefully considering what to include in simulations to balance between spending computational resources and learning new knowledge. 

# Magneto-Rotational Driven Supernova

To study the nuclei formed via the r-process in MRSN, eight new trajectories (temperature-density profiles) are implemented based on the _WinNet_ example. Figures (2) and (3) show the fitting of the data provided by WinNet.
<p align="center"> <img alt="fit_density_irena25" src="https://github.com/user-attachments/assets/bc0c5038-4add-4de4-b557-3d0290c35630" /> </p>
Figure 2: Density, $\rho$, as a function of time for the example trajectory provided by WinNet (data) fitted by the expression below (fit). After some time, the uncertainty becomes too small and it is not visible in the plot.

$$
\rho(t) = \begin{cases}\rho_0 \mathrm{e}^{-t/\tau_\rho} \, & \text{if } t \leq 3\tau_\rho \\
\rho_0 \left( \dfrac{3\tau_\rho}{\mathrm{e}t} \right)^4 \, & \text{if } t > 3\tau_\rho
\end{cases} \text{ with } \rho_0=10^{8.7\pm0.1} \text{ and } \tau_\rho=0.16\pm0.01 \text{  .}
$$

<p align="center"> <img alt="fit_temp_irena25" src="https://github.com/user-attachments/assets/91804241-2719-4f0d-ac5a-df4a525a5ced" /> </p>
Figure 3: Temperature, $T$, as a function of time for the example trajectory provided by WinNet (data) fitted by the expression below (fit). Altough it is plotted, the uncertainty is too small to be visible in the plot.

$$
T(t) = 
\begin{cases}
T_0 \mathrm{e}^{-t/\tau_T}, & \text{if } t \leq 3\tau_T \\
T_0 \left( \dfrac{3\tau_T}{\mathrm{e}t} \right)^{2.5}, & \text{if } t > 3\tau_T
\end{cases} \text{ with } T_0=10^{41.2\pm0.5} \text{ and } \tau_T=0.28 \pm 0.01 \text{  .}
$$ 

To generate the new trajectories, deviations of 0-5% where made to $\tau_T$ and $\tau_\rho$. After generating these, the mass fractions and abundance of the nuclei produced in this explosive environment were studied.
<p align="center"> 
<img alt="mass_elem_all_trajec_nsm_irena25" src="https://github.com/user-attachments/assets/2c1b31ae-9654-4306-ad0f-da65c550b389" /> <br>
<img alt="mass_elem_avg_dev_nsm_irena25" src="https://github.com/user-attachments/assets/268ab401-4bff-477d-bfa5-eeaab37560b3" /> </p>
Figure 4: Nuclei synthesized in the magneto-rotational driven supernova explosions simulated. Figure shows mass fraction as a function of the mass number (orange series, left-hand side plots) and abundance as a function of the atomic number (blue series, right-hand side plots). Average series is the average over all trajectories; Uncertainty band is the standard deviation over all trajectories. 8 trajectories were considered, generated as described above. 



# Comparison


It is also relevant to plot the mass fractions and abundaces for both NSM and MRSN in order to understand in which astrophysical environments light and heavy nuclei are produced (see figure 5).
 
<p align="center">   
<img alt="Avarages" src="https://github.com/user-attachments/assets/9250a7cb-a4ed-44c2-98f5-50e35d8330bf" />
</p>
Figure 5: Nuclei synthesized in both the neutron star mergers (NSM) and magneto-rotational driven supernova (MRSN) explosions simulated. Figure shows mass fraction as a function of the mass number (left-hand side plots) and abundance as a function of the atomic number (right-hand side plots). The lines shown are the average over all trajectories. 8 trajectories were considered for MRSN and 10 for NSM, as described before.  