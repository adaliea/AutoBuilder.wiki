# Creating your auto

In the bottom right corner, you should see a folder icon. _Right Click_ it to create a new auto. When you see the save dialog popup, select where you want to save your auto. 
![image](https://user-images.githubusercontent.com/59785640/168648221-c8be4698-d4e0-43ea-a259-0e0f27914e76.png)

## Recommended folder structure

You should save your autos directly inside the `deploy/autos` folder of you source code, so your autos are automatically deployed when you code is.

For autos that are different depending on your alliance (blue or red), you will want to place them inside a `red`/`blue` subfolder (ex: `deploy/autos/blue` `deploy/autos/red`.) The autos in both folders should have the same name so [they work with the auto chooser](https://github.com/FRC3476/AutoBuilder/wiki/Integrating-this-project-into-your-robot-code#running-autos). For autos that stay the same (regardless of alliance) you can place them in the root `autos` folder (ex: `deploy/autos`.) (This should mainly be reserved for short autos that aren't likely to be affected by slight errors on the field.)

Here's an example of our directory structure:

![image](https://user-images.githubusercontent.com/59785640/168677346-0710499d-6936-44ae-8aa8-9d61e2e92489.png)

# Create your first path
1. Click the plus button to add a new path. 
You can drag the endpoints of the path around wherever you like on the field.
The blue control point represents the rotation of your robot. (The white section of the robot bounding box represents the front of your robot.) (Only visible when holonomic mode is enabled.)
The green control point represents the 



# TODO: Finish