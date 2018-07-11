On this wiki page the different module of the 'signal generation' are visualized and compared. The purpose is get an impression of the model differences and to track down potential bugs. The corresponding plotting scripts are located in `SignalGen/tests/`.

# Comparison of Askaryan module with ZHS
We compare the Askaryan module (JCH/AC) from "J. C. Hanson and A. L. Connolly, Astropart. Phys. 91, 75 (2017)." with the ZHS prediction from "E. Zas, F. Halzen, and T. Stanev, Phys. Rev. D 45, 362 (1992)." If we set the longitudinal width parameter to `a = 1.5m` in the JCH/AC code, we obtain a good agreement with the original ZHS prediction. 

![JCH/AC ZHS comparison](https://github.com/nu-radio/NuRadioMC/blob/master/SignalGen/tests/plots/AskaryanZHS.png)

The following plots shows the comparison with ZHS for different cherenkov angles with different longitudinal width parameters in the JCH/AC code: For `a = 1.5m`, we let the JCH/AC code calculate `a` for an electromagnetic shower with and without the LPM effect activated.
![JCH/AC ZHS comparison](https://github.com/nu-radio/NuRadioMC/blob/master/SignalGen/tests/plots/AskaryanZHS_0.0deg.png)
![JCH/AC ZHS comparison](https://github.com/nu-radio/NuRadioMC/blob/master/SignalGen/tests/plots/AskaryanZHS_1.0deg.png)
![JCH/AC ZHS comparison](https://github.com/nu-radio/NuRadioMC/blob/master/SignalGen/tests/plots/AskaryanZHS_2.5deg.png)

# Askaryan module depenencies
## dependence on viewing angle for hadronic shower
![](https://github.com/nu-radio/NuRadioMC/blob/master/SignalGen/tests/plots/AskaryanModule_E1.0e%2B16eV_R1000m_EMFalse_LPMFalse.png)
## dependence on viewing angle for EM showers without LPM
![](https://github.com/nu-radio/NuRadioMC/blob/master/SignalGen/tests/plots/AskaryanModule_E1.0e%2B16eV_R1000m_EMTrue_LPMFalse.png)
## dependence on viewing angle for EM showers wit LPM
![](https://github.com/nu-radio/NuRadioMC/blob/master/SignalGen/tests/plots/AskaryanModule_E1.0e%2B16eV_R1000m_EMTrue_LPMTrue.png)

## dependence on distance for hadronic shower
![](https://github.com/nu-radio/NuRadioMC/blob/master/SignalGen/tests/plots/AskaryanModule_E1.0e+16eV_dOmega0.0_EMFalse_LPMFalse.png)
![](https://github.com/nu-radio/NuRadioMC/blob/master/SignalGen/tests/plots/AskaryanModule_E1.0e+16eV_dOmega2.5_EMFalse_LPMFalse.png)

