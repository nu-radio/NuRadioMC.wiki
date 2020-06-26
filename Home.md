Welcome to the NuRadioMC wiki!

If you are new to NuRadioMC check out our [tutorial](https://github.com/nu-radio/NuRadioMC/wiki/Tutorial) as well as [Example2](https://github.com/nu-radio/NuRadioMC/wiki/Example:-D'n'R-analysis) and [Example3](https://github.com/nu-radio/NuRadioMC/wiki/Example:-Multi-station-coincidences) for ways to use NuRadioMC.

You can also check out the two webinars on [NuRadioMC](https://www-zeuthen.desy.de/~anelles/NuRadioMC.mp4) and [NuRadioReco](https://www-zeuthen.desy.de/~anelles/NuRadioReco.mp4) for a live demonstration and hands-on tutorial. 

# Installation and dependencies

## quickstart
The release version of NuRadioMC including all its dependencies can easily installed via pip.

If you are unsure whether something might interfere with your custom installation, please consider using a virtual environment.

``` bash
Virtualenv --system-site-packages my_project
source my_project/bin/activate
```

```sh
pip install --user NuRadioMC
```
where you might want to append a `--user` to install it in your home directory. Otherwise, it will install it system-wide and put it where your python packages reside.

If you installed NuRadioMC with `pip` you can skip the _manual installation_ section. 
 

## manual installation

NuRadioMC requires python 3.6 

NuRadioMC is built to work with [NuRadioReco](https://github.com/nu-radio/NuRadioReco) and it uses its tools for the detector simulation and the data structure. Please refer to the details on the respective page. 

### Additional python dependencies
* yaml: "YAML may be the most human-friendly format for structured data invented so far." It is used to parse configuration files. It can be installed via `pip install pyyaml`

### Ray tracing speed via a dedicated C implementation
If you would like to use the [[GSL Speed Boosts |GSL Speed Boosts]], you will need to have a working version of gsl [https://www.gnu.org/software/gsl/](https://www.gnu.org/software/gsl/) installed. This is straightforward both on Mac and Unix. For additional comments please visit the dedicated page. 

