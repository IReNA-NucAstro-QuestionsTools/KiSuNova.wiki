# Neutron Star Mergers

<p>After including the proposed modifitication to the neutron star merger (NSM) example from WinNet - neutrino reaction and nuclear heating - the mass fractions of the nuclei produced in this explosive environment were studied. However, there were no main differences between these calculations with the neutrino reactions and nuclear heating on and off. <br>
<img width="1189" height="489" alt="mass_elem_all_trajec_nsm_irena25" src="https://github.com/user-attachments/assets/f361fbf4-4a05-48ce-803f-b43f354ac4fb" /><br>
<img width="1189" height="489" alt="mass_elem_avg_dev_nsm_irena25" src="https://github.com/user-attachments/assets/862954c2-2e5c-445e-9cc5-3779aa762264" />
<br>
Ten different trajectories already provided by the WinNet example were considered. Note that Z=43 (technetium, Tc) and Z=61 (promethium, Pm) are not formed in kilonova explosions, according to these calulations. Having X(Z=43)=0 makes sense because technetium is a synthetic element. </p>

# Magneto-Rotational Driven Supernova

<p>To study the nuclei formed in magneto-rotational driven supernova (MRSN), eight new trajectories (temperature-density profiles) were implemented into WinNet's example. Next you can see the plots with the fitting of the data provided in WinNet. <br>
<img width="574" height="432" alt="fit_density_irena25" src="https://github.com/user-attachments/assets/bc0c5038-4add-4de4-b557-3d0290c35630" /><br>

$$
\rho(t) = \begin{cases}\rho_0 \mathrm{e}^{t/\tau_\rho} \, & \text{if } t \leq 3\tau_\rho \\
\rho_0 \left( \dfrac{3\tau_\rho}{\mathrm{e}t} \right)^4 \, & \text{if } t > 3\tau_\rho
\end{cases} \text{ with } \rho_0=10^{8.74\pm0.14} \text{ and } \tau_\rho=0.16\pm0.01
$$

<img width="554" height="432" alt="fit_temp_irena25" src="https://github.com/user-attachments/assets/91804241-2719-4f0d-ac5a-df4a525a5ced" /> <br>


$$
T(t) = 
\begin{cases}
T_0 \mathrm{e}^{t/\tau_T}, & \text{if } t \leq 3\tau_T \\
T_0 \left( \dfrac{3\tau_T}{\mathrm{e}t} \right)^{2.5}, & \text{if } t > 3\tau_T
\end{cases} \text{ with } T_0=10^{41.2\pm0.5} \text{ and } \tau_T=0.28 \pm 0.01
$$ 

<img width="1189" height="489" alt="mass_elem_all_trajec_nsm_irena25" src="https://github.com/user-attachments/assets/b88ee2c2-85a2-478f-a7b5-e8937b52b071" /> <br>
<img width="1189" height="489" alt="mass_elem_avg_dev_nsm_irena25" src="https://github.com/user-attachments/assets/ffa60b69-5635-4d2c-9615-69a41e52d558" /> <br>

image for  X vs. Z <br>
Comment the figure </p>


<p> Comparison between both simulations <br>
image with both distributions overlaped for A and Z <br>
Comment the figure </p>