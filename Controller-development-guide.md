# Controller development guide

Explicar cómo hacer otro controlador naive con un una velocidad angular constante.

## Configuration

Create a new controller configuration file

conf/controller-naive.json
~~~Python
{
	"class": "naive_controller.Naive_Controller"
}
~~~

## Controller API

~~~Python
from controller import Controller, upd_sensor_angles

class Naive_Controller(Controller):
    """
        Class implementing an extremely simple naive controller.
        Not really dependable, meant to serve as a simple example
        only.
    """
    def __init__(self, config):
        """
            Constructor for the Naive_Controller class.
            Outputs:
                - A configured Naive_Controller object.
        """
        super().__init__("NAIVE", config)

    @upd_sensor_angles
    def control(self, dst):
        """
            Driver function to centralize and standardize the controller. Can be modified by child classes,
            provided that the result value always is a tuple of the form (angular velocity, acceleration)
        """
        return 3, 0
~~~

~~~Python
    def control(self, dst):
        """
            Driver function to centralize and standardize the controller. Can be modified by child classes,
            provided that the result value always is a tuple of the form (angular velocity, acceleration)
        """
        return 3, 0
~~~