**Before you start it is recommended that you read [How this project actually works](https://github.com/FRC3476/AutoBuilder/wiki/How-this-project-works)**

Now that you've done that lets get started!

# Prerequisites
1. There are infinitely many ways to implement the robot side of this project so we'll assume a few things to make these instructions simpler.    
    a. You are using the `TimedRobot` template

    b. You have Differential Drivetrain (Note: Support for swerve is in our todo list)

    c. You have a drive class and can make already made an autonomous using the WPI trajectory generator. (If you cannot do this there are many tutorials online that you can follow)

    d. You are using Java (nothing is preventing you from using c++. All the example code will be in Java though)

# Creating the deserializer and autonomous executor
1. Lets begin by creating a new package to keep everything in. I will be putting placing everything in `java/frc/robot/auton/guiauto/serialization` 
2. Now we'll need to create a couple classes. I'll give you the for each Java file you need to create along with a short explanation on what it does.

**Serializer.java**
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
This class will just gives us some easy static methods that we can use to deserialize & serialize Json into Java Objects

**AbstarctAutonomousStep.java**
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
This class is just a simple abstract class that represents a "step" in the autonomous

**Autonomous.java**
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

**Parser.java**
```java
package frc.auton.guiauto.serialization.Parser;

import frc.auton.TemplateAuto;
import frc.subsystem.Hopper;
import frc.subsystem.Intake;
import frc.subsystem.Shooter;
import frc.subsystem.VisionManager;
import frc.subsystem.Hopper.FrontMotorState;
import frc.subsystem.Hopper.SnailMotorState;
import frc.subsystem.Intake.DeployState;
import frc.subsystem.Intake.IntakeState;
import frc.subsystem.VisionManager.VisionStatus;
import frc.utility.OrangeUtility;

public class Parser {
    //Again the TemplateAuto method argument is not necessary. We use it to access methods in our superclass of our auto
    public static boolean execute(String string, TemplateAuto context){
        String[] commands = string.split("\n"); //Start by spliting everything by lines (commands)
        for (String command : commands) {
            StringBuilder methodName = null;
            StringBuilder argument = null;
            for (int i = 0; i < command.length(); i++) { //Loop though all the characters
                char character = command.charAt(i);
                if(argument != null){
                    //We've reached the argument part of the command. Everything else is part of the argument
                    argument.append(character);
                } else if(methodName == null){
                    //We haven't initalized the beginning of the methodName part of the command yet
                    //This means we haven't seen the first character of the method name yet
                    if(!Character.isWhitespace(character)){
                        //If we see the first character initalize the method name add add the character
                        methodName = new StringBuilder().append(character);
                    } //else do nothing and continue looping until we find our first character
                } else if(!Character.isWhitespace(character)){
                    // Keep adding to the method name until we hit whitespace
                    methodName.append(character);
                } else {
                    //We've hit section of whitespace directly before the argument part of the command
                    //Initalize the argument to record that we've reached this section and skip the first whitespace
                    argument = new StringBuilder();
                }
            }

            //System.out.println("Command " + command + " method name: " + methodName + " argument: " + argument);
            if(methodName != null){ //Check that we don't have a blank command/methodName
                try{    
                    //Figure out what the command is and execute it
                    switch (methodName.toString()){
                        case "print":
                            System.out.println(argument);
                            break;
                        case "shootBalls":
                                context.shootBallsTimed(Float.parseFloat(argument.toString()));
                            break;
                        case "setShooterSpeed":
                                Shooter.getInstance().setSpeed(Float.parseFloat(argument.toString()));
                            break;
                        case "sleep":
                                OrangeUtility.sleep(Long.parseLong(argument.toString()));
                            break;
                        case "deployIntake":
                            Intake.getInstance().setDeployState(DeployState.DEPLOY);
                            break;
                        case "undeployIntake":
                            Intake.getInstance().setDeployState(DeployState.UNDEPLOY);
                            break;
                        case "intakeOn":
                            Intake.getInstance().setIntakeState(IntakeState.INTAKE);
                            break;
                        case "intakeOff":
                            Intake.getInstance().setIntakeState(IntakeState.OFF);
                            break;
                        case "intakeReverse":
                            Intake.getInstance().setIntakeState(IntakeState.EJECT);
                            break;
                        case "snailOn":
                            Hopper.getInstance().setSnailMotorState(SnailMotorState.ACTIVE, false);
                            break;
                        case "snailOff":
                            Hopper.getInstance().setSnailMotorState(SnailMotorState.INACTIVE, false);
                            break;
                        case "snailReverse":
                            Hopper.getInstance().setSnailMotorState(SnailMotorState.REVERSE, false);
                            break;
                        case "frontActive":
                            Hopper.getInstance().setFrontMotorState(FrontMotorState.ACTIVE);
                            break;
                        case "frontInactive":
                            Hopper.getInstance().setFrontMotorState(FrontMotorState.INACTIVE);
                            break;
                        case "frontReverse":
                            Hopper.getInstance().setFrontMotorState(FrontMotorState.REVERSE);
                            break;
                        case "visionIdle":
                            VisionManager.getInstance().setState(VisionStatus.IDLE);
                            break;
                        case "visionWin":
                            VisionManager.getInstance().setState(VisionStatus.WIN);
                            break;
                        case "visionAim":
                            VisionManager.getInstance().setState(VisionStatus.AIMING);
                            break;
                        case "fireShooter":
                            Shooter.getInstance().setFiring(true);
                            break;
                        case "stopFiringShooter":
                            Shooter.getInstance().setFiring(false);
                            break;
                        case "turnOnIntakeTrack":
                            context.turnOnIntakeTrack();
                            break;
                        case "turnOffIntakeTrack":
                            context.turnOffIntakeTrack();
                            break;
                        default:
                            return false; 
                    }
                } catch (NumberFormatException | NullPointerException e) { return false; } 
            } //else and continue to the next command (or auto step)
            
        }
        return true;
    }
}
```
The Parser is what executes the script blocks and causes them to run code on the robot. You will need to customize the switch statement to call all the subsystems on your robot. The available methods should also match the methods that you have configured in GUI. (see [Set up the GUI](https://github.com/FRC3476/AutoBuilder/wiki/Set-up-the-GUI))

**ScriptAutonomousStep.java**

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

**TrajectoryAutonomousStep.java**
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
**IMPORTANT:** By now you've probably noticed the `templateAuto.isDead()` and the `templateAuto.killAuto()` we have all over our code. These methods tell tell us if we should continue executing our code. If `templateAuto.isDead()` is `true` it means that we should stop executing our auto and exit. This allows our robot to stop the auto on demand. If we did not have this the autonomous could continue to execute after the robot was disabled or after the robot moves from autonomous to teleop. (the `isDead()` and the `killAuto()` methods are just reading and setting booleans)

If you do not currently have a way to currently implement a similar system in your code you can always have a boolean in your Robot.java named autoIsDead and poll that instead of calling `templateAuto.isDead()`. And instead of `templateAuto.killAuto()` you can just set that field to true. At the beginning of `autonomousInit()` you will need to set this variable to true and you **must** set this variable to true in `disabledInit()` and `teleopInit()`


To be completed