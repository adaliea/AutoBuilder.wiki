**Before you start it is recommended that you read: [How this project works](https://github.com/FRC3476/AutoBuilder/wiki/How-this-project-works)**

Now that you've done that lets get started!

# Prerequisites
1. There are infinitely many ways to implement the robot side of this project, so we'll assume a few things to make these instructions simpler.    

    a. You have a drive class and can make an autonomous using the WPI trajectory generator. (If you cannot do this there are many tutorials online that you can follow)

    b. You are using Java


## Installing the library for you robot code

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

## Integrate the library into your robot code


### Call the init fuction 
Call the initialize method in `robotInit` inside your `Robot.java`. You should probably make it the last call in your robotInit function. Your IDE should help you fill out everything. 


Here is an example of what we have in our code:
```java
Drive drive = Drive.getInstance();
RobotTracker robotTracker = RobotTracker.getInstance();
AutonomousContainer.getInstance().initialize(
        true, //isHolomoinc - Is the robot using a holonomic drivetrain? (ex: swerve or mecanum)
        new CommandTranslator(
                drive::setAutoPath, //The consumer to call to set the new trajectory
                drive::stopMovement, //The runnable to call to stop the robot from moving
                drive::setAutoRotation, //The consumer to call to set the autonomous rotation (can be null is the robot is not holonomic)
                drive::isFinished, //The boolean supplier to call to check if the trajectory is done. This lambada should return false until the path has been fully (and is within error of the final position/rotation) driven.
                drive::getAutoElapsedTime, //The double supplier to call to get the elapsed time of the trajectory. This lambada must return 0.0 immediately after a new trajectory is set and should return the elapsed time of the current trajectory that is being driven.
                robotTracker::resetPosition, //The consumer to call to set the initial pose of the robot at the start of autonomous
                false //Whether to run the commands on the main thread. If this is ture, the commands will be run on the main thread. If this is false, the commands will be run on the autonomous thread. If you are unsure, it is safer to leave this as true. If you've designed your robot code to be thread safe, you can set this to false. It will allow the methods you call to be blocking which can simplify some code.
        ), 
        false, //crashOnError – Should the robot crash on error? If this is enabled, and an auto fails to load, the robot will crash. If this is disabled, the robot will skip the invalid auto and continue to the next one.
        null //timedRobot – The timed robot (should be able to just use the 'this' keyword) to use to create the period function for the autos. This can be null if you're running autos asynchronously.
);
```

### Send your robot's pose to the gui
Inside your `robotPeriodic` function or any other periodic loop/thread you can call `AutonomousContainer.getInstance().TO_BE_IMPLEMENTED` to send your robot's current pose to the GUI.

### The `@AutoBuilderAccessible` Annotation
The code is able to execute static methods and all methods inside singleton classes without any extra configuration. If you need call methods using an instance in a non-singleton class do the following:

1. Annotate a field or method that returns the instance with `@AutoBuilderAccessible`

2. Pass an instance of the class that contains that annotation inside your init method

Example:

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
            m_robotContainer // You can add as many instances as you would like here (Object...)
    );
  }
```

### Running autos
After we need initialize all the autos, we need put all our auto choices on a dashboard of some kind. Luckily for us there's a convenient method that returns all the loaded autos.

The following code will allow you to quickly add an auto selector to your smart dashboard or shuffleboard.
 
**Robot.java**
```java
public class Robot extends TimedRobot {
    private final SendableChooser<String> autoChooser = new SendableChooser<>();
    private final SendableChooser<String> sideChooser = new SendableChooser<>();

    @Override
    public void robotInit() {
        ...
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
        AutonomousContainer.getInstance().runAutonomous(autoName, sideChooser.getSelected(), true);
    }
}
```

If your solution requires it, you can use `AutotonomousContatiner#getAbsoluteAutonomousPaths()` to get a set of paths of the loaded autos.



