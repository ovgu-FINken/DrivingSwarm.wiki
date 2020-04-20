## Purpose
A fully configurable fake localization system, that takes the data from gazebo and can add noise and fixed transformations.

It publishes the meta data according to the given loc_system_name.

## Typical usage
**Example:**

`roslaunch driving_swarm_loc_sim fakelocalisation.launch botcount:=3 loc_system_name:="fake_uwb"`

## Parameters
**Example:**

fakelocalisation.launch

| Parameter| Description | Default |
|----------|-------------|---------|
| bot_count | Amount of Bots| 1 |
| loc_system_offset_x | static offset in x direction | 0 |
| loc_system_offset_y | static offset in y direction | 0 |
| loc_system_rotation_angle | static rotation angle | 0 |
| loc_system_scale_x | static scale factor in x direction | 1 |
| loc_system_scale_y | static scale factor in y direction | 1 |
| loc_system_name | name of the localization system | "fakelocalisationDefaultName" | 
| target_multiplicative_noise_translation_sigma | sigma of the normal distributed multiplicative translation noise | 0 |
| target_additive_noise_translation_sigma | sigma of the normal distributed additive translation noise | 0 | 
| target_multiplicative_noise_rotation_sigma | sigma of the normal distributed multiplicative rotation noise | 1 | target_additive_noise_rotation_sigma sigma of the normal distributed additive rotation noise | 0 |
| update_rate | how often the position is updated | 100.0 |
| meta_has_orientation | sets the information in the metadata msg | false |
| meta_correct_mapping | sets the information in the metadata msg and controls if the target id corresponses with the correct turtlebot-id or is random | false |
| meta_accuracy | sets the information in the metadata msg | 1 | 