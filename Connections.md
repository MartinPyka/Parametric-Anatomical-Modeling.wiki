# Setup for calculating connections

Here is a standard setup (taken from hippocampus.py) how to setup a mapping between a pre- and a post-synaptic layer.


```
#!python

import bpy

from pam import pam
from pam import model
from  pam import pam_vis
from pam.export import to_csv as export
from pam.kernel import gaussian as kernel

ca1 = bpy.data.objects['CA1_sp']
il_ca1 = bpy.data.objects['CA1_sp.002']
al_ca1 = bpy.data.objects['CA1_sp_axons_all']
sub = bpy.data.objects['Subiculum']

ca1_neurons = 'CA1_Pyramidal'
sub_neurons = 'Sub_Pyramidal'

n_ca1 = 390000
n_sub = 285000

s_ca1_sub = 1500

ca1_params = [0.08, 0.08, 0.0, 0.0]
sub_params_dendrites = [0.2, 0.2, 0.0, 0.0]

pam_vis.visualizeClean()
pam.initialize3D()

id_ca1_sub = pam.addConnection(
    [ca1, ca1_i1, al_ca1, sub],                           # layers involved in the connection
    ca1_neurons, sub_neurons,                             # neuronsets involved
    2,                                                    # synaptic layer
    [pam.MAP_top, pam.MAP_top, pam.MAP_normal],           # connection mapping
    [pam.DIS_euclid, pam.DIS_euclid, pam.DIS_euclidUV],   # distance calculation
    kernel.gauss,                                         # kernel function plus parameters for pre-neurons
    ca1_params,
    kernel.gauss,                                         # kernel function plus parameters for post-neurons
    sub_params_dendrites,
    s_ca1_sub                                             # neuron to post-synaptic neurons
    )

pam.computeAllConnections()
pam.printConnections()

export.export_connections(EXPORT_PATH + 'data.zip')

```

# pam.addConnections()

This function requires the following arguments

## List of layers

Example: [Pre-Neuron-Layer, Inter Layer 1, Synaptic Layer, Inter Layer 2, Post-Neuron-Layer]

## Name of the neuron sets for the pre- and post-synaptic layer

This corresponds to the name of the particle systems used in Blender, e.g. ['CA3_Pyramidal', 'CA1_Pyramidal']

## Index of the synaptic layer

The index indicates which layer in the layer list is the synaptic layer in which uv-distances are calculated, e.g. : 2  (=> which corresponds to the synaptic layer in the list)

## List of mapping strategies between layers

This list has n-1 items, if n is the length of the layer-list, indicating the mapping strategies to convert a 3d-point from one layer to the next one.

## List of distance calculation strategies

List of numbers, encoding the strategy to be used in oder to determine the distance between two 3d-points

## Connectivity kernel for pre- and post-synaptic layer

Connectivity function and parameters for this function

## Number of synapses

Number of pre-synaptic neurons for each post-synaptic neuron


# Computation of connections

In a two-stage procedure the connections between pre- and post-synaptic neurons are computed. In general, the connections between pre- and post-synaptic neurons are computed only on the synaptic layer.

![conn_comp01.png](https://bitbucket.org/repo/EaAEne/images/3421415594-conn_comp01.png)

### Preprocessing

The synaptic layer is devided into a grid-like cells to increase computation speed. Each cell has an empty-list.

For each post-synaptic neuron, the corresponding position on the synaptic layer is determined. Using the connectivity kernel (in this example, a gaussian function), it is checked in which cells each post-synaptic neuron can potentially have synapses.

![conn_comp02.png](https://bitbucket.org/repo/EaAEne/images/3738428073-conn_comp02.png)

In all cells, that could have synapses of the post-synaptic neuron, the post-synaptic neuron is added to their corresponding lists

![conn_comp03.png](https://bitbucket.org/repo/EaAEne/images/3824734802-conn_comp03.png)

### Computation of connectivity

Each pre-synaptic neuron is projected on the synaptic layer.

![conn_comp04.png](https://bitbucket.org/repo/EaAEne/images/3233128905-conn_comp04.png)

Using the connectivity kernel, cells around the neuron-location on the synaptic layer are selected (with appropriate probabilities) and one of the neurons in the cell-list is selected for building a synapse with the presynaptic neuron.

![conn_comp05.png](https://bitbucket.org/repo/EaAEne/images/158606692-conn_comp05.png)
