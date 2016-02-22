#Custom Color Simulations

To create your own custom color simulation scheme, you need to subclass a LabelController and add it to the available label controllers.

Your label controller class should include the following:

- `identifier`: An id for your label controller
- `name`: Display name for the selection list
- `description`: description for the selection list
- Overwritten core functions
- Optional: Properties and a `draw`-function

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

### mixLabels(...)
This function is called, when a spike hits a neuron, that already has spiking information in it. The two labels should be mixed and the function should return a new label. In the base label controller, the RGB-values are simply averaged and returned.

    def mixLabels(self, layerValue1, layerValue2):
        """Function that is called when a spike hits a neuron and the two 
        labels need to be mixed together
        :param dict layerValues1: label of the given neuron
        :param dict layerValues2: label for the incoming spike
        :return: mixed colors
        :rtype: dict
        """
        newValue = {"blue": 0.0, "red": 0.0, "green": 0.0}

        newValue["blue"] = (layerValue1["blue"] + layerValue2["blue"]) / 2
        newValue["red"] = (layerValue1["red"] + layerValue2["red"]) / 2
        newValue["green"] = (layerValue1["green"] + layerValue2["green"]) / 2

        return newValue

### decay(...)
For every timestep in the simulation, the values have a chance to decay. The base label controller uses an exponential function to decrease all labels, darkening the color.

    def decay(self, labels, delta):
        """Calculate decay of a given label dict in a neuron
        :param float value: label value
        :param float delta: time since the last update for this neuron in ms
        :return: The new value after a decay has been applied
        :rtype: float
        """

        for key in labels:
            labels[key] = labels[key] * numpy.exp(-delta / self.tau)
        return labels

### labelToColor(...)
This function transforms your labels into a usable color for the spikes. The return value should be a list/tuple with 4 elements: red, green, blue and alpha. The values should be between 0 and 1.

    def labelToColor(self, layerValues, neuronID, neuronGroupID, neuronGroups):
        """Apply a color to a spike object from a given label
        :param layerValues: The label for this spike.
        :type layerValues: dict
        :param neuronID: The ID of the neuron this spike is originating from
        :type neuronID: int
        :param neuronGroupID: The ID of the neuron group
        :type neuronGroupID: int
        :param neuronGroups: A list of all neuron groups available. Every entry
          in this list is an object with the following properties:
            * name
            * particle_system,
            * count
            * areaStart
            * areaEnd
            * connections
            See data.py for a detailed description.
        :return: the color for this spike
        :rtype:  float[4]
        """
        red = layerValues["red"]
        blue = layerValues["blue"]
        green = layerValues["green"]

        return (red, green, blue, 1.0)

## Creating properties
To make your controller more flexible, you can add a property group and a draw function to your class. The Property Group (subclass of `bpy.props.PropertyGroup`) defines all your properties that can be set by the gui, and the `draw`-function draws the gui. The properties can then be accessed in the core functions using `self.getProps(bpy.context)`.

    class MaskLabelController(LabelController):
        """Similar to LabelController, but initializes the labels whether the neuron 
        is masked by an object"""

        identifier = 'MaskLabelController'
        name = 'RGB Masked'
        description = 'RGBs'

        class MaskProperties(bpy.types.PropertyGroup):
            maskObject = bpy.props.StringProperty(name = "Mask")
            insideMaskColor = bpy.props.FloatVectorProperty(name = "Spike color inside", default = (1.0, 0.0, 0.0, 1.0), subtype = 'COLOR', size = 4, min = 0.0, max = 1.0)
            outsideMaskColor = bpy.props.FloatVectorProperty(name = "Spike color outside", default = (0.0, 1.0, 0.0, 1.0), subtype = 'COLOR', size = 4, min = 0.0, max = 1.0)

        properties = MaskProperties

        def draw(self, layout, context):
            props = self.getProps(context)

            row = layout.row()
            row.prop_search(props, "maskObject", bpy.data, "objects")

            row = layout.row()
            row.prop(props, "insideMaskColor")

            row = layout.row()
            row.prop(props, "outsideMaskColor")

        def getInitialLabel(self, neuronGroupID, neuronID, neuronGroups):
        
            props = self.getProps(bpy.context)
            maskObject = bpy.data.objects[props.maskObject]
            insideMaskColor = props.insideMaskColor
            outsideMaskColor = props.outsideMaskColor
            neuron_group = neuronGroups[neuronGroupID]
            layer_name = neuron_group[0]
            particle_system_name = neuron_group[1]
            particle = bpy.data.objects[layer_name].particle_systems[particle_system_name].particles[neuronID]
            
            if mesh.checkPointInObject(maskObject, particle.location):
                return {"red": insideMaskColor[0], "green": insideMaskColor[1], "blue": insideMaskColor[2]}
            else:
                return {"red": outsideMaskColor[0], "green": outsideMaskColor[1], "blue": outsideMaskColor[2]}

