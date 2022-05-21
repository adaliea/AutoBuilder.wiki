# Creating your auto

In the bottom right corner, you should see a folder icon. _Right Click_ it to create a new auto. When you see the save dialog popup, select where you want to save your auto. 
![image](https://user-images.githubusercontent.com/59785640/168648221-c8be4698-d4e0-43ea-a259-0e0f27914e76.png)

## Recommended folder structure

You should save your autos directly inside the `deploy/autos` folder of you source code, so your autos are automatically deployed when you code is.

For autos that are different depending on your alliance (blue or red), you will want to place them inside a `red`/`blue` subfolder (ex: `deploy/autos/blue` `deploy/autos/red`.) The autos in both folders should have the same name so [they work with the auto chooser](https://github.com/FRC3476/AutoBuilder/wiki/Integrating-this-project-into-your-robot-code#running-autos). For autos that stay the same (regardless of alliance) you can place them in the root `autos` folder (ex: `deploy/autos`.) (This should mainly be reserved for short autos that aren't likely to be affected by slight errors on the field.)

Here's an example of our directory structure:

![image](https://user-images.githubusercontent.com/59785640/168677346-0710499d-6936-44ae-8aa8-9d61e2e92489.png)

We also recommend that you save your autos in a VCS directory and commit changes to it like you commit changes to your code.

# The Auto
We'll be creating an auto similar to the 5-ball auto that we ran at our competitions which can be seen [here](https://youtu.be/nkH3cWh3aaQ?t=28)

# Create your first path
Click the plus button to add a new path. 

You can drag the endpoints of the path around wherever you like on the field.
The blue control point represents the rotation of your robot. (The white section of the robot bounding box represents the front of your robot.)
The green control point represents the control vector of the path.

Note: On non-holonomic projects you will notice that the blue control point doesn't exist as the heading is based on the direction that the robot is moving. 

Another Note (Holonomic robots only): The rotation at each point doesn't represent the rotation at that point of the path. Instead, it represents the _target_ rotation at that point. This means that the robot will only beginning to turn to that point once it crosses that point; it will not start turning to that point before that point.

**Important Note:** The first position and rotation of an autonomous represents the initial pose of your robot at the beginning of your autonomous period.

Let's begin by creating a path that looks similar to this

![image](https://user-images.githubusercontent.com/59785640/169633251-9376df20-1710-47d4-9f8b-92faf85a20d1.png)

Instead of trying to get the control vector to be perfectly straight (handle with the green dot) we can manually set its direction by setting the X component of the control vector to 0. 

![image](https://user-images.githubusercontent.com/59785640/169633407-594570d3-10f3-4388-9f44-dd17416fd542.png)

_Pro Tip:_ You can hover over any unlabeled textbox to view what kind of values go into it.

**When manually editing the values it's possible to enter invalid numbers.** You'll mainly get this when you input massive numbers, when you input a vector that has a length of 0 or when you have control vectors that are in a straight line with the control vectors facing opposite directions. When this happens the path won't update when you move the points around and you will get a red notification stating that the gui `Could not parametrize a malformed spline`.

We can similarly add set the X position to be the same for both points to ensure that robot is traveling in a straight line

![image](https://user-images.githubusercontent.com/59785640/169634478-894c51d3-a452-480f-b2a5-b905fa2fb37d.png)


Every 2 rows represent one point on the path.

![image](https://user-images.githubusercontent.com/59785640/169635271-48b45ae6-55db-45f5-b810-ea59a830d0c0.png)

From right to left, top to bottom, each point has 5 boxes (the rotation box doesn't exist for non-holonomic drivebases): X Position Meters, Y Position Meters, Rotation (degrees), X Control Point, Y Control Point.




# TODO: Finish