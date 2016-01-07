#Data structure documentation
##Connection file format
PAM supports two file formats to save your connections and connection results.

###JSON & numpy
When using the JSON & numpy file format, your connection is saved in a zip file. This zip file contains a JSON file for all general information about your model and the connections. This JSON file can also be saved separately to recreate your model without the connection results.
The zip file also contains several .npy files, which each represent the connectivity, the distances and the synapse position for a single connection. These are tagged as *_c.npy, *_d.npy, and *_s.npy, respectively. These files can be read by any python instance using numpy.

###Pickle
The old format for saving connections and connection results is the python pickle module. The file extension for this file is .pam. This file format can still be used for legacy reasons, and it is advised to use the JSON format to save your work.

##Spiking data
To create an animation from spiking data you need the following files, packed into a zip:
- spikes.csv for the spike timings
- A delay_x.csv for every connection in your model

The spikes.csv file should have the following structure for one entry:

    layerID;neuronID;fireTime

One entry represents one spike. The entries should be sorted by their fire time. `layerID` should be the ID of the neuron layer in PAM as they are sorted in `pam.model.NG_LIST`. `neuronID` is the ID of the particle in the particle system of the neuron. 
For example:

    0;23;0.5
    1;54;0.68
    0;16;1.25
    ...

The zip should also have multiple delay files, like `delay_0.csv`, `delay_1.csv`, etc. Each delay file is assigned to one connection in your model, with the index from `pam.model.CONNECTION_INDICES`. One delay file consists of a matrix of decimals, with a number of lines equal to the number of particles in the source layer, and a number of elements in each row equal to the number of particles in the target layer of the connection. An entry in this matrix represents the time a spike needs from the source neuron to the target neuron. For example, if a connection has a layer with 5 particles pointing on a layer with 7 particles, the delay file might look like this:

    7.58884644833;5.13975292641;5.87476052746;6.33150509481;6.45194502873;5.72497324407;5.4964494674
    6.3207523146;6.11684666374;6.99466879669;6.60425245161;6.32231329754;7.36413744607;6.49695692923
    9.1705901775;9.41129229533;10.1183363619;9.17586766987;9.10257470696;8.96025918747;11.168575196
    10.9990632826;12.4220308724;8.51003501021;10.8405596576;9.99337345445;10.3055001528;10.97282753263
    4.44513665318;4.57944386965;6.15004911657;5.09940519007;6.3374652856;4.52675398497;5.97133319662

In the end an example zip file with 3 connections would look like this:

    mySpikingData.zip
    |-- spikes.csv
    |-- delay_0.csv
    |-- delay_1.csv
    |-- delay_2.csv