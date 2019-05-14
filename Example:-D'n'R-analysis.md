In this example, we calculate the efficiency of an antenna to observe the direct as well as the reflected Askaryan signal. For most geometries we get a total internal reflection of the Askaryan signal at the ice surface, i.e., the ice-air interface acts as a mirror. Hence, an antenna installed within the ice has the chance to see two pulses: one pulse that propagated straight to the antenna and a second pulse that was reflected off the surface. This D'n'R (direct and reflected) technique is very powerful and an Askaryan neutrino detector benefits strongly from detecting both pulses: First, it provides a unique signature to identify a neutrino interaction in the ice as origin of the detected radio signal, and second, the time difference between the two pulses allows the reconstruction of the distance to the neutrino interaction vertex which is crucial to determine the neutrino energy. 

There are several effects that influence the efficiency of detecting both pulses that are all taken into account in the NuRadioMC simulation: 
* The reflection coefficient depends on the incident angle of the radio pulse at the ice surface and can range from 1 (total internal reflection) to 0 (no reflection) at the Brester angle. 
* The reflection results in a phase shift of the Askaryan pulse which can alter the maximum amplitude of the pulse
* Due to the changing index of refraction in the upper ice layers -- the firn --  the signal propagates on curved paths. We find all possible paths to each antenna via raytracing. We not that not only a 'direct' and 'reflected' path will provide a useful signature but any two distinct paths through the ice to the antenna. In case only one solution exists, the efficiency to detect two pulses is of course zero. 
* The different ray paths correspond to different launch angles of the signal. This results in a strong modulation of the amplitude of the Askaryan signal as it corresponds to different viewing angles.
* The antenna has a different sensitivity to different incoming signal directions. 
* The two ray paths have different propagation distances and potentially propagate through the ice with different attenuation lengths. 

In the following, we describe how to simulate the D'n'R detection efficiency with NuRadioMC and explain the relevant parts of the code. The full code of this example can be found in [NuRadioMC/examples/02_DnR](https://github.com/nu-radio/NuRadioMC/tree/master/NuRadioMC/examples/02_DnR).

## Setup of the detector 
The D'n'R efficiency depends on the depth of an antenna, hence, we want to define a detector with several antennas of the same kind at different depths. As antenna type, we choose a bicone antenna as used by the ARA experiment as such an antenna is sensitive to the dominant vertical polarization, fits into narrow boreholes, and has very little signal dispersion which helps to measure the time difference between the two pules. 

The following JSON defines a corresponding detector with a vertically oriented bicone antenna every 10m (see [here](https://github.com/nu-radio/NuRadioMC/blob/master/NuRadioMC/examples/02_DnR/detector/string_to_100m.json) the full file):

```JSON
{
    "channels": {
	"1": {
	    "ant_orientation_phi": 0.0,
	    "ant_orientation_theta": 0.0,
	    "ant_position_x": 0.0,
	    "ant_position_y": 0.0,
	    "ant_position_z": -10.0,
	    "ant_rotation_phi": 90.0,
	    "ant_rotation_theta": 90.0,
	    "ant_type": "bicone_v8",
	    "channel_id": 0,
           ...	    
	},
	"2": {
	    "ant_orientation_phi": 0.0,
	    "ant_orientation_theta": 0.0,
	    "ant_position_x": 0.0,
	    "ant_position_y": 0.0,
	    "ant_position_z": -20.0,
	    "ant_rotation_phi": 90.0,
	    "ant_rotation_theta": 90.0,
	    "ant_type": "bicone_v8",
	    "channel_id": 1,
           ...	    
	},
        ...
        "10": {
	    "ant_orientation_phi": 0.0,
	    "ant_orientation_theta": 0.0,
	    "ant_position_x": 0.0,
	    "ant_position_y": 0.0,
	    "ant_position_z": -100.0,
	    "ant_rotation_phi": 90.0,
	    "ant_rotation_theta": 90.0,
	    "ant_type": "bicone_v8",
	    "channel_id": 9,
           ...
	}
    },
    "stations": {
	"1": {
	   ...
	    "pos_altitude": 0,
	    "pos_easting": 0,
	    "pos_northing": 0,
	    "pos_site": "southpole"
	}
    }
}
```
We also specified that the station is located at the South Pole so that an appropriate ice model is used. 

## generate a list of input files
It does make sense to study the D'n'R efficiency as a function of neutrino energy. Hence, we can use the same script to generate the input event list as in the [effective volume simulation tutorial. ](https://github.com/nu-radio/NuRadioMC/wiki/Tutorial).

## setup detector simulation

So far we discussed how to simulate the detector response and how to simulate the trigger (see [tutorial](https://github.com/nu-radio/NuRadioMC/wiki/Tutorial)). In the detector simulation, all signals that reach the antenna from the different ray path solutions, are combined into a single voltage trace on which the trigger condition is determined. However, for the D'n'R study, we not only need to determine if the detector could observer/trigger a certain event but also if both pulses are visible. Hence, we wrote a dedicated _NuRadioReco_ module called _calculateAmplitudePerRaySolution_ which simulates the antenna response to each pulse separately and calculates and saves the resulting maximum amplitude. Hence, we can calculate afterward if a triggered event has two visible pulses. 

The relevant parts of the detector simulation are (the full file is available [here](https://github.com/nu-radio/NuRadioMC/blob/master/NuRadioMC/examples/02_DnR/E01detector_simulation.py)):

```python
class mySimulation(simulation.simulation):
    def _detector_simulation(self):
        calculateAmplitudePerRaySolution.run(self._evt, self._station, self._det)
        # save amplitudes per ray tracing solution to hdf5 data output
        sg = self._mout_groups[self._station_id]
        n_antennas = self._det.get_number_of_channels(self._station_id)
        if('max_amp_ray_solution' not in sg):
            sg['max_amp_ray_solution'] = np.zeros((self._n_events, n_antennas, 2)) * np.nan
        ch_counter = np.zeros(n_antennas, dtype=np.int)
        for efield in self._station.get_sim_station().get_electric_fields():
            for channel_id, maximum in iteritems(efield[efp.max_amp_antenna]):
                sg['max_amp_ray_solution'][self._iE, channel_id, ch_counter[channel_id]] = maximum
                ch_counter[channel_id] += 1  
                
        # start detector simulation
        efieldToVoltageConverterPerChannel.run(self._evt, self._station, self._det)  # convolve efield with antenna pattern
        # downsample trace back to detector sampling rate
        channelResampler.run(self._evt, self._station, self._det, sampling_rate=1. / self._dt)
        # bandpass filter trace, the upper bound is higher then the sampling rate which makes it just a highpass filter
        channelBandPassFilter.run(self._evt, self._station, self._det, passband=[80 * units.MHz, 1000 * units.GHz],
                                  filter_type='butter', order=2)
        channelBandPassFilter.run(self._evt, self._station, self._det, passband=[0, 500 * units.MHz],
                                  filter_type='butter', order=10)
        triggerSimulator.run(self._evt, self._station, self._det,
                             threshold=2 * self._Vrms,
                             triggered_channels=None,
                             number_concidences=1,
                             trigger_name='pre_trigger_2sigma')
```
As trigger condition we choose a simple threshold trigger of 2 Vrms that runs on all channels/antennas independently. 

## Run NuRadioMC simulation
Now the NuRadioMC simulation needs to be run following the instructions from [here](https://github.com/nu-radio/NuRadioMC/wiki/Tutorial#running-the-simulation) and [here](https://github.com/nu-radio/NuRadioMC/wiki/Running-on-a-cluster).

## Analysis of NuRadioMC simulation
We assume that all events that produce at least a 3 sigma (3 x Vrms) signal can be detected. For the second pulse the requirement can be reduced to a somewhat smaller signal of 2 sigma. Furthermore, we require that the time difference between the two pulses is smaller than 430 ns which corresponds to a typical record length. Hence, we calculate the two conditions for each event. 
C_3 = A_1 >= 3 Vrms or A_2 >= 3 Vrms
and 
C1 = ((A_1 >= 3 * Vrms) or (A_1 >= 3 * Vrms)) and ((A_1 >= 2 * Vrms) and (A_1 >= 2 * Vrms)) and (dT < 430 ns)

Then the D'n'R efficiency is given by
sum(C1)/sum(C3)
where the sum is over all simulated events. We do this calculation for each simulated antenna. The corresponding Python code is just a couple of lines
```python
fin = h5py.File(args.inputfilename, 'r')

weights = np.array(fin['weights'])
n_events = fin.attrs['n_events']
Vrms = fin.attrs['Vrms']

depths = np.array(fin['station_101'].attrs['antenna_positions'])[:, 2]
print("simulated depths ", depths)

eff1 = np.zeros_like(depths)
eff2 = np.zeros_like(depths)
eff3 = np.zeros_like(depths)

for iD, depth in enumerate(depths):
    As = np.array(fin['station_101']['max_amp_ray_solution'][:,iD])
    mask = np.isnan(As[:, 0]) | np.isnan(As[:, 1])
    As = As[~mask]
    Ts = np.array(fin['station_101']['travel_times'][:, iD])[~mask]
    dTs = np.abs(Ts[:, 1] - Ts[:, 0])
    C3 = (As[:, 0] >= 3 * Vrms) | (As[:, 1] >= 3 * Vrms)
    
    C1 = ((As[:, 0] >= 3 * Vrms) | (As[:, 1] >= 3 * Vrms)) & ((As[:, 0] >= 2 * Vrms) & (As[:, 1] >= 2 * Vrms)) & (dTs < 430 * units.ns)
    C2 = ((As[:, 0] >= 3 * Vrms) & (As[:, 1] >= 3 * Vrms)) & (dTs < 430 * units.ns)
    C4 = ((As[:, 0] >= 4 * Vrms) & (As[:, 1] >= 4 * Vrms)) & (dTs < 430 * units.ns)
    
    eff1[iD] = np.sum(weights[~mask][C1])/ np.sum(weights[~mask][C3])
    eff2[iD] = np.sum(weights[~mask][C2])/ np.sum(weights[~mask][C3])
    eff3[iD] = np.sum(weights[~mask][C4])/ np.sum(weights[~mask][C3])
    
     
fig, (ax) = plt.subplots(1, 1, figsize=(6, 5))
sort_mask = np.argsort(depths)
ax.plot(depths[sort_mask], eff1[sort_mask], 'o-', label='one pulse > 3 sigma, one pulse > 2 sigma')
ax.plot(depths[sort_mask], eff2[sort_mask], "d--", label="both pulses > 3 sigma")
ax.plot(depths[sort_mask], eff3[sort_mask], "^:", label="both pulses > 4 sigma")
ax.set_xlim(0, -100)
ax.set_ylim(0, 1)
ax.set_xlabel("depth [m]")
ax.set_ylabel("efficiency")
ax.set_title("neutrino energy {:.2g}eV".format(np.array(fin['energies']).mean()))
ax.legend(fontsize='x-small', numpoints=1)
fig.tight_layout()
# fig.savefig("{}.png".format(os.path.basename(args.inputfilename)))
plt.show()
```
The full file can be found [here](https://github.com/nu-radio/NuRadioMC/blob/master/NuRadioMC/examples/02_DnR/A01analyse_simulation.py). 

If this analysis is performed with 10 million input events per energy bin, the following results are obtained:

1e17.0eV_1e+07.hdf5.png
1e18.0eV_1e+07.hdf5.png




