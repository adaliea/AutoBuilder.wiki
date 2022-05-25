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

From right to left, top to bottom, each point has 5 boxes (Note: The rotation box is linked to the direction of the control vector in non-holonomic mode): X Position Meters, Y Position Meters, Rotation (degrees), X Control Point, Y Control Point.


_It wasn't actually necessary to manually set all those values. 99% of the time just eyeballing should fine. I mainly went over all of this to explain everything._

# Create your first script

_[Ensure you've generated the data the AutoBuilder GUI needs before proceeding](https://github.com/FRC3476/AutoBuilder/wiki/Integrating-this-project-into-your-robot-code#serialize-your-code-for-the-script-blocks)_

We've now made our robot move from its starting position and to where it can pick up the next ball. We still need to tell the robot to open the intake, run the intake/hopper, and shoot the balls.

To add a Script Block press 
![image](https://user-images.githubusercontent.com/59785640/170164890-bdd9fb99-53dc-43ac-a523-8c0f7c000092.png).

We want this script block to execute before the path runs so, we'll drag it (click and hold the colored header) and move it above the path. If the block becomes closed, you can click the colored header again to reopen it.

In our code we have an `Intake` subsytem and a `Hopper` subsystem that both need to be turned on in order for the intake to properly work.

Our intake subsystem's name is `Intake` so we'll call `Intake.<method to set intake sol state> <arg>`. In our code this ends up being `Intake.setIntakeSolState OPEN` with `setIntakeSolState` being the method being called and `OPEN` being an enum that is taken as a method parameter.

After its all typed out it looks like this

![image](https://user-images.githubusercontent.com/59785640/170165820-0ddaf606-4ad5-4f9b-af98-fb85a360f584.png)

If we hover over the text we can also see some additional information about the method being executed
![image](https://user-images.githubusercontent.com/59785640/170165995-e05ef39a-89fb-4f78-a20d-6225b04a5e8d.png)

![image](https://user-images.githubusercontent.com/59785640/170166014-cf1ad96e-c28f-42d0-b9ee-27a637dd162e.png)

![image](https://user-images.githubusercontent.com/59785640/170166039-0e06b727-2800-4aa6-8413-a4f19e30268a.png)


Here's the corresponding code in `Intake.java` that's being run

```java
    public enum IntakeSolState {
        OPEN, CLOSE
    }

    public synchronized void setIntakeSolState(IntakeSolState intakeSolState) {
        SmartDashboard.putString("Intake State", intakeSolState.toString());
        switch (intakeSolState) {
            case OPEN:
                if (Timer.getFPGATimestamp() + Constants.INTAKE_OPEN_TIME < allowIntakeRunTime) {
                    allowIntakeRunTime = Timer.getFPGATimestamp() + Constants.INTAKE_OPEN_TIME;
                }
                intakeSol.set(true);
                break;
            case CLOSE:
                intakeSol.set(false);
                allowIntakeRunTime = Double.MAX_VALUE;
        }
    }
```

We also need to turn on the turn on the Intake and Hopper. After doing this our Script Block ends up looking like this

![image](https://user-images.githubusercontent.com/59785640/170171392-95ab4cc8-cb43-4510-afcd-3e507a069171.png)

_Please excuse our naming conventions (or lack thereof)_


# TODO: Finish