# Example: Pulser calibration measurement
NuRadioMC can not only be used to simulate neutrino interactions and their radio emission but is also capable of simulating typical calibration measurements. In this example we simulate the following measurement:

A emitting antenna is lowered into a ~2km deep borehole at the South Pole (originally drilled by the SPICE collaboration for environmental sciences but left open for scientists to use). Short pulses are emitted and received by an ARIANNA detector station equipped with 4 downward facing LPDA antennas and 4 dipoles. All antennas are buried at at depth of a few meters. 

### 1st step: copy example to local folder
```sh
cp -r $HOME/software/NuRadioMC/NuRadioMC/examples/05_pulser_calibration_measurement $HOME
cd $HOME/05_pulser_calibration_measurement
```

### 2nd step: generate input file
The script `A01generate_pulser_events.py` is an example of a custom event generator that simulates vertices along the SPICE core hole, i.e., the same x-y coordinates but different depths. Just execute to generate the input file.
```sh
python A01generate_pulser_events.py
```

### 3rd step: run NuRadioMC simulation
NuRadioMC is configured to use a spherical wave signal model, which is just an isotropic delta-pulse emitter. If needed, the signal model can be replaced by a more realistic description of the calibration pulser. The polarization of the signal is set to be eTheta polarized (because a dipole antenna was used to radiate the signal). The relevant lines in the config file are
```yaml
signal:
  model: spherical
  zerosignal: False  # if True, the signal is set to zero. This is useful to study 'noise' only simulations
  polarization: custom # can be either 'auto' or 'custom'
  ePhi: 0.  # only used if 'polarization = custom', fraction of ePhi component, the eTheta component is eTheta = (1 - ePhi**2)**0.5
```

For the detector description, we directly use the full ARIANNA detector description of station 51 (see detector_db.json). 

The detector simulation is defined in `A02RunSimulation.py`. The simulated electric fields are folded with the antenna and amplifier response and the ARIANNA high-low trigger is simulated. Because we did not simulate the emitter with the correct amplitude, we manually tuned the threshold to trigger efficiently on the pulse. 

The NuRadioMC simulation is then executed with

```sh
python A02RunSimulation.py input_spice.hdf5 detector_db.json config_spice.yaml output_spice.hdf5 output_spice.nur
```

By specifying the last keyword argument `output_spice.nur`, NuRadioMC will save all voltage traces of all events in the NuRadioReco data format. 

### 4th step: Reconstruction of simulated events
Then, we use the simulated events (`output_spice.nur`) as input for a NuRadioReco reconstruction to determine the incoming signal direction using different algorithms. The goal of this study is to test the performance of the reconstruction and to investigate possible biases from interference with signal reflected off the ice surface. 

The NuRadioReco reconstruction is defined in `A03reconstruct_sim.py`. To execute the reconstruction run
```sh
python A03reconstruct_sim.py output_spice.nur
```
This script will also plot the simulated electric fields.

### 5th step: visualization of results
The script `A04plot_results.py` visualizes the results of the reconstruction. 

