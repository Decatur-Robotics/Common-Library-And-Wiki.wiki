# Spark MAX & Spark FLEX (TeamSparkBase)
## If you don't see a method for the motors, check [here](https://docs.revrobotics.com/revlib/24-to-25).

- NEO

To initialize a SparkMax, put
```java
private SparkMax exampleMotor;
```
at the start of the function, which creates the motor object, then set it in the constructor using
```java
exampleMotor = new SparkMax(Ports.EXAMPLE_MOTOR, MotorType.kBrushless);
```
(replacing example motor with the motor you're using and setting motor type based on whether we're using brushless motors or not)

Now that you've set up the motor, you can configure it!

## Types of Common Configurators:
### SparkClosedLoopController
Initialized in the start of the function via
```java
private SparkClosedLoopController exampleController; 
```
and then set in the constructor using the code:
```java
exampleController = exampleMotor.getClosedLoopController();
```
**Uses:**
* Setting the motor velocity like
```java
this.desiredVelocity = velocity;
        exampleController.setReference(velocity, SparkBase.ControlType.kVelocity);
```
* other uses detailed [here](https://codedocs.revrobotics.com/java/com/revrobotics/spark/sparkclosedloopcontroller)

### TalonFXConfigurations
Initialized in the constructor via
```java
SparkMaxConfig exampleConfig = new SparkMaxConfig();
```

***Important:***

If you are setting a follower for a motor, two separate configs are required, with the follower having the .follow command listed below

**Uses:**
* Setting a motor to follow another motor
```java
this.desiredVelocity = velocity;
        exampleController.setReference(velocity, SparkBase.ControlType.kVelocity);
```
