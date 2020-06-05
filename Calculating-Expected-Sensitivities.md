# Calculating expected sensitivities
This page describes how to calculate the expected sensitivity from a MC simulation. 

The equations to calculate the effective volume from the simulation output and how to convert this into expected limits are summarized here: https://github.com/nu-radio/NuRadioMC/raw/master/NuRadioMC/doc/effective_volume_calculation.pdf

NuRadioMC already implements all required functions:
The [Veff.py](https://github.com/nu-radio/NuRadioMC/blob/master/NuRadioMC/utilities/Veff.py) utility script allows to calculate the effective volume from the simulation output. The [`get_Veff`](https://github.com/nu-radio/NuRadioMC/blob/master/NuRadioMC/utilities/Veff.py#L274-L312) function will be needed by most people. 

The effective volume can be converted into an expected sensitivity using [this](https://github.com/nu-radio/NuRadioMC/blob/master/NuRadioMC/examples/Sensitivities/E2_fluxes3.py) utility script. An example how is can be used to create the 'standard' sensitivity plot is given below:

```python
from NuRadioMC.examples.Sensitivities import E2_fluxes3 as limits
from NuRadioMC.utilities import units
from matplotlib import pyplot as plt
fig, ax = limits.get_E2_limit_figure(diffuse=True, show_grand_10k=False, show_grand_200k=False, show_Heinze=True, show_TA=True, show_ara=False, show_arianna=False)
limits.add_limit(ax, labels, energies, Veff * 4 * np.pi, n_stations=200, label='my limit', livetime=5 * units.year, linestyle='-', color='blue', linewidth=3) 
```