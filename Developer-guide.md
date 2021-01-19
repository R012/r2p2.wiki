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

### Robot files

### Controller files

## Creating a new stage

## API structure

## Extending the simulator
