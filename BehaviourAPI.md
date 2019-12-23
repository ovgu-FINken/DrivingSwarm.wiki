# Overview

NOTE: The BehaviourAPI has not yet been thoroughly tested. There may be a LOT of errors. You can help find and fix them 😁️

## Motivation
While working with the turtlebots we came across the problem of coordination in a multi-master environment.
If you want the benefit of failure safety and the "correctness" of multi-master for independent robots,
you will probably want to be able to coordinate them from an unified point / potentially even have hierarchy between them.

## How it works

![BehaviourAPI example graph](https://github.com/ovgu-FINken/DrivingSwarm/blob/master/doc/BehaviourAPI/BehaviourAPI_doku.png)

The BehaviourAPI builds on ROS services and the ROS actionlib (and it's SimpleActionClient / -Server).
An instance of `aserver` needs to run on the coordination target, this starts a SimpleActionServer and then waits for goals / actions.
You can provide these by creating an ActionClient and sending goals to the server.  
For the BehaviourAPI these goals consist of the target launch file's filename, the package's name and optional arguments for the launchfile-call.  
The server then calls `roslaunch pkg file.launch arg1:=....` and waits for a feedback-service to be started. 
This is necessary because we do not make assumptions how the started behaviour works and we need to know when/whether it has crashed/finished/progressed.  
The server then periodically polls the started service, which has to implement a method named `get_status`. This method returns a message and a percentage for indicating progress.
The sent message is then interpreted (first three letters being `SUC`, `ERR` or `PRO`) and feedback is provided to the respective ActionClient.

### `aclient`
`aclient` is the provided method of communicating with `aserver`. It can be started in two modes, interactive (cf. [Interactive mode](#TODO)) and non-interactive (or "flow-mode").
On starting, `aclient` will try to connect all servers in the namespaces of `cfg/bot_list.yaml`. It will not look for new available servers afterwards.  
In flow-mode, `aclient` will then run through the behaviours described in `cfg/behaviour_flow.yaml` and send them sequentially to the available servers.
**If** the behaviour is in `cfg/behaviour_list.yaml` in both the coordinator and the coordination target, the goal will then be executed.
`aserver` will wait for the flow-item to be completed on all clients (cf. [Option for staggered behaviour](#TODO)) before sending a new one.

# Usage
## Add a new behaviour

### in files
Generally, the behaviour's name should be the same everywhere - the launch file should just be `<behaviour_name>.launch`, the launched service should also be called the same.  
For adding a new behaviour you have to add it within it's corresponding package to `cfg/behaviour_list.yaml` and the respective goal in `cfg/behaviour_flow.yaml`:
TODO
```yaml
- [behav_name, pkg_name, "['arg1:=val', 'arg2:=...']"]
```

### `get_status` service
`aserver` expects the launched behaviour to start a service with a callable method `get_status`, returning an instance of `cfg/BehaviourStatus.srv`.
This service is used for communication between server and behaviour.
`prog_perc` is supposed to indicate the behaviour's progress in percent, `msg` is used for both communicating the status and providing a message to the ActionCLient on the other end.
Status is conveyed through the first three letters:
- `PRO` stands for progress, meaning the behaviour is still running.
- `SUC` stands for success, meaning the behaviour has succeeded.
- `ERR` stands for error, meaning the behaviour has encountered a fatal error.
It is important that, before exiting, the final message is sent with the appropriate status.

## Use `aclient` in flow-mode
In non-interactive mode (parameter `inter_mode`), `aclient` will sequentially send the goals in `cfg/behaviour_flow.yaml`.
Only after all clients have completed the current item (cf. [Option for staggered behaviour](#TODO)), the next will be sent.


## Examples
As an example on how to use the BehaviourAPI, you can look at `atest`. This node has been designed to be a very basic example of how to use the API.

# Errors

## Service not available
After completing a behaviour-flow and immediately relaunching the aclient node, there seems to be errors with the service not being shut down / available again?

# TODO

## Interactive mode
An interactive mode in which you would be able to request the current tasks' status and interact with them is planned but not implemented yet.

## TUI
A TUI for live control based on the interactive mode is planned but not implemented yet.

## Option for staggered behaviour
Add an option for not waiting for other servers for sending newer flow-items.