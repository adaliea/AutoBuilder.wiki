# Goals
## It needs to be fast on the robot
Using this app to make your autos shouldn't put you at a disadvantage. 
Everything that runs with the auto needs to be fast. 
If something needs time to process it should be frontloaded to robot boot.

## It needs to be nice to use
A clunky interface that takes hours to learn is not acceptable. 
Ideally anyone should be able to open the GUI and intuitively understand what is happening without having to read a manual. 

## Easy to iterate with
It needs to be easy to create and test changes.
Small changes should take seconds -- not minutes to complete. 

# How we're storing & running everything
All the data that this app uses is stored in json. (See [Set up the GUI](https://github.com/FRC3476/AutoBuilder/wiki/Set-up-the-GUI) to find where your files are stored)

When uploading autos to the robot we simply serialize the json and upload to the robot as a String. The robot that deserializes the string and saves the auto to be run next. 

To save auto to be run without the GUI is a bit more complex, but is still simple. 
You just need to copy the json that the GUI generates* into the deploy folder and set up a class that points to that json file. 
See more details [here](https://github.com/FRC3476/AutoBuilder/wiki/Set-up-the-GUI). 
That class can then be run on the robot like any other auto. 
The auto can then be added to the SmartDashboard or any other solution that you use.

The json file that is saved is also used to recreate the GUI state once it is reopened. Note for the Trajectory Autonomous Step, both the Trajectory States and point list are saved. The GUI will completely ignore the Trajectory States. The trajectory states are only used on the robot side to determine what path the robot drives.

This means that you **cannot** change the robot constraints on the robot side as it will not have any effect on the pre-determined trajectory that is saved on the file. If you want to edit those settings you must do so in the config of this app.

*~~Remember the GUI only writes to the disk once it is closed!~~ Newer versions feature autosave!

# How the GUI works
The GUI is a [LibGDX](https://libgdx.com/) project. LibGDX is a game development library which is perfect for our use case. It gives us the flexibility to be able to do basically everything we want, without being too hard to use.

If you want to learn more about libGDX you can do so [here](https://github.com/libgdx/libgdx/wiki).
