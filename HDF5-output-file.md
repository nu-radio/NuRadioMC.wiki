## Station properties
'', 'launch_vectors', 'max_amp_shower_and_ray', 'maximum_amplitudes', 'maximum_amplitudes_envelope', 'multiple_triggers', 'multiple_triggers_per_event', 'polarization', 'ray_tracing_C0', 'ray_tracing_C1', 'ray_tracing_reflection', 'ray_tracing_reflection_case', 'ray_tracing_solution_type', 'receive_vectors', 'shower_id', 'time_shower_and_ray', 'travel_distances', 'travel_times', 'triggered', 'triggered_per_event'


### event_group_ids
shape: (n_events)

contains the event group ids of the triggered events

### event_ids
shape: (n_events)

the unique event ids within one event group (starts counting from zero for each event group)

### shower_id
shape: (n_showers)

the unique id of a shower

### focusing_factor
shape: (n_showers, n_channels, n_ray_tracing_solutions)

the focusing factor for each signal trajectory from the shower to each antenna

### launch_vectors
shape: (n_showers, n_channels, n_ray_tracing_solutions, 3)

the 3-d launch vector of each signal trajectory from the shower to each antenna

### receive_vectors
shape: (n_showers, n_channels, n_ray_tracing_solutions, 3)

the 3-d receive vector of each signal trajectory from the shower to each antenna (pointing towards the signal arrival direction)

### polarization
shape: (n_showers, n_channels, n_ray_tracing_solutions, 3)

the 3-d polarization vector at the receiver in cartesian coordinates

### travel_times
shape: (n_showers, n_channels, n_ray_tracing_solutions)

the signal propagation time from the start of the shower to the channel/antenna

### travel_distances
shape: (n_showers, n_channels, n_ray_tracing_solutions)

the signal propagation distance from the start of the shower to the channel/antenna

### max_amp_shower_and_ray
shape: (n_showers, n_channels, n_ray_tracing_solutions)

the maximum signal amplitude after full detector simulation (antenna response + filers, cables and amplifiers)

### time_shower_and_ray
shape: (n_showers, n_channels, n_ray_tracing_solutions)

the (absolute) time of the maximum signal amplitude after full detector simulation (antenna response + filers, cables and amplifiers)


### triggered
shape: (n_showers)

if a shower contributed to an event that fulfilled a trigger

### triggered_per_event
shape: (n_events)

if an event triggered or not

### maximum_amplitudes
shape: (n_events, n_channels)

the maximum amplitude of the magnitude of the channel trace (per event)

### maximum_amplitudes_envelope
shape: (n_events, n_channels)

the maximum amplitude of the envelope of the channel trace (per event)

### multiple_triggers_per_event
shape: (n_events, n_triggers)

a boolean array that specifies if an event fulfills a certain trigger. The index of the trigger can be translated to the trigger name via the attribute 'trigger_names'

### multiple_triggers
shape: (n_showers, n_triggeres)

a boolean array that specifies if a shower contributed to an event that fulfills a certain trigger. The index of the trigger can be translated to the trigger name via the attribute 'trigger_names'

