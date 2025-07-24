<p>After including the proposed modifitication to the Neutron Star Merger (NSM) example from WinNet - neutrino reaction and nuclear heating - the mass fractions of the nuclei produced in this explosive environment were studied. However, there were no main differences between these calculations with the neutrino reactions and nuclear heating on and off. <br>
<img width="960" height="400" alt="massfractions" src="https://github.com/user-attachments/assets/5405dab7-0787-4495-8f9f-08f230dbf75b" /><br>
<img width="960" height="400" alt="massfractions_wunc" src="https://github.com/user-attachments/assets/110fab66-8454-4d13-9a2a-58e0a8e0c139" /><br>
Note that Z=43 (technetium, Tc) and Z=61 (promethium, Pm) are not formed in kilonova explosions, according to these calulations. Having X(Z=43)=0 makes sense because technetium is a synthetic element. </p>


<p>To study the nuclei formed in Magneto-Rotational Driven Supernova (MRSN), new trajectories (temperature-density profiles) were implemented into WinNet's example. Next you can see the plots with the fitting of the data provided in WinNet. <br>
<img width="574" height="432" alt="fit_density_irena25" src="https://github.com/user-attachments/files/21418148/fit_density_irena25.pdf" /><br>

$$
\rho(t) = \begin{cases}\rho_0 \mathrm{e}^{t/\tau_\rho} \, & \text{if } t \leq 3\tau_\rho \\
\rho_0 \left( \dfrac{3\tau_\rho}{\mathrm{e}t} \right)^4 \, & \text{if } t > 3\tau_\rho
\end{cases} \text{ with } \rho_0=10^{8.74\pm0.14} \text{ and } \tau_\rho=0.16\pm0.01
$$

<img width="574" height="432" alt="fit_temp_irena25" src="https://github.com/user-attachments/files/21418154/fit_temp_irena25.pdf" /> <br>

$$
T(t) = 
\begin{cases}
T_0 \mathrm{e}^{t/\tau_T}, & \text{if } t \leq 3\tau_T \\
T_0 \left( \dfrac{3\tau_T}{\mathrm{e}t} \right)^n, & \text{if } t > 3\tau_T
\end{cases} \text{ with } T_0=10^{41.2\pm0.5} \text{ and } \tau_T=0.28 \pm 0.00
$$ 



After running the calculations with these new (8) trajectories, the following plots were obtained.<br>
<img width="574" height="432" alt="log_massfractions_mrsn_irena25" src="https://github.com/user-attachments/files/21417345/log_massfractions_mrsn_irena25.pdf" /> <br>
images for X vs. A and X vs. Z <br>
Comment the figure </p>


<p> Results for 8 simulations of MRSN:<p>




<p> Comparison between both simulations <br>
image with both distributions overlaped for A and Z <br>
Comment the figure </p>