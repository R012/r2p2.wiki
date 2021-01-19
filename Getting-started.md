## Download

R2p2 is hosted in GitHub, so you can clone the repository as usual in Git:

```Bash
git clone https://github.com/ISG-UAH/r2p2.git
```
As an alternative you can download a zip file with the simulator as a direct download (checkout out the green button in the [r2p2 repository](https://github.com/ISG-UAH/r2p2)).

## Conda environment

We highly recommend to install r2p2 and its dependencies in a Conda environment as it maintains all the system independent from your host.

Install python 3.X version of [Anaconda](https://www.anaconda.com/distribution/) and then create a new conda environment.  Creating a Conda environment to run the simulator is extremely easy. Simply start your Conda console (if you are on Windows), or a regular command prompt and execute:

```Bash
conda create --name [name of the new environment] python=3.7
```

replacing `[name of the new environment]` for the actual name you want to use, for instance, `r2p2`, and pressing `y` when prompted to.

Next, enter the environment using
```Bash
conda activate [name of the new environment]
```
and confirm that the result of 
```Bash
python --version
```
is `Python 3.7.x`. Please observe that the prompt displays the environment you are running.

Afterwards, install the dependencies using pip and the requirements.txt file.

```Bash
 pip3 install -r requirements.txt
```
It should download and install automatically all the r2p2 dependencies.

And that's it, you are ready to run r2p2.


## Running the simulator

In order to run the simulator, simply execute the following command from the r2p2 folder:

```Bash
python r2p2.py
```

which runs a default scenario with a teleoperated robot on it. You can command 
the robot by using the arrows keys in the keyboard or a joystick.

Changing the simulated scenario is straitfoorward, just use the scenario parameter.

```Bash
python r2p2.py --scenario [path to scenario configuration JSON]
```

Additionally, if you would like to see the program's help, you may execute

```Bash
python r2p2.py --help
```
or

```Bash
python r2p2.py -h
```

Finally, if you would like to check the current version, use
```Bash
python r2p2.py --version