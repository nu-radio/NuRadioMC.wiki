# Ice model implementation

# Attenuation model implementation

# Available models in NuRadioMC
## Simple ice models
In the table below we can find the different parameters for the simple ice refractive index models available in NuRadioMC. 

| Name | n<sub>ice</sub> | &Delta;n | z<sub>0</sub> [m] |
|---|---|---|---|
| [southpole_simple](https://iopscience.iop.org/article/10.1088/1475-7516/2018/07/055) (RICE2014/SP) | 1.78 | 0.425 | 71 |
| [southpole_2015](https://iopscience.iop.org/article/10.1088/1475-7516/2018/07/055) (SPICE2015/SP) | 1.78 | 0.423 | 77 |
| [ARAsim_southpole](https://iopscience.iop.org/article/10.1088/1475-7516/2018/07/055) (as implemented in AraSim) | 1.78 | 0.43 | 75.75 |
| [mooresbay_simple](https://iopscience.iop.org/article/10.1088/1475-7516/2018/07/055) (MB1) | 1.78 | 0.46 | 34.5 |
| [mooresbay_simple_2](https://iopscience.iop.org/article/10.1088/1475-7516/2018/07/055) (MB2) | 1.78 | 0.481 | 37 |
| [greenland_simple](https://www.cambridge.org/core/journals/journal-of-glaciology/article/rapid-techniques-for-determining-annual-accumulation-applied-at-summit-greenland/96F86ED8AC87EB6B578E5021229CB37B) | 1.78 | 0.51 | 37.25 |

The models `mooresbay_simple` and `mooresbay_simple_2` also contain a reflective layer at -576 m with a reflection coefficient of 0.82, mimicking the bottom layer of Ross Ice Shelf, in Antarctica. 

## RadioPropa ice models

## Attenuation model
Besides ice models, NuRadioMC has also three attenuation models available. These models provide attenuation lengths that are depth- and frequency-dependent.
* [GL1](https://www.cambridge.org/core/journals/journal-of-glaciology/article/an-in-situ-measurement-of-the-radiofrequency-attenuation-in-ice-at-summit-station-greenland/69FBB917D29DD43EE4DCDCC3EC21EA9F), for Greenland.
* [MB1](https://www.cambridge.org/core/journals/journal-of-glaciology/article/radar-absorption-basal-reflection-thickness-and-polarization-measurements-from-the-ross-ice-shelf-antarctica/28AFEB95A33A6FF5CAF613D533355129), for Moore's Bay.
* [SP1](https://icecube.wisc.edu/~araproject/radio/\#icetabsorption), for South Pole.

Both the ice model and the attenuation model can be specified in the config file. As an example, if we want to use the `greenland_simple` ice model together with the GL1 attenuation, we have to write on the yaml configuration file:
```yaml
propagation:
    ice_model: greenland_simple
    attenuation_model: GL1
```
# Example script
The following snippet shows how the ice properties can be retrieved from NuRadioMC for an independent analysis.
```python
from NuRadioMC.utilities import medium, attenuation
from NuRadioReco.utilities import units

# Retrieving refractive index at a point
ref_index_model = 'greenland_simple'

ref_index_medium = medium.get_ice_model(ref_index_model)
z_coordinate = -100 * units.m
antenna_position = [0, 0, z_coordinate]
index_at_antenna = ref_index_medium.get_index_of_refraction(antenna_position)

# Getting the attenuation length
attenuation_model = 'GL1'
frequency = 200 * units.MHz
depth = -100 * units.m

attenuation_length = attenuation.get_attenuation_length(depth, frequency, attenuation_model)
```