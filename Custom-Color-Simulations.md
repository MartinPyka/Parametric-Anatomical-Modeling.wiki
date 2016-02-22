#Custom Color Simulations

To create your own custom color simulation scheme, you need to subclass a LabelController and add it to the available label controllers.

Example:

    from pam.pam_anim import anim_functions
    
    class MyLabelController(anim_functions.LabelController):
        """My Label Controller"""

        identifier = 'MyLabelController'
        name = "My Label Controller"
        description = "Controls my labels"

        def getInitialLabel(self, neuronGroupID, neuronID, neuronGroups):
            ng = neuronGroups[neuronGroupID]

            layerValue = {'red': 0.0, 'green': 0.0, 'blue': 0.0}
            if ng.name == 'my_red_layer':
                layerValue['red'] = 1.0
            else:
                layerValue['blue'] = 1.0
            return layerValue

    anim_functions.addLabelController(MyLabelController())

This will cause the color simulation to generate red spikes on a specific layer with the name `my_red_layer`, and blue spikes on all others.

## The core functions
There are four core functions for the labels that you can overwrite. The following functions are from the base class `LabelController`.

### getInitialLabel(...)
This function determines what the initial label of a spike should be. The base label controller uses `red`, `green and `blue` labels, but you can define your own labels here. Note that only spikes that are not caused by a different spike will use this function to determine the initial label.

    def getInitialLabel(self, neuronGroupID, neuronID, neuronGroups):
        """Return an initial label for a neuron when an update is called
        for the first time
        :param int neuronGroupID: id of neuron group
        :param int neuronID: id of neuron
        :param list neuronGroups: all neuron groups
        .. note::
            Every entry in `neuronGroups` is an object with the following properties:
                * name
                * particle_system
                * count
                * areaStart
                * areaEnd
                * connections
            See data.py for a detailed description
        :return: color values
        :rtype: dict
        """
        ng = neuronGroups[neuronGroupID]

        layerValue = {"blue": 0.0, "red": 0.0, "green": 0.0}
        if (neuronID + neuronGroupID) % 2 == 0:
            layerValue["blue"] = 1.0
        else:
            layerValue["red"] = 1.0
        return layerValue

