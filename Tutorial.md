# NuRadioMC tutorial

This tutorial guides you through the installation process, the setup of the environment and a full example to simulate an effective volume. 

## Installation
The release version of NuRadioMC including all its dependencies can easily installed via pip
```sh
pip install NuRadioMC --user
```
where you might want to append a `--user` to install it in your home directory. If you installed NuRadioMC with `pip` you can skip the _manual installation_ section. 

### Manually installation
To use NuRadioMC you actually need four packages
* NuRadioMC itself
* [NuRadioReco](https://github.com/nu-radio/NuRadioReco/wiki) which is used for the detector simulation
* [radiotools](https://github.com/cg-laser/radiotools) a tool package for cosmic-ray and neutrino radio detectors
* [h5py](https://www.h5py.org) to read hdf5 files.

All three packages are based on Python, so there is no real installation necessary (except to get speedups in the ray tracing by switching to a C implementation which need to be compiles separately. See [here](https://github.com/nu-radio/NuRadioMC/wiki/GSL-Speed-Boosts) for install instructions. But this is no prerequisite but highly recommended because it speeds up the simulation by a factor of 20x.)

The first step is download (clone) the three software packages. So just go into the directory that contains your local software (e.g. `$HOME/software`) and clone the three github repositories
```sh
cd $HOME/software
git clone https://github.com/nu-radio/NuRadioMC.git
git clone https://github.com/nu-radio/NuRadioReco.git
git clone https://github.com/cg-laser/radiotools.git
```
and make sure that you have all dependencies installed (see [here](https://github.com/nu-radio/NuRadioReco/wiki)  and [here](https://github.com/nu-radio/NuRadioMC/wiki) for details). For most people, just executing the following line will install all required python dependencies
```sh
pip install tinydb tinydb-serialization pyyaml
```

#### Setting up the environment
Only relevant for manual installation.

So that `NuRadioMC` can find the other packages, we need to add them to the environment variable `$PYTHONPATH`. On a sh/bash shell (I you are using something different you already know how to do it anyway) do:
```sh
export PYTHONPATH=$HOME/software/NuRadioMC:$PYTHONPATH
export PYTHONPATH=$HOME/software/NuRadioReco:$PYTHONPATH
export PYTHONPATH=$HOME/software/radiotools:$PYTHONPATH
```
where you need to exchange `$HOME/software` with whatever directory you chose. 

## Run an effective volume simulation
An effective volume simulation consists of the following steps
* generation of neutrino interactions in a cylindrical volume
* calculating the Askaryan signal (ray tracing)
* propagating the radio signal to your antennas
* accounting for signal attenuation
* simulating the antenna response
* simulating the trigger

A working example is provided in `NuRadioMC/examples/01_Veff_simulation`. Do NOT execute this example within this directory but copy it to a separate place outside of the NuRadioMC github repository. E.g. 
```sh
mkdir $HOME/simulations
cp -r $HOME/software/NuRadioMC/NuRadioMC/examples/01_Veff_simulation $HOME/simulations/
cd $HOME/simulations/01_Veff_simulation
```

To run a simulation you need
* an input event list specifying the neutrino vertices, energy, direction, flavor, type of interaction (charged current or neutral current), etc. 
* a detector description defining the positions of your antennas, the antenna type and orientation, sampling frequency, etc. 
* a NuRadioMC config file that e.g. specifies which Askaryan module and ice model to use
* a main run script that also defines the details of the detector simulation

### Generating the input event list
Generating the input event list is easy using the NuRadioMC event generator. Just execute
```sh
python T01generate_event_list.py
```
The script will generate two event lists. One with 1000 events at 1e19 eV neutrino energy and one with 10,000 events at 1e18 eV neutrino energy.

### Running the simulation
To run the simulation execute 
```sh
python T02RunSimulation.py 1e19_n1e3.hdf5 surface_station_1GHz.json config.yaml 1e19_n1e3_output.hdf5
```
The simulation only takes a few seconds (with the _C_ ray tracing implementation installed). The final output should be something like (small differences in the number of triggered events are expected because of random differences in the input data set)
```
WARNING:sim:fraction of triggered events = 18/1000 = 0.018
WARNING:sim:Veff = 22 km^3 sr
WARNING:sim:1000 events processed in 35 seconds = 35.26ms/event
```
and all triggered events are saved in the `1e19_n1e3_output.hdf5` hdf5 output file. In this example only three events triggered. The output file only contains meta information such as the incoming signal direction, the ray tracing solutions, the polarization etc. If you also want to save the pulse forms just add another command line argument.
```sh
python T02RunSimulation.py 1e19_n1e3.hdf5 surface_station_1GHz.json config.yaml 1e19_n1e3_output.hdf5 1e19_n1e3_output.nur
```
The waveforms are saved in a custom binary format that serializes the complete NuRadioReco event structure into a file. This has the advantage that you can read it into NuRadioReco again to e.g. perform a reconstruction on the simulated data. 

You can run the same simulation on the other input file with 10,000 events 
```sh
python T02RunSimulation.py 1e18_n1e4.hdf5 surface_station_1GHz.json config.yaml 1e18_n1e4_output.hdf5
```
which takes 71 seconds on my laptop and leads to 29 triggered events.

#### more details: The detector description
The detector is defined in a JSON file and allows you to specify every detail of your detector that can have a relevance for the simulation or later reconstruction. For our simple example though, it contains many parameters that we don't need to worry about, e.g. details about the ADC, so just ignore those fields. The file `surface_station_1GHz.json` defines a 'surface station' consisting of 4 downward pointing LPDAs at -2m depth and 4 bicone antennas at -5m depth.

TODO: add detailed description of detector file

#### more details: The config file
An overview of all parameters can be found in the default config file [config_default](https://github.com/nu-radio/NuRadioMC/blob/master/NuRadioMC/simulation/config_default.yaml). Everything defined in the local configuration file `config.yaml` will override the default parameters. The config file uses the YAML format, an easy to use and human readable format. It is similar to JSON but easier to type down. 
In this example we just adjust the effective bandwidth to 420 MHz. 

### Visualization of results
NuRadioMC comes with a visualization tools. To produce the typical debugging plots of an effective volume simulation execute
```sh
python $HOME/software/NuRadioMC/NuRadioMC/simulation/T05visualize_sim_output.py 1e18_n1e4_output.hdf5
```
Please note that the number of triggered events is so small that some of the plots won't make a lot of sense. 







