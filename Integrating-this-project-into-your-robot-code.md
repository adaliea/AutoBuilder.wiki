**Before you start it is recommended that you read: [How this project works](https://github.com/FRC3476/AutoBuilder/wiki/How-this-project-works)**

Now that you've done that lets get started!

# Prerequisites
1. There are infinitely many ways to implement the robot side of this project, so we'll assume a few things to make these instructions simpler.    
    a. You are using the `TimedRobot` template

    c. You have a drive class and can make an autonomous using the WPI trajectory generator. (If you cannot do this there are many tutorials online that you can follow)

    d. You are using Java (You can use c++, but you will not be able to use the scripting features that use reflection See: [Read me if you're trying to implement this in C++](https://github.com/FRC3476/AutoBuilder/wiki/Read-me-if-you're-trying-to-implement-this-in-C--))


# This is a bit out of data
## For now you can take a look at our implementation here:

Traditional (West Coast) Drivebase: https://github.com/FRC3476/FRC-2020/tree/2020-robot/src/main/java/frc/auton/guiauto

Swerve Drivebase: https://github.com/FRC3476/Swerve-Code/tree/main/src/main/java/frc/auton/guiauto

We recommend closing the respective repository and opening it in your IDE to more easily navigate around the code.

## Additonally you will still need to follow everything below: [https://github.com/FRC3476/AutoBuilder/wiki/Integrating-this-project-into-your-robot-code#local-autos](https://github.com/FRC3476/AutoBuilder/wiki/Integrating-this-project-into-your-robot-code#local-autos)

# Creating the deserializer and autonomous executor
1. Lets begin by creating a new package to keep everything in. I will be putting placing everything in `java/frc/robot/auton/guiauto/serialization` 
2. Now we'll need to create a couple classes. I'll give you the code for each Java file you need to create along with a short explanation on what it does.

### Serializer.java
```java
package frc.auton.guiauto.serialization;

import com.fasterxml.jackson.databind.ObjectMapper;
import com.fasterxml.jackson.databind.SerializationFeature;

import frc.auton.guiauto.serialization.Autonomous;

import java.io.File;
import java.io.IOException;

public class Serializer {
    static ObjectMapper objectMapper = new ObjectMapper();

    public static String serializeToString(Object obj) throws IOException {
        objectMapper.configure(SerializationFeature.INDENT_OUTPUT, false);
        return objectMapper.writeValueAsString(obj);
    }

    public static void serializeToFile(Object obj, File file) throws IOException {
        objectMapper.configure(SerializationFeature.INDENT_OUTPUT, false);
        objectMapper.writeValue(file, obj);
    }

    public static Autonomous deserializeAutoFromFile(File file) throws IOException {
        return objectMapper.readValue(file, Autonomous.class);
    }

    public static Object deserialize(String object, Class<?> serializableObject) throws IOException {
        return objectMapper.readValue(object, serializableObject);
    }

    public static Autonomous deserializeAuto(String object) throws IOException, ClassNotFoundException {
        return objectMapper.readValue(object, Autonomous.class);
    }

    public static Object deserializeFromFile(File file, Class<?> serializableObject) throws IOException {
        return objectMapper.readValue(file, serializableObject);
    }

}
```
This class will just gives us some easy static methods that we can use to deserialize & serialize Json into Java Objects.

### AbstarctAutonomousStep.java
```java
package frc.auton.guiauto.serialization;

import com.fasterxml.jackson.annotation.JsonCreator;
import com.fasterxml.jackson.annotation.JsonIgnoreProperties;
import com.fasterxml.jackson.annotation.JsonSubTypes;
import com.fasterxml.jackson.annotation.JsonSubTypes.Type;

import frc.auton.TemplateAuto;

import com.fasterxml.jackson.annotation.JsonTypeInfo;
@JsonTypeInfo(use = JsonTypeInfo.Id.NAME,
        include = JsonTypeInfo.As.PROPERTY,
        property = "type")
@JsonSubTypes({
        @Type(value = TrajectoryAutonomousStep.class, name = "trajectory"),
        @Type(value = ScriptAutonomousStep.class, name = "script"),
})
@JsonIgnoreProperties(ignoreUnknown = true)
public abstract class AbstractAutonomousStep{

    @JsonCreator
    protected AbstractAutonomousStep() {}
    
    //The method argument is not necessary. We use it to access methods in our superclass of our auto
    public abstract void execute(TemplateAuto templateAuto); 
    

}
```
This class is just a simple abstract class that represents a "step" in the autonomous.

### Autonomous.java
```java
package frc.auton.guiauto.serialization;

import java.util.List;

import com.fasterxml.jackson.annotation.JsonCreator;
import com.fasterxml.jackson.annotation.JsonIgnoreProperties;
import com.fasterxml.jackson.annotation.JsonProperty;


@JsonIgnoreProperties(ignoreUnknown = true)
public class Autonomous{
    private final List<AbstractAutonomousStep> autonomousSteps;

    @JsonCreator
    public Autonomous(@JsonProperty(required = true, value = "autonomousSteps") List<AbstractAutonomousStep> autonomousSteps){
        this.autonomousSteps = autonomousSteps;
    }

    @JsonProperty
    public List<AbstractAutonomousStep> getAutonomousSteps() {
        return autonomousSteps;
    }

    @Override
    public String toString() {
        return "Autonomous{" +
                "autonomousSteps=" + autonomousSteps +
                '}';
    }
}
```
This class just stores a list of all the autonomous steps to make it easier to serialize and deserialize. 

### Parser.java
```java
package frc.auton.guiauto.serialization;

import frc.auton.TemplateAuto;
import frc.utility.OrangeUtility;

public class Parser {
    //Again the TemplateAuto method argument is not necessary. We use it to access methods in our superclass of our auto
    public static boolean execute(String string, TemplateAuto context){
        String[] commands = string.split("\n"); //Start by splitting everything by lines (commands)
        for (String command : commands) {
            if(command.startsWith("#")) continue; //Ignore comments
            String[] parts = command.split(" "); //Split by spaces
            if(parts.length == 0) continue; //Ignore empty lines
            String method = parts[0]; //Get the method name
            String[] args = new String[parts.length - 1]; //Initialize the argument array
            System.arraycopy(parts, 1, args, 0, parts.length - 1);
            try {
                switch (method) {
                    case "print":
                        StringBuilder aggregate = new StringBuilder();
                        for (String arg : args) {
                            aggregate.append(arg).append(" ");
                        }
                        System.out.println(aggregate);
                        break;
                    case "sleep":
                        OrangeUtility.sleep(Long.parseLong(args[0]));
                        break;
                    //Add more cases for other robot functions
                    default:
                        return false; //Command does not exist
                }
            } catch (Exception e) {
                return false;
            }
        }
        return true;
    }
}
```
The Parser is what executes the script blocks and causes them to run code on the robot. You will need to customize the switch statement to call all the subsystems on your robot. The available methods should also match the methods that you have configured in GUI. (see [Set up the GUI](https://github.com/FRC3476/AutoBuilder/wiki/Set-up-the-GUI))

### ScriptAutonomousStep.java

```java
package frc.auton.guiauto.serialization;

import com.fasterxml.jackson.annotation.JsonCreator;
import com.fasterxml.jackson.annotation.JsonIgnoreProperties;
import com.fasterxml.jackson.annotation.JsonProperty;

import frc.auton.TemplateAuto;
import frc.auton.guiauto.serialization.Parser.Parser;


@JsonIgnoreProperties(ignoreUnknown = true)
public class ScriptAutonomousStep extends AbstractAutonomousStep {

    private final String script;

    @JsonCreator
    public ScriptAutonomousStep(@JsonProperty(required = true, value = "script") String script) {
        this.script = script;
    }

    @Override
    public String toString() {
        return "ScriptAutonomousStep{" + "script='" + script + '\'' + '}';
    }

    @JsonProperty
    public String getScript() {
        return script;
    }

    @Override
    //If you've removed this method argument elsewhere you will need to remove it here too
    public void execute(TemplateAuto templateAuto) {
        if(!templateAuto.isDead()){ //Check that our auto is still running
            if(!Parser.execute(this.getScript(), templateAuto)){
                //The script failed to execute; kill the auto
                templateAuto.killSwitch();
            }
        }
    }
}
```
This is the class that contains the script blocks that need to be executed. When this class is called it checks that the auto is still running and sends the command to the parser to be executed.

### TrajectoryAutonomousStep.java
```java
package frc.auton.guiauto.serialization;

import com.fasterxml.jackson.annotation.JsonCreator;
import com.fasterxml.jackson.annotation.JsonIgnoreProperties;
import com.fasterxml.jackson.annotation.JsonProperty;

import edu.wpi.first.wpilibj.trajectory.Trajectory;
import edu.wpi.first.wpilibj.trajectory.Trajectory.State;
import frc.auton.TemplateAuto;
import frc.subsystem.Drive;

import java.util.List;

@JsonIgnoreProperties(ignoreUnknown = true)
public class TrajectoryAutonomousStep extends AbstractAutonomousStep {
    private final List<State> states;

    @JsonCreator
    public TrajectoryAutonomousStep(@JsonProperty(required = true, value = "states")  List<Trajectory.State> m_states) {
        this.states = m_states;
    }

    public Trajectory getTrajectory(){
        return new Trajectory(states);
    }

    @Override
    public void execute(TemplateAuto templateAuto) {
        //This part of the code will likely need to be customized. This takes the trajectory (output TrajectoryGenerator.generateTrajectory())
        //and sends it to our drive class to be executed.
        //If this is not how your autonomous code work you can change the implementation to fit your needs.
        //You just need to ensure that this thread will be blocked until the path is finished being driven.
        if(!templateAuto.isDead()){ //Check that the auto is not dead
            Drive.getInstance().setAutoPath(getTrajectory()); //Send the auto to our drive class to be executed
            while(!Drive.getInstance().isFinished()) if(templateAuto.isDead()) return; //Wait till the auto is done (or exit early if it is killed)
        }
    }

    @Override
    public String toString() {
        return "TrajectoryAutonomousStep{" +
                "m_states=" + states +
                '}';
    }

    @JsonProperty("states")
    public List<Trajectory.State> getStates() {
        return states;
    }
}
```
This class takes the trajectory states that we have and executes them causing the robot to drive.

---
**IMPORTANT:** By now you've probably noticed the `templateAuto.isDead()` and the `templateAuto.killAuto()` we have all over our code. These methods tell tell us if we should continue executing our code. If `templateAuto.isDead()` is `true` it means that we should stop executing our auto and exit. This allows our robot to stop the auto on demand. If we did not have this the autonomous could continue to execute after the robot was disabled (no motors will run, but the auto will still be running) or after the robot moves from autonomous to teleop. (the `isDead()` and the `killAuto()` methods are just reading and setting booleans)

If you do not currently have a way to currently implement a similar system in your code you can always have a boolean in your Robot.java named `autoIsDead` and poll that instead of calling `templateAuto.isDead()`. And instead of `templateAuto.killAuto()` you can just set that field to true. At the beginning of `autonomousInit()` you will need to set this variable to `false` and you **must** set this variable to `true` in `disabledInit()` and `teleopInit()`.

# Creating the actual Autonomous classes
1. The following classes will be one package back and will be in `java/frc/robot/auton/guiauto`.
2. We'll start by creating a runnable abstract class that will take in the json String/File. When we call run on this class it should start executing the autonomous.

### AbstractGuiAuto.java
```java
package frc.auton.guiauto;

import java.io.File;
import java.io.IOException;

import edu.wpi.first.wpilibj.DriverStation;
import edu.wpi.first.wpilibj.Timer;
import edu.wpi.first.wpilibj.geometry.Pose2d;
import edu.wpi.first.wpilibj.trajectory.Trajectory;
import frc.auton.TemplateAuto;
import frc.auton.guiauto.serialization.AbstractAutonomousStep;
import frc.auton.guiauto.serialization.Autonomous;
import frc.auton.guiauto.serialization.TrajectoryAutonomousStep;
import frc.subsystem.RobotTracker;
import frc.utility.json.Serializer;
import frc.utility.math.Rotation2D;
import frc.utility.math.Translation2D;
//If your autos don't have a superclass that they extend you can replace TemplateAuto with Runnable
public abstract class AbstractGuiAuto extends TemplateAuto {

    private  Autonomous autonmous;
    Pose2d initalPose;

    /**
     * Ensure you are creating the objects for your auto on robot init. The roborio will take multiple seconds to initalize the auto.
     * @param autonmousFile File location of the auto
     */
    public AbstractGuiAuto(File autonmousFile) {
        try {
            autonmous = (Autonomous) Serializer.deserializeFromFile(autonmousFile, Autonomous.class);
        } catch (IOException e) {
            DriverStation.reportError("Failed to deserialize auto", e.getStackTrace());
        }
        init();
    }
    
    /**
     * Ensure you are creating the objects for your auto before you run them. The roborio will take multiple seconds to initalize the auto.
     * @param autonomousJson String of the autonomous
     */
    public AbstractGuiAuto(String autonomousJson) {
        try {
            autonmous = (Autonomous) Serializer.deserialize(autonomousJson, Autonomous.class);
        } catch (IOException e) {
            DriverStation.reportError("Failed to deserialize auto", e.getStackTrace());
        }
        init();
    }

    private void init(){
        //Find and save the inital pose
        for(AbstractAutonomousStep autonomousStep : autonmous.getAutonomousSteps()){
            if(autonomousStep instanceof TrajectoryAutonomousStep){
                TrajectoryAutonomousStep trajectoryAutonomousStep = (TrajectoryAutonomousStep) autonomousStep;
                Trajectory.State intialState = trajectoryAutonomousStep.getStates().get(0);
                initalPose = intialState.poseMeters;
                break;
            }
        }
    }

    @Override
    public void run() {
        System.out.println("Started Running: " + Timer.getFPGATimestamp());
        //Set our intial pose in our robot tracker
        RobotTracker.getInstance().setInitialRotation(Rotation2D.fromWPIRotation2d(initalPose.getRotation()));
        RobotTracker.getInstance().setInitialTranslation(Translation2D.fromWPITranslation2d(initalPose.getTranslation()));

        //Loop though all the steps and execute them
        for(AbstractAutonomousStep autonomousStep : autonmous.getAutonomousSteps()){
            System.out.println("doing a step: " + Timer.getFPGATimestamp());
            autonomousStep.execute(this);
        }

        System.out.println("finished: " + Timer.getFPGATimestamp());

        synchronized (this) {
	    done = true; 
	}

    }
    
}
```

## Loading NetworkAuto class
This class is a super small class that simply extends `AbstractGuiAuto` and supplies the json from NetworkTables.

```java
package frc.auton.guiauto;

import edu.wpi.first.networktables.NetworkTable;
import edu.wpi.first.networktables.NetworkTableEntry;
import edu.wpi.first.networktables.NetworkTableInstance;

public class NetworkAuto extends AbstractGuiAuto {

    static NetworkTableInstance instance = NetworkTableInstance.getDefault();
    static NetworkTable table = instance.getTable("autodata");
    static NetworkTableEntry autoPath = table.getEntry("autoPath");

    public NetworkAuto() {
        super(autoPath.getString(null));
    }
    
}
```

## Local autos
This is an even simpler class that also extends `AbstractGuiAuto`, but supplies the json file from the roboRIO's filesystem. You will probably create multiple of these classes. Each one should be a different autonomous that your robot can drive.
```java
package frc.auton;

import java.io.File;

import edu.wpi.first.wpilibj.Filesystem;

public class TestAuto extends AbstractGuiAuto {

    public TestAuto() {
        super(new File(Filesystem.getDeployDirectory().getPath() + "/auto/test.json"));
    }
    
}
```

You should save the json files you get from your GUI into the deploy folder as shown below. 

![image](https://user-images.githubusercontent.com/59785640/141877469-488a337f-879e-48e7-a104-2ab7dfb154ee.png)

You should then reference the relative path to the deploy folder in your code.


# Add the autonomous to your Robot.java
In this part we'll set up everything that needs to go in your Robot.java

We'll begin by creating all the fields we need
Inside your **Robot.java** you will need to add
```java
  NetworkTableInstance instance = NetworkTableInstance.getDefault();
  NetworkTable autoDataTable = instance.getTable("autodata");
  NetworkTableEntry autoPath = autoDataTable.getEntry("autoPath");

  NetworkTable position = autoDataTable.getSubTable("position");
  NetworkTableEntry xPos = position.getEntry("x");
  NetworkTableEntry yPos = position.getEntry("y");
  NetworkTableEntry enabled = autoDataTable.getEntry("enabled");
  NetworkTableEntry pathProcessingStatusEntry = autoDataTable.getEntry("processing");
  NetworkTableEntry pathProcessingStatusIdEntry = autoDataTable.getEntry("processingid");
  
  NetworkAuto networkAuto;
  String lastAutoPath = null;
  
  ExecutorService deserializerExecutor = Executors.newSingleThreadExecutor();

  TemplateAuto selectedAuto; //If you don't have a superclass that you use for your auto objects you can just make this AbstractGuiAuto
  Thread autoThread;
  
```
We're creating all the NetworkTable entries that the GUI needs to function along some of the objects we'll need later.

## Load the autos on when they are uploaded
Inside the **robotPeriodic()** method we need to add the following
```java
    @Override
    public void robotPeriodic() {
        //Listen changes in the network auto
        if (autoPath.getString(null) != null && !autoPath.getString(null).equals(lastAutoPath)) {
            lastAutoPath = autoPath.getString(null);
            deserializerExecutor.execute(() -> { //Start deserializing on another thread
                System.out.println("start parsing autonoumous");
                //Set networktable entries for the gui notifications
                pathProcessingStatusEntry.setDouble(1);
                pathProcessingStatusIdEntry.setDouble(pathProcessingStatusIdEntry.getDouble(0) + 1);

                networkAuto = new NetworkAuto(); //Create the auto object which will start deserializing the json and the auto ready to be run
                System.out.println("done parsing autonomous");
                //Set networktable entries for the gui notifications
                pathProcessingStatusEntry.setDouble(2);
                pathProcessingStatusIdEntry.setDouble(pathProcessingStatusIdEntry.getDouble(0) + 1);
            });
        }
    }
```
Here, we're listening for changes to the auto uploaded to network tables. If we detect a change, we start deserializing the json. We also update some other network table entries to allow for the notifications in the GUI. There are better ways to check for network table updates. This is just the way we did and tested.

## Send the robot position for the live preview
To support the live preview, you also need to continually update the robot position and upload it. Make sure your units are meters.
```java
    @Override
    public void robotPeriodic() {    
        if (isEnabled()) {
            //Get data from the robot tracker and upload it to the robot tracker (Units must be in meters)
            xPos.setDouble(Units.inchesToMeters(robotTracker.getOdometry().translationMat.getX()));
            yPos.setDouble(Units.inchesToMeters(robotTracker.getOdometry().translationMat.getY()));
        }

        ...
    }
```

We also need to upload the enabled status of the robot to tell the GUI when to clear the path.
```java
    @Override
    public void autonomousInit() {
        enabled.setBoolean(true);
        ...
    }

    @Override
    public void teleopInit() {
        enabled.setBoolean(true);
        ...
    }

    @Override
    public void disabledInit() {
        enabled.setBoolean(false);
        ...
    }
```

## Save information about the code to make scripting work
```java
    @Override
    public void simulationInit() {
        ClassInformationSender.updateReflectionInformation(new File(OsUtil.getUserConfigDirectory("AutoBuilder") + "/robotCodeData.json"));
    }
```
We're simply using the `simulationInit()` method to load our robot code and save the data we need to allow scripting to work in the gui. Since the robot code is running on the users computer we simply save a json with all the data in the correct location for the GUI. 


## Running the autos
### Network Autos
In our **autonomousInit()** we will check if the `networkAuto` is null (have we uploaded an auto yet?) and if it is not null we will run it. 

You should also check and ensure that you have no code running in `autonomousPeriodic()`.
```java
    @Override
    public void autonomousInit() {
        ...
        if(networkAuto == null){
            System.out.println("Using normal autos");
            ... //We'll get to this
        } else {
            System.out.println("Using autos from network tables");
            //Set the the uploaded auto to the auto that is going to be run
            selectedAuto = networkAuto;
        }
        //Since autonomous objects can be reused they sometimes need to reset them before we can reuse them again 
        //For us this just means setting the isDead boolean in our TemplateAuto superclass to false
        //If you don't have a superclass that has this functionality you can omit this
        //This would also be the place to set your autoIsDead boolean to false if you are going that route
        selectedAuto.reset();

        //We then create a new thread to run the auto and run it
        autoThread = new Thread(selectedAuto);
        autoThread.start();
    }
```

### Local Autos
To run local autos we will use the local auto objects that we created earlier. To reiterate each local auto should have its own class that represents that auto.

We **need** to start by instantiating our objects on `robotInit()`. It will take multiple seconds for the objects to be created and you do not want to instantiate them on `autonomousInit()`.
```java
    TestAuto testAuto;
    TestAuto2 testAuto2;
    //add other autos you have here

    /**
     * This function is run when the robot is first started up and should be used for any
     * initialization code.
     */
    @Override
    public void robotInit() {
        ...
        
        testAuto = new TestAuto();
        testAuto2 = new TestAuto2();
        //add other autos you have here too

    }
```

After we've instantiated the objects we can use them like any other auto.
```java
    @Override
    //This is the same code from earlier
    public void autonomousInit() {
        ...
        if(networkAuto == null){
            System.out.println("Using normal autos");
            //Use an if statement to figure out which auto we would like to run
            if(autoChooser.getSelected().equals("Test1")) option = testAuto;
            else option = testAuto2;
        } else {
            System.out.println("Using autos from network tables");
            selectedAuto = networkAuto;
        }
        
        selectedAuto.reset();
        autoThread = new Thread(selectedAuto);
        autoThread.start();
    }
```

Don't forget to also add your autos to the smart dashboard.
```java
    /**
     * This function is run when the robot is first started up and should be used for any
     * initialization code.
     */
    @Override
    public void robotInit() {
        m_chooser.setDefaultOption("Test1", "Test1");
        m_chooser.addOption("Test2", "Test2");
        SmartDashboard.putData("Auto choices", m_chooser);
        ...
    }
```








