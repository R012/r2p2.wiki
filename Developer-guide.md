# Developer guide
This page provides an overview of how the R2P2 behaves, and aims to provide a guide about how to extend it. It does not, however, go in-depth into implementation details.

### Table of contents
* [Configuration](https://github.com/ISG-UAH/r2p2/wiki/Developer-guide#configuration)
    * [Scenario files](https://github.com/ISG-UAH/r2p2/wiki/Developer-guide#scenario-files)
    * [Robot files](https://github.com/ISG-UAH/r2p2/wiki/Developer-guide#robot-files)
    * [Controller files](https://github.com/ISG-UAH/r2p2/wiki/Developer-guide#controller-files)
* [Creating a new stage](https://github.com/ISG-UAH/r2p2/wiki/Developer-guide#creating-a-new-stage)
* [API structure](https://github.com/ISG-UAH/r2p2/wiki/Developer-guide#api-structure)
* [Extending the simulator](https://github.com/ISG-UAH/r2p2/wiki/Developer-guide#extending-the-simulator)

## Configuration
Configuration of the R2P2 simulator is performed using JSON files. In the provided package, these files live under the conf/ folder. Note, however, that they may be stored anywhere in the system, provided that the correct path to the resource is supplied when required.

R2P2 distinguishes three different kinds of configuration files: scenario files, robot files and controller files. Scenario files supply specific information about scenario configuration, such as stage file location, robot configuration file location, and controller configuration file location. Robot files specify physical parameters of the robot so that it may properly be simulated. Finally, controller files include information required to configure the corresponding controller; note that the parameters required by different kinds of controllers may vary, and so they will not be covered in-depth as part of this developer guide. Examples will, however, be provided for the sake of clarity.

### Scenario files

Scenario files are always comprised of four differen parameters: a stage file, a robot file, a controller file and a gui boolean:
* **stage**: path to the image file representing the stage that will be used in this scenario. Refer to [Creating a new stage](https://github.com/ISG-UAH/r2p2/wiki/Developer-guide#creating-a-new-stage) for further considerations on the properties of these images.
* **robot**: path or paths to the configuration JSON files describing the physical hardware or set of hardware to be simulated. Refer to [Robot files](https://github.com/ISG-UAH/r2p2/wiki/Developer-guide#robot-files) for more information about the structure of this kind of file.
* **controller**: path or paths to the configuration JSON files describing the controller or set of controllers that will be used for this scenario. Refer to [Controller files](https://github.com/ISG-UAH/r2p2/wiki/Developer-guide#controller-files) for more information about the structure of this kind of file.
* **gui**: boolean indicating whether a graphical representation of the simulation should be used. Unless resource or time contraints apply, this parameters is recommended to be set to true. Please, do keep in mind that setting it to false will use fixed, simulated timesteps according to a 60FPS frame rate in order to ensure stability.

All required paths can be expressed as absolute or relative within the system. Note that relative paths are expressed from the folder where the main R2P2 python module, `r2p2.py`, is stored, and not from the folder containing the configuration file.

The following is an example derived from the `scenario-default.json` provided under the `conf` folder within the simulator's package. Be advised that alterations to this file will change how the simulator behaves when loading it without supplying a specific scenario file, as this is the fallback value for said parameter.

```Json
{
    "stage": "../res/demo1.png",
    "robot": ["../conf/robot.json"],
    "controller": "../conf/controller-telecom.json",
    "gui": true
}
```

### Robot files
Robot files represent the hardware used for the simulation and, as such, are comprised of several required parameters. Although its appearance may be daunting, most parameters are not used if not operating with a task planning controller, or a similar custom controller.

* **id**: Identifier of the robot. It should be unique within the simulation, and is used to tag specific log messages, in order to provide clarity.
* **x**: Initial position over the horizontal axis, expressed in pixels.
* **y**: Initial position over the vertical axis, expressed in pixels.
* **orientation**: Initial orientation angle, expressed in degrees for readibility purposes.
* **sonar_range**: minimum and maximum distance at which the sonars operate, with both bounds included as part of the range. Expressed as pixels. Note that any obstacles located at a distance outside this range will **not** be detected by the robot.
* **radius**: radius of the robot.
* **max_speed**: maximum speed the robot can reach, expressed in pixels per second. Values above this parameter will be reduced to the supplied value.
* **step**: pixels moved per timestep unit. Only maintained for the sake of legacy compatibility with earlier versions of the provided task planning controller, and likely to be deprecated in the future.
* **battery**: battery charge, expressed as an arbitrary integer. Currently only used by task planning applications.
* **charging_rate**: amount of battery recharged per frame while actively charging. Currently only used by task planning applications.
* **movement_cost**: amount of battery drained per frame while moving. Currently only used by task planning applications.
* **reading_cost**: amount of battery drained per CO2 reading performed. Currently only used by task planning applications.
* **picture_cost**: amount of battery drained per picture taken. Currently only used by task planning applications.
* **generic_cost**: amount of battery drained by performing any action other than those specified earlier. Currently only used by task planning applications.
* **color**: color with which to represent the robot, expressed as a string. Note that certain colors may not be supported.

The following is an example derived from the `robot.json` provided under the `conf` folder within the simulator's package:
```Json
{
    "id": 0,
    "x": 260,
    "y": 100,
    "orientation": 0,
    "sonar_range": [0.5, 25],
    "radius": 5,
    "sonars": [0, 45, 70, 290, 315],
    "max_speed": 50,
    "step": 10,
    "battery": 100,
    "charging_rate": 5,
    "movement_cost": 0,
    "reading_cost": 10,
    "picture_cost": 5,
    "generic_cost": 0,
    "color": "blue"
}
```

### Controller files

## Creating a new stage

## API structure

## Extending the simulator
