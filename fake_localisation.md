## Purpose
A fully configurable fake localization system, that takes the data from gazebo and can add noise and fixed transformations.

It publishes the meta data according to the given loc_system_name.

## Typical usage
**Example:**

`roslaunch driving_swarm_loc_sim fakelocalisation.launch botcount:=3 loc_system_name:="fake_uwb"`

## Parameters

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
| target_multiplicative_noise_rotation_sigma | sigma of the normal distributed multiplicative rotation noise | 1 |
target_additive_noise_rotation_sigma sigma of the normal distributed additive rotation noise | 0 |
target_scale_x default="1"

target_scale_y default="1"


update_rate default="100.0"


meta_has_orientation default="false"

meta_correct_mapping default="false"

meta_accuracy default="1"