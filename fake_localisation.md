## Purpose
A fully configurable fake localization system, that takes the data from gazebo and can add noise and fixed transformations.

It publishes the meta data according to the given loc_system_name.

## Typical usage
**Example**
`roslaunch driving_swarm_loc_sim fakelocalisation.launch botcount:=3 loc_system_name:="fake_uwb"`

## Parameters

bot_count default="1"


loc_system_offset_x default="0"

loc_system_offset_y default="0"

loc_system_rotation_angle default="0"


loc_system_scale_x default="1"

loc_system_scale_y default="1"


loc_system_name default="fakelocalisationDefaultName"


target_multiplicative_noise_translation_sigma default="0"

target_additive_noise_translation_sigma default="0"


target_multiplicative_noise_rotation_sigma default="0"

target_additive_noise_rotation_sigma default="0"


target_scale_x default="1"

target_scale_y default="1"


update_rate default="100.0"


meta_has_orientation default="false"

meta_correct_mapping default="false"

meta_accuracy default="1"