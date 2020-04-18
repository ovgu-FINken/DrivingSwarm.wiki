## Purpose
This package contains all the stuff that is not only needed for simulation

## Typical usages

## Possible Errors

## Nodes
### [assign_turtle_ids](https://github.com/ovgu-FINken/DrivingSwarm/wiki/assign_turtle_ids)
In our scenario not all localisation systems know which turtlebot belongs to which target they are tracking.
This nodes transfers this information from localisation systems that do have the mapping from target to turtlebot.

**Example:**
There are 3 robots which are simultaneously tracked by the UWB and camera localisation system.
The camera simply sees three targets, but cannot assign them any ids, as they look identical.
The UWB system however, can uniquely identify the robots by the id that is sent by the DWM modules.

For each target in one localisation system this nodes finds the nearest neighbor in the other localisation system and transfers the target->robot mapping information.

**Example Usage**:
```xml
  <node pkg="driving_swarm_loc" type="assign_turtle_ids" name="assign_turtle_ids">
    <param name="loc_system_source" value="loc_system_fake_UWB"/>
    <param name="loc_system_target" value="loc_system_fake_camera"/>
  </node>
```

### [combined_output](https://github.com/ovgu-FINken/DrivingSwarm/wiki/combined_output)
This nodes takes a dictionary of localisation system prefixes and according weights and computes the weighted average position for each turtlebot. It then publishes a transformation from `world` to each turtlebot.

**Example Usage:**
```xml
  <node name="driving_swarm_combined_output" pkg="driving_swarm_loc" type="combined_output">
    <rosparam param="loc_systems">
        {
         loc_system_fake_UWB: {weight: 0.3},
         loc_system_fake_camera: {weight: 1},
         loc_system_AMCL: {weight: 1}
        }
    </rosparam>
  </node>
```
### [convert_amcl_tf_tree](https://github.com/ovgu-FINken/DrivingSwarm/wiki/convert_amcl_tf_tree)
Converts the map->odom->tb/base_footprint transformation into a loc_system_AMCL->loc_system_AMCL/targetX transformation in order to comply with the format used by the other localisation systems. This requires a valid world->map transformation. (e.g. the one found by `find_map_to_world_transform`)
By default it uses 'AMCL' as localisation system and 'map' as source frame. But this can be changed with the `~loc_system_name`and the `~source_frame` ros paramters.

**Example Usage:**
```xml
<node name="convert_amclt_tf_tree" pkg="driving_swarm_loc" type="convert_amcl_tf_tree">
    <param name="bot_count" type="int" value="3"/>
</node>
```

### [find_map_to_world_transform](https://github.com/ovgu-FINken/DrivingSwarm/wiki/find_map_to_world_transform)
This node is used to find the world->map transformation. In other words: the transformation between the coordinate frame of amcl and the coordinate frame of the camera.
It uses the Coheren Point Drift algorithm to do so. The [pycpd](https://github.com/siavashk/pycpd) implementation is used.

**Example Usage:**
```xml
<node pkg="driving_swarm_loc" type="find_map_to_world_transform" name="find_map_to_world_transform">
  <param name="bot_count" value="$(arg robot_amount)"/>
</node>
```