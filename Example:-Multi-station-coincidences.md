In this example we calculate the probability to measure the same neutrino in multiple stations. For a discovery detector, one objective is a large sensitivity which means that stations need to be separated far enough to minimize station coincidences. Here, we show how this can be studied as a function of station separation and antenna depth with NuRadioMC.

# 1st step: Generation of detector layout
We consider two simplified detectors. The first one is a surface oriented station consisting of LPDAs and dipoles. To save computing time, we only simulate two orthogonally oriented horizontal LPDAs at 2m depth and one dipole at 5m depth to cover all signal polarizations. The second one is a deep detector, approximated with a single dipole antenna at 50m depth. 

We first define a the layout of a single station
```JSON
{
    "channels": {
        "1": {
            "adc_n_samples": 512,
            "adc_sampling_frequency": 1.0,
            "ant_orientation_phi": 0.0,
            "ant_orientation_theta": 180.0,
            "ant_position_x": -3.0,
            "ant_position_y": -0.0,
            "ant_position_z": -1.0,
            "ant_rotation_phi": 0.0,
            "ant_rotation_theta": 90.0,
            "ant_type": "createLPDA_100MHz",
            "channel_id": 0,
            "commission_time": "{TinyDate}:2017-11-01T00:00:00",
            "decommission_time": "{TinyDate}:2038-01-01T00:00:00",
            "station_id": 101
        },
        "2": {
            "adc_n_samples": 512,
            "adc_sampling_frequency": 1.0,
            "ant_orientation_phi": 0.0,
            "ant_orientation_theta": 180.0,
            "ant_position_x": 0.0,
            "ant_position_y": 3.0,
            "ant_position_z": -1.0,
            "ant_rotation_phi": 270.0,
            "ant_rotation_theta": 90.0,
            "ant_type": "createLPDA_100MHz",
            "channel_id": 1,
            "commission_time": "{TinyDate}:2017-11-01T00:00:00",
            "decommission_time": "{TinyDate}:2038-01-01T00:00:00",
            "station_id": 101
        },
        "3": {
            "adc_n_samples": 512,
            "adc_sampling_frequency": 1.0,
            "ant_orientation_phi": 0.0,
            "ant_orientation_theta": 0.0,
            "ant_position_x": 3.0,
            "ant_position_y": 3.0,
            "ant_position_z": -5.0,
            "ant_rotation_phi": 90.0,
            "ant_rotation_theta": 90.0,
            "ant_type": "bicone_v8",
            "channel_id": 2,
            "commission_time": "{TinyDate}:2017-11-01T00:00:00",
            "decommission_time": "{TinyDate}:2038-01-01T00:00:00",
            "station_id": 101
        },
        "4": {
            "adc_n_samples": 512,
            "adc_sampling_frequency": 1.0,
            "ant_orientation_phi": 0.0,
            "ant_orientation_theta": 0.0,
            "ant_position_x": 0,
            "ant_position_y": 0,
            "ant_position_z": -40.0,
            "ant_rotation_phi": 90.0,
            "ant_rotation_theta": 90.0,
            "ant_type": "bicone_v8",
            "channel_id": 3,
            "commission_time": "{TinyDate}:2017-11-01T00:00:00",
            "decommission_time": "{TinyDate}:2038-01-01T00:00:00",
            "station_id": 101
        }
    },
    "stations": {
        "1": {
            "commission_time": "{TinyDate}:2017-11-04T00:00:00",
            "decommission_time": "{TinyDate}:2038-01-01T00:00:00",
            "pos_altitude": 2800.0,
            "pos_site": "southpole",
            "position": "SP1",
            "station_id": 101
        }
    }
}
```
and then use a Python script to generate a x-y grid of stations. 
```python
import copy
import json

with open("single_position.json") as fin:
    detector_single = json.load(fin)
    
    detector_full ={}
    detector_full['stations'] = detector_single['stations'] 
    detector_full['channels'] = {} 
    i = -1
    distances = [0, 100, 250, 500, 750, 1000, 1250, 1500]
    for x in distances:
        for y in distances:
            for sign in [-1, 1]:
                for channel in detector_single['channels'].values():
                    i += 1
                    channel = copy.copy(channel)
                    channel['ant_position_x'] += (x * sign)
                    channel['ant_position_y'] += (y * sign)
                    channel['channel_id'] = i
                    detector_full['channels'][str(i+1)] = channel
            
    with open('horizontal_spacing_detector.json', 'w') as fout:
        json.dump(detector_full, fout, indent=4, separators=(',', ': '))
```
Simulating such a detector will allow to determine the probability that the central station at (0,0) measured a signal in coincidence with any of its surrounding stations of a certain distance. 
