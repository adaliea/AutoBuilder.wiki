**Before you start it is recommended that you read: [How this project works](How-this-project-works)**

Now that you've done that lets get started!

# Prerequisites
1. You have a drive class and can make an autonomous using the WPI trajectory generator. (If you cannot do this there are many tutorials online that you can follow)

2. You are using Java

3. Your robot coordinate system is as follows: (Technically it is possible to edit the (0,0) position by adjusting the position that the field image is rendered. You would need to adjust [this](Set-up-the-GUI#origin-x--y) config value)

`Your alliance` and `Opposing alliance` also doesn't have to refer to "your alliance" and "opposing alliance" and could instead refer to "Blue alliance"/"Red Alliance." In symmetrical fields (like the one below) it's easier to design all your autos for one side and simply duplicate them to have a different autos for both sides and simply make small adjustments to account for errors on the field. In this case the blue side in the GUI would instead represent `Your alliance` and the red side would represent the `Opposing alliance`. On non-symmetrical fields using this this shortcut isn't possible and the red side of the GUI would represent the `Red alliance` and the blue side the `Blue Aliance`. 

![image](https://user-images.githubusercontent.com/59785640/168135087-80ae66f5-5234-4ef0-9570-84a91a3ab5b7.png)


# Installing the library for your robot code

1. Begin by adding the maven repository into your `build.gradle`
```java
repositories {
    ...
    maven {
        url "https://maven.dacubeking.com/releases/"
    }
}
```

2. Add the dependency to the robot side
```java
dependencies {
    ...
    implementation "com.dacubeking:autobuilder-robot:VERSION"
}
```
You will need to replace `VERSION` with the latest version of the robot side of the autobuilder. You can find the latest version by going [here](https://maven.dacubeking.com/#/releases/com/dacubeking/autobuilder-robot) and finding the latest version (Default sort method is oldest to newest!)

Note: You will have other dependencies already. Do not remove them! 

# Integrate the library into your robot code


## Call the init fuction 
Call the initialize method in `robotInit` inside your `Robot.java`. You should probably make it the last call in your robotInit function. Your IDE should help you fill out everything. 


Here is an example of what we have in our code:
```java
Drive drive = Drive.getInstance();
RobotTracker robotTracker = RobotTracker.getInstance();
AutonomousContainer.getInstance().initialize(
        true, //isHolonomic - Is the robot using a holonomic drivetrain? (ex: swerve or mecanum)
        new CommandTranslator(
                drive::setAutoPath, //The consumer to call to set the new trajectory
                drive::stopMovement, //The runnable to call to stop the robot from moving
                drive::setAutoRotation, //The consumer to call to set the autonomous rotation (can be null is the robot is not holonomic)
                drive::isFinished, //The boolean supplier to call to check if the trajectory is done. This lambada should return false until the path has been fully (and is within error of the final position/rotation) driven.
                drive::getAutoElapsedTime, //The double supplier to call to get the elapsed time of the trajectory. This lambada must return 0.0 immediately after a new trajectory is set and should return the elapsed time of the current trajectory that is being driven.
                robotTracker::resetPosition, //The consumer to call to set the initial pose of the robot at the start of autonomous
                false //Whether to run the commands on the main thread. If this is true, the commands will be run on the main thread. If this is false, the commands will be run on the autonomous thread. If you are unsure, it is safer to leave this as true. If you've designed your robot code to be thread safe, you can set this to false. It will allow the methods you call to be blocking which can simplify some code.
        ), 
        false, //crashOnError – Should the robot crash on error? If this is enabled, and an auto fails to load, the robot will crash. If this is disabled, the robot will skip the invalid auto and continue to the next one.
        this //timedRobot – The timed robot (should be able to just use the 'this' keyword) to use to create the period function for the autos. This can be null if you're running autos asynchronously.
);
```

## The `@AutoBuilderAccessible` Annotation
The code is able to execute static methods and all methods inside singleton classes without any extra configuration. If you need to call methods using an instance in a non-singleton class do the following:

1. Annotate a field or method that returns the instance with `@AutoBuilderAccessible`

2. Pass an instance of the class that contains that annotation at the end of your your [`initialize(...)`](Integrating-this-project-into-your-robot-code#call-the-init-fuction) method

#### Example:

We have a RobotContainer class that contains many commands that we would like to call. We begin by annotating the fields that contain instances that we would like the auto to have access to.

**RobotContainer.java**
```java
public class RobotContainer {
  // The robot's subsystems and commands are defined here...
  private final ExampleSubsystem m_exampleSubsystem = new ExampleSubsystem();

  @AutoBuilderAccessible
  private final ExampleCommand m_autoCommand = new ExampleCommand(m_exampleSubsystem);

  @AutoBuilderAccessible
  private final ExampleCommand2 command2 = new ExampleCommand(m_exampleSubsystem);

  @AutoBuilderAccessible
  private final ExampleCommand3 command3 = new ExampleCommand(m_exampleSubsystem);

  ... // The reset of the class is omitted. 

}
```

We then need to add an instance of RobotContainer to our init fuction.

```java
  @Override
  public void robotInit() {
    // Instantiate our RobotContainer.  This will perform all our button bindings, and put our
    // autonomous chooser on the dashboard.
    m_robotContainer = new RobotContainer();

    AutonomousContainer.getInstance().initialize(
            true,
            new CommandTranslator(
                    //Temporary lambdas that would result in nothing happening
                    trajectory -> {},
                    () -> {},
                    (rotation2d) -> {},
                    () -> false,
                    () -> 10,
                    (pose2d) -> {},
                    true
            ),
            false,
            this,
            m_robotContainer // You can add as many instances as you want here (Object...)
    );
  }
```

#### Example 2:
We have a subsystem that has a method that creates a command and returns it. ([Like this example intake subsystem](https://github.com/wpilibsuite/allwpilib/blob/main/wpilibjExamples/src/main/java/edu/wpi/first/wpilibj/examples/rapidreactcommandbot/subsystems/Intake.java))

To use this Command, we'll first need to save it to a field where the AutoBuilder can see it. We'll make a field in our `RobotContainer` class and set it's value to the return of the method that creates the Command. Once we have the field with its value set to the Command we want, we can annotate it with the `@AutoBuilderAccessible` annotation. Once you've annotated the field the AutoBuilder will automatically grab the Command and you'll be able to use  it in your Autonomouses.

```java
  private final Intake m_intake = new Intake();

  @AutoBuilderAccessible
  CommandBase intakeCommand = m_intake.intakeCommand(); // This command is implicitly aliased as the field name, "intakeCommand"
```

Since these anonymous commands don't have a class name, they are automatically aliased with the name of the field you annotated (in this case, the Command is aliased as `intakeCommand`). You can manually set an alias by specifying a value for `alias`.

*Note:* Implicit aliasing only occurs for anonymous classes. Other classes will not be automatically aliased and must be called with their class name (unless manually aliased).

```java
  private final Intake m_intake = new Intake();

  @AutoBuilderAccessible(alias = "OpenIntake")
  CommandBase intakeCommand = m_intake.intakeCommand(); // This command is aliased with the name OpenIntake

  @AutoBuilderAccessible(alias = "example")
  Command exampleCommand = new ExampleCommand(); // This command is aliased with the name "example"
```

Once you alias a command, you must call it with the alias. The original name will no longer work.

*Important:* Aliases may only contain letters, numbers, and underscores.


### The `@RequireWait` annotation
Normally commands that you call from the AutoBuilder are run asynchronously from the auto by the command scheduler. For most things (triggering pneumatics, turning motors on/off), this is fine and actually preferable. 

For certain commands (like a shoot command), you may want to require that the auto waits for the command to finish executing before continuing. To do this, annotate either the field that contains the instance the AutoBuilder will use for that command or the command class with the `@RequireWait` annotation.

```java
  @AutoBuilderAccessible
  @RequireWait
  CommandBase intakeCommand = m_intake.intakeCommand();
  
  @AutoBuilderAccessible
  @RequireWait
  Command exampleCommand = new ExampleCommand();
```

```java
@RequireWait
public class ExampleCommand extends CommandBase {
    /** Creates a new ExampleCommand. */
    public ExampleCommand() {
        // Use addRequirements() here to declare subsystem dependencies.
    }
...
```
## Running autos
After we need initialize all the autos, we need put all our auto choices on a dashboard of some kind. Luckily for us there's a convenient method that returns all the loaded autos (`AutonomousContainer#getAutonomousNames()`).

The following code will allow you to quickly add an auto selector to your smart dashboard or shuffleboard.
 
**Robot.java**
```java
public class Robot extends TimedRobot {
    private final SendableChooser<String> autoChooser = new SendableChooser<>();
    private final SendableChooser<String> sideChooser = new SendableChooser<>();

    @Override
    public void robotInit() {
        ...
        // Get the names of all the autos and then add them to a chooser
        AutonomousContainer.getInstance().getAutonomousNames().forEach(name -> autoChooser.addOption(name, name));

        //Ensure the second String is the name of the folder where your sided autos are located
        sideChooser.setDefaultOption("Blue", "blue"); 
        sideChooser.addOption("Red", "red");

        SmartDashboard.putData("Auto choices", autoChooser);
        SmartDashboard.putData("Red or Blue", sideChooser);    
    }

    @Override
    public void autonomousInit() {
        ...
        //Run the autos
        String autoName = autoChooser.getSelected();
        if (autoName == null) {
            autoName = "1ball"; // Default auto if none is selected
        }
        // If it can't find a sided auto it will try to find a non-sided auto
        AutonomousContainer.getInstance().runAutonomous(autoName, sideChooser.getSelected(), true); // The last boolean is about allowing network autos to run, keep this set to true unless you have a reason to disable them.
    }
}
```

If your solution requires it, you can use `AutotonomousContatiner#getAbsoluteAutonomousPaths()` to get a set of file paths of the loaded autos.


## Serialize your code for the Script Blocks

For the Script Blocks to work, the GUI needs to know some information about your robot code. To do this we run a method on simulation init to save data about the robot code in a way so that the autobuilder GUI can access that information.


In your **Robot.java** class add the following:
```java
    @Override
    public void simulationInit() {
        ClassInformationSender.updateReflectionInformation("frc");
    }
```

You will need to replace `frc` with the root package of your project. This is normally the name of the directory inside `src/main/java`. (It's possible that your root package _is_ `frc`)

![image](https://user-images.githubusercontent.com/59785640/169633122-508071a2-963c-4a08-84fe-d88f44fee24f.png)

### Once you've done this, simulate the robot code to make generate the data needed for the gui. 

You will also need to re-run this every time you change the method signature (method name/args) of a function you would like to call from your autos. You _don't_ need to rerun this if you only change the implementation of the method!

#### In VS Code

Press `Crtl` + `Shift` + `P` and type `WPILib: Simulate Robot Code`

When you see this menu press OK (the selected boxes don't matter)

![image](https://user-images.githubusercontent.com/59785640/170161923-24278726-cc43-4c72-ae1d-50e90f3ccd8e.png)



#### In InteliJ Idea

In the Gradle run configurations find the `simulateJava` task and double click it to run it.

![image](https://user-images.githubusercontent.com/59785640/170162500-ceed1697-c0a7-44b3-94ba-6d293ea03b51.png)


### Verify that the data has been created

Once you see a message similar to the highlighted one in your console you know that your robot code data has been successfully generated!

![Found 63 classes with 0 defined instances found.](https://user-images.githubusercontent.com/59785640/170180477-674b2826-31c0-4f7a-af71-590289c23d70.png)

You can also check you [AutoBuilder folder](Set-up-the-GUI#lauch-the-app-and-find-your-config) and confirm that the `RobotCodeData.json` file exists

![image](https://user-images.githubusercontent.com/59785640/170163298-a09a8020-dc70-4348-8382-1f9064c79714.png)


-------
And that's all you need to do to on your robot to run auto using the GUI! If you want to show your robot's position in the GUI, you can continue below to see how to do that.

### Send your robot position to the GUI
To send your robot's position to the GUI you need to call the static method `RobotPositionSender.addRobotPosition(RobotState)`. RobotState represents the state of your robot at a specified time interval.

Each state also has a name, so you display multiple poses at the same time on the GUI. The state named `Robot Position` is the one that is graphed on the GUI. The additional states and their positions are shown while the robot is driving around and while you hover over the driven path with your mouse. Additionally, the code will only send an updated list of RobotStates once you call `RobotPositionSender.addRobotPosition(RobotState)` with a robot state with the name `Robot Position`. 

Heres a video showing how the path is plotted in the GUI: https://drive.google.com/file/d/1gI_tCxqWerumSZlnWFCpZYQBi6zArBWC/view

**Example Usage:**
In the periodic function of your robot tracker, you can call `RobotPositionSender.addRobotPosition(...)` with the current robot state
```java
            RobotPositionSender.addRobotPosition(new RobotState(
                    getLastEstimatedPoseMeters(), //The position that is graphed on the GUI
                    getLastChassisSpeeds().vxMetersPerSecond, // Only shown as you hover over the path
                    getLastChassisSpeeds().vyMetersPerSecond, // Only shown as you hover over the path
                    getLastChassisSpeeds().omegaRadiansPerSecond, // Only shown as you hover over the path
                    currentOdometryTime)); //The time isn't actually used when graphing the robot position. The GUI expects all positions to be sent in sequential order. (ie you can't send a time from 1.9s after you've sent a time from 2.0s) This value is only used when you hover over a path to see the details at that point.
```

Keep in mind that all `RobotState` constructors without a name field assume that you want to use the default name of `Robot Position`. 

In this next part we're adding a RobotState that is based off our vision data. We'll call the constructor of `RobotState` that doesn't have the velocity parameters since our vision doesn't give us that information. (Note: Internally it just calls the constructor from earlier with the velocity values set to 0)
```java
            RobotPositionSender.addRobotPosition(new RobotState(
                    visionPose.getX(),
                    visionPose.getY(),
                    visionPose.getRotation().getRadians(),
                    getLimelightTime(),
                    "Vision Pose" //Adding a name here means that this pose won't be plotted. The pose will still be visible when you hover the plotted 'Robot Position' path and when the robot is driving around.
            ));
```




