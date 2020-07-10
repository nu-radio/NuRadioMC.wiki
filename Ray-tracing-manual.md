# Signal propagation (ray tracing)

## General remarks

NuRadioMC uses an analytical ray tracing model to calculate the trajectory of the emitted radiaton. The details of this model can be found in the [NuRadioMC paper](http://dx.doi.org/10.1140/epjc/s10052-020-7612-8).

The model works only with media that have planar geometry and a refractive index that is a function of the vertical coordinate:

n(z) = n<sub>ice</sub> - &Delta;ne<sup>z/z<sub>0</sub></sup>, [Eq. (1)]

where z is the depth and n<sub>ice</sub>, &Delta;n, z<sub>0</sub> are the parameters of the model. The ray trajectories in a planar medium
with an exponential refractive index can be calculated analytically using the optical variational principle - the time it takes for the ray to go from emitter to observer must be a stationary point. Not necessarily a minimum, as it is commonly said. Take, for instance, a ray reflected on a spherical mirror.

According to the variational principle, the ray path in a medium given by Eq. (1) can be written as:

y(z) = &#xb1; z<sub>0</sub> (n<sup>2</sup><sub>ice</sub> C<sub>0</sub><sup>2</sup> - 1)<sup>1/2</sup> _ln_(&gamma;/[2 (d(&gamma;<sup>2</sup> - b&gamma; + d)<sup>1/2</sup> - b&gamma; + 2d]) + C<sub>1</sub>,

where y is the horizontal coordinate, &gamma; = &Delta;ne<sup>z/z<sub>0</sub></sup>, b = 2n_<sub>ice</sub>, and d = n<sub>ice</sub><sup>2</sup> - C<sub>0</sub><sup>-2</sup>. C<sub>0</sub> is an integration constant related to the angle at launch position and C<sub>1</sub>  is another integration constant that gives the starting point.

The ray path can be expressed in closed form, as well as the travel time and the path length. However, the calculation of the frequency-dependent attenuation length must be done numerically. To that effect, a C++ version of the code has been implemented, which is called from Python. If the user doesn't have this C++ extension compiled, the code tries to compile it itself, for which the user must have specified the GSLDIR variable, and this must be pointing to the GNU Scientific Library directory.
```bash
export GSLDIR=/path/to/my/GNU_Scientific_Library
```
Once GSLDIR is configured, the user can also compile it by hand executing the following instruction in the  SignalProp/CPPAnalyticRayTracing folder:
```bash
python setup.py build_ext --inplace
```

## Ice models available in NuRadioMC

In the table below we can find the different parameters for the ice refractive index models available in NuRadioMC. 

| Name | n<sub>ice</sub> | &Delta;n | z<sub>0</sub> [m] |
|---|---|---|---|
| [southpole_simple](https://iopscience.iop.org/article/10.1088/1475-7516/2018/07/055) (RICE2014/SP) | 1.78 | 0.425 | 71 |
| [southpole_2015](https://iopscience.iop.org/article/10.1088/1475-7516/2018/07/055) (SPICE2015/SP) | 1.78 | 0.423 | 77 |
| [ARAsim_southpole](https://iopscience.iop.org/article/10.1088/1475-7516/2018/07/055) (as implemented in AraSim) | 1.78 | 0.43 | 75.75 |
| [mooresbay_simple](https://iopscience.iop.org/article/10.1088/1475-7516/2018/07/055) (MB1) | 1.78 | 0.46 | 34.5 |
| [mooresbay_simple_2](https://iopscience.iop.org/article/10.1088/1475-7516/2018/07/055) (MB2) | 1.78 | 0.481 | 37 |
| [greenland_simple](https://www.cambridge.org/core/journals/journal-of-glaciology/article/rapid-techniques-for-determining-annual-accumulation-applied-at-summit-greenland/96F86ED8AC87EB6B578E5021229CB37B) | 1.78 | 0.51 | 37.25 |

The models `mooresbay_simple` and `mooresbay_simple_2` also contain a reflective layer at -576 m with a reflection coefficient of 0.82, mimicking the bottom layer of Ross Ice Shelf, in Antarctica. 

Besides these refractive index models, NuRadioMC has also three attenuation models available. These models provide attenuation lengths that are depth- and frequency-dependent.
* [GL1](https://www.cambridge.org/core/journals/journal-of-glaciology/article/an-in-situ-measurement-of-the-radiofrequency-attenuation-in-ice-at-summit-station-greenland/69FBB917D29DD43EE4DCDCC3EC21EA9F), for Greenland.
* [MB1](https://www.cambridge.org/core/journals/journal-of-glaciology/article/radar-absorption-basal-reflection-thickness-and-polarization-measurements-from-the-ross-ice-shelf-antarctica/28AFEB95A33A6FF5CAF613D533355129), for Moore's Bay.
* [SP1](https://icecube.wisc.edu/~araproject/radio/\#icetabsorption), for South Pole.

Both the refractive index model and the attenuation model can be specified in the config file. As an example, if we want to use the `greenland_simple` refractive index together with the GL1 attenuation, we have to write on the yaml configuration file:
```yaml
propagation:
    ice_model: greenland_simple
    attenuation_model: GL1
```

The following snippet shows how the ice properties can be retrieved 
```python
from NuRadioMC for an independent analysis.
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

## How to calculate a ray path

The following code shows how to perform a ray tracing and extract  information on the solutions, such as trajectory, travel time, or attenuation.

```python
from NuRadioMC.SignalProp import propagation
from NuRadioMC.SignalProp.analyticraytracing import solution_types, ray_tracing_2D
from NuRadioMC.utilities import medium
from NuRadioReco.utilities import units
import matplotlib.pyplot as plt
import numpy as np

prop = propagation.get_propagation_module('analytic')

ref_index_model = 'greenland_simple'
ice = medium.get_ice_model(ref_index_model)

# Let us work on the y = 0 plane
initial_point = np.array( [70, 0, -300] ) * units.m
final_point = np.array( [100, 0, -30] ) * units.m
attenuation_model = 'GL1'

# This function creates a ray tracing instance with the specified inital and 
# final points, refracted index, attenuation model, number of frequencies 
# used for integrating the attenuation and interpolate afterwards, and the 
# number of allowed reflections.
rays = prop(initial_point, final_point, ice, attenuation_model,
            n_frequencies_integration=25,
            n_reflections=0)

rays.find_solutions()

for i_solution in range(rays.get_number_of_solutions()):

    solution_int = rays.get_solution_type(i_solution)
    solution_type = solution_types[solution_int]

    # To plot the ray path, we can use the 2D ray tracing class, which works on
    # a plane. Since we have been working on the y = 0 plane, we can construct
    # the 2D vectors without translations or rotations. Just ignore the y component.
    rays_2D = ray_tracing_2D(ice, attenuation_model)
    initial_point_2D = np.array( [initial_point[0], initial_point[2]] )
    final_point_2D = np.array( [final_point[0], final_point[2]] )
    C_0 = rays.get_results()[i_solution]['C0']

    xx, zz = rays_2D.get_path(initial_point_2D, final_point_2D, C_0)
    plt.plot(xx, zz, label=solution_type)

    # We can also get the 3D receiving vector at the observer position, for instance
    receive_vector = rays.get_receive_vector(i_solution)
    # Or the path length
    path_length = rays.get_path_length(i_solution)
    # And the travel time
    travel_time = rays.get_travel_time(i_solution)

plt.xlabel('horizontal coordinate [m]')
plt.ylabel('vertical coordinate [m]')
plt.legend()
plt.show()

# We can also calculate the attenuation for a set of frequencies

sampling_rate_detector = 1 * units.GHz
nyquist_frequency = 0.5 * sampling_rate_detector
frequencies = np.linspace(50 * units.MHz, nyquist_frequency, 100)

for i_solution in range(rays.get_number_of_solutions()):

    solution_int = rays.get_solution_type(i_solution)
    solution_type = solution_types[solution_int]

    attenuation = rays.get_attenuation(i_solution, frequencies, nyquist_frequency)

    plt.plot(frequencies/units.MHz, attenuation, label=solution_type)

plt.xlabel('Frequency [MHz]')
plt.ylabel('Attenuation factor')
plt.ylim((0,1))
plt.legend()
plt.show()
```