## Station properties
### event_group_ids
shape: (n_events)

contains the event group ids of the triggered events

### event_ids
shape: (n_events)

the unique event ids within one event group (starts counting from zero for each event group)

### shower_id
shape: (n_showers)

the unique id of a shower

### travel_times
shape: (n_showers, n_channels, n_ray_tracing_solutions)

the signal propagation time from the start of the shower to the channel/antenna

### max_amp_shower_and_ray
shape: (n_showers, n_channels, n_ray_tracing_solutions)

the maximum signal amplitude after full detector simulation (antenna response + filers, cables and amplifiers)

### time_shower_and_ray
shape: (n_showers, n_channels, n_ray_tracing_solutions)

the (absolute) time of the maximum signal amplitude after full detector simulation (antenna response + filers, cables and amplifiers)



### maximum_amplitudes_envelope
shape: (n_events, n_channels)

the maximum amplitude of the envelope of the channel trace (per event)

### multiple_triggers_per_event
shape: (n_events, n_triggers)

a boolean array that specifies if an event fulfills a certain trigger. The index of the trigger can be translated to the trigger name via the attribute 'trigger_names'

### multiple_triggers
shape: (n_showers, n_triggeres)

a boolean array that specifies if a shower contributed to an event that fulfills a certain trigger. The index of the trigger can be translated to the trigger name via the attribute 'trigger_names'

