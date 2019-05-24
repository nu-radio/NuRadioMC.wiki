# Example: Pulser calibration measurement
NuRadioMC can not only be used to simulate neutrino interactions and their radio emission but is also capable of simulating typical calibration measurements. In this example we simulate the following measurement:

A emitting antenna is lowered into a ~2km deep borehole at the South Pole (originally drilled by the SPICE collaboration for environmental sciences but left open for scientists to use). Short pulses are emitted and received by an ARIANNA detector station equipped with 4 downward facing LPDA antennas and 4 dipoles. All antennas are buried at at depth of a few meters. 

...

### 2nd step: generate input file
The script `A01generate_pulser_events.py` is an example of a custom event generator that simulates vertices along the SPICE core hole, i.e., the same x-y coordinates but different depths. Just execute to generate the input file.
```python
python A01generate_pulser_events.py
```

### 3rd step: run NuRadioMC simulation
The detector simulation is defined in `A02RunSimulation.py`. The simulated electric fields are folded with the antenna and amplifier response and the ARIANNA high-low trigger is simulated. Because we did not simulate the emitter with the correct amplitude, we manually tuned the threshold to trigger efficiently on the pulse. 

