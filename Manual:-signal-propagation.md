# Propagation module
The **SignalProp** is the module of NuRadioMC that handles the propagation of the generated signal of the shower to the channels in the detector. It takes care of the ray tracing and the attenuation of the signal, which depend on the ice model and attenuation model used. The configuration of the module is specified in the `config.yaml` file under `propagation` with the following attributes:
* module: [string] the ray tracing method to use
* ice_module: [string] the description of the refractive index of the ice and all its special effects
* attenuation_ice: [boolean] whether the attenuation due to the propagation through the ice should be applied. Note: The 1/R amplitude scaling will be applied in either case.
* n_freq: [int] the number of frequencies where the attenuation length is calculated for. The remaining frequencies will be determined from a linear interpolation between the reference frequencies. The reference frequencies are equally spaced over the complete frequency range.
* focusing: [boolean] whether the focusing effect should be applied.
* focusing_limit: [float] the maximum amplification factor of the focusing correction
* n_reflections: [int] the maximum number of reflections off a reflective layer at the bottom of the ice layer

Below you find the **default settings** of the **config file**.
```yaml
propagation:
  module: analytic
  ice_model: southpole_2015
  attenuation_model: SP1
  attenuate_ice: True 
  n_freq: 25
  focusing: False
  focusing_limit: 2
  n_reflections: 0
```

# Ray tracing
Depending on the ice model one wants to use, the user can specify which ray tracer method should be used by the simulation. This can be done in the `config.yaml` file by setting the propagation module to the desired module name.
```yaml
propagation:
  module: [module name]
```
One has to keep in mind that it is possible some methods only work using specific classes of ice models.

## Analytical ray tracer
The analytical ray tracer is a method that can only handle ice models with refractive index with an exponential profile depending on the depth in the ice, the so called *simple* ice models. The module name for this method is `analytic`. The analytic method is implemented in both python but also in c++ for more rapid solving which will automatically be used when all dependencies are available on the users machine. Below you'll find an overview of the mathematics and  an example of the possible rays.

[insert image]

## RadioPropa numerical ray tracer (in development)
For ice models other then the simple ones, one need a numerical ray tracer which is provided by the RadioPropa method. This method uses the RadioPropa package which is written in c++. Information on the installation of RadioPropa can found on https://github.com/nu-radio/RadioPropa. The module name for this method is `radiopropa`.

RadioPropa is a modular ray tracing code that solves the eikonal equation for a ray fired at a certain place in a certain direction using a Runge-Kutta method in arbitrary refractivity fields. The implemented NuRadio ray tracer uses this to scan a certain section of the ice in a iterative manner to see whether a channel will be hit or not as shown below

[insert image]


For now, this method can be used for a refractive index with any profile depending on the depth (only z, no x or y dependence) in the ice and some additional features like discontinuities or reflective/transmissive layers. In the future, more effect and the handling of more complex profiles will become available.

# Ice models