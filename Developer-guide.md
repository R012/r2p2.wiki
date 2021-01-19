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

### Controller files

## Creating a new stage

## API structure

## Extending the simulator
