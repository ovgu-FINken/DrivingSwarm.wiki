## Purpose
This package contains the simulation related stuff. The camera and usb system are replaced by two fake_localisation-nodes. 

## Typical usage
`roslaunch driving_swarm_loc_sim simulate.launch robot_amount:=5`

## Possible Errors

## Launch files
### simulate.launch
This is the main launch file of this package. All other launch files are for internal use by this launch file.

**Arguments:**
|Name| Description | Default
|-|-|-|
|`map_path`| Path to prerecorded map. Will be published with map_server | `$(find driving_swarm_loc_sim)/maps/arena_one.yaml`
| `world_name`| Name of a gazebo world that will be used for simulation. | `arena_one`
| `robot_amount`| Amounts of robots spawned in the simulation | 1 |
| `init_pose`| Where the robots will be spawned | `-x 0.0 -y 0.0 -z 0.0`
| `auto_drive`| When this is enabled the robots will drive around while avoiding obstacles. | `False`

## Maps
Contains a map for the simulation. The size is nearly the same as in the swarm lab.

## Nodes
* [fake_localisation](https://github.com/ovgu-FINken/DrivingSwarm/wiki/fake_localisation)
    * a fully configurable fake localization system that takes the data from gazebo an can add noise and fixed transformations
    * For an overview of all possible configuration options look at fake_localistaion.launch.

* [fake_turtle_assign](https://github.com/ovgu-FINken/DrivingSwarm/wiki/fake_turtle_assign)
    * adds a tb3_\<j\> to each target\<j\> of a given loc_system (assumes the mapping is correct)
    * is currently used to simulate the assignment of module IDs of the UWB Localization System to turtlebot IDs 
    * The target to robot mapping is passed via rosparam as dictionary:
```xml
<node name="fake_turtlebot_assign" pkg="driving_swarm_loc_sim" type="fake_turtle_assign" respawn="false" output="screen">
  <param name="bot_count" type="int" value="$(arg bot_count)"/>
  <param name="update_rate" type="double" value="$(arg update_rate)"/>
  <param name="uwb_tf_prefix" type="string" value="$(arg uwb_tf_prefix)"/>
  <rosparam param="tb3_module_id_dict">
      {
      tb3_1: 1,
      tb3_2: 2,
      tb3_3: 3,
      tb3_4: 4,
      tb3_5: 5,
      tb3_6: 6,
      tb3_7: 7,
      tb3_8: 8,
      tb3_9: 9,
      tb3_10: 10
      }
  </rosparam>
</node>
```

## urdf
This folder contains urdf files which are a slight modification from the default turtlebot ones.
They take the `laser_frame` argument. This is used in `init_robots.launch` in order to make the robots funktion with TF-prefixes.

## worlds
Contains one example gazebo world which corresponds to the prerecorded map in `/maps`