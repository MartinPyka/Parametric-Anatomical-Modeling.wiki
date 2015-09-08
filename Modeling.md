Here is a list of useful functions that are implemented in PAM to make the modeling of neural networks a bit easier.

# Deform mesh via UV #

Before this function can be executed, it is necessary to select two meshes. This function maps the vertices of the first mesh on the surface of the second mesh. Each vertex is translated into UV-coordinates of the first mesh and those UV-coordinates are translated back into 3d-coordinates of the second mesh.

This function is useful, when a complex 3d-shape should be deformed into another form. The idea is to create the second form from scratch and to use it as template to transform the original mesh into the target form with this function.