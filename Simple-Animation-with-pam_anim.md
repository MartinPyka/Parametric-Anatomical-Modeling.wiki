#Creating a Simple Animation
After you have exported the network simulation using Pam-Utils and NEST, you can create a basic animation by following these steps:

1. Load up your .blend file in Blender and load your model if you haven't already.
2. In the PAM-Animation tab on the left hand side of the 3d-view, point the simulation data to your zip file that has been exported by Pam-Utils.
2. Create an object for your spikes, for example a sphere or a cylinder, and give that object a meaningful name. Point the mesh in the 'Paths' section to that object.
3. Adjust the time frame to fit your animation. Start and end time are given in ms.
4. Set the colorization method to 'by simulation' to simulate the colors.
5. Click 'Generate' to generate the animation. This takes some time and blender is locked while generating. 

You can lower 'Show Percentage' or set 'Max Connections' to something other than 0 to generate only a part of the animation and increase performance.
