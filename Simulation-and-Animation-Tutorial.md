#Simulation and Animation Tutorial

[Also available as a video tutorial](https://www.youtube.com/watch?v=WRv5sKv6ecM)

This tutorial will show you, how to install PAM and pam-utils, export a model, simulate it with NEST and then animating it in Blender. As an example, `technical.blend` will be used in this tutorial.

Prerequisities:
- Blender 3D (min. version 2.70)
- NEST (min. version 2.6)
- `technical.blend`, `technical.zip` (optional), `nest_simulation.py`

###Installing PAM
1. Download or clone the [git repository](https://github.com/MartinPyka/Parametric-Anatomical-Modeling) to your computer
2. Move the `pam`-folder inside the repository to `.config/blender/2.xx/scripts/addons/`, so that the `__init__.py` can be found in `.../addons/pam/__init__.py`
3. Launch Blender and open up the User Settings using `Ctrl+Alt+U`
4. Switch to the Addons tab and search for PAM
5. Tick the box on the right to activate the addon
6. Press `Save User Settings` to remember the addon

There should now be three more tabs on the left side of the 3d-view in Blender.

###Installing pam-utils
1. Download or clone the [git repository for PAM-Utils](https://github.com/MartinPyka/Pam-Utils) to your computer
2. Start a terminal and move to the PAM-Utils-directory
3. Execute `python setup.py install` (Might require `sudo`)

You can test the installation by starting a python 2 console and typing `import pamutils`

###Exporting the model data
1. Start Blender and load `technical.blend`
2. In the PAM-Modeling tab, press `Load` and load the `technical.pam`. Alternatively you can also compute the model yourself by pressing `Compute mapping` in the PAM-Mapping tab.
3. Press `Export CSV` to export the modeling data to a zip with csv-files. Save it as `technical.zip`.

###Simulate the model using NEST
1. Open up a terminal and navigate to the `nest_simulation.py` file. The `technical.zip` should be placed in the same folder.
2. Execute `python nest_simulation.py`
3. The model will be computed and a graph of the simulation will be shown at the end
4. The simulation will be saved as `spikes.zip`

###Animating in Blender
If you have closed Blender, you need to reload the model

1. In Blender, change to the PAM-Animation tab
2. Make sure that `Simulation Data` points to your generated `spikes.zip`
3. Scroll down and hit `Generate`

To see the colours, switch the Render Engine to `Blender Render` on the top of your screen. Press `Alt+A` to start the animation.