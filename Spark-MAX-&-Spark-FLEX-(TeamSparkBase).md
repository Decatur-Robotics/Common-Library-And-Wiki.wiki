# Spark MAX & Spark FLEX (TeamSparkBase)
## If you don't see a method for the motors, check [here](https://docs.revrobotics.com/revlib/24-to-25).

- NEO

## Types of Common Configurators:
### SparkMax
Initialized in the constructor via
```java
private SparkMax exampleMotor;
```
**Uses:**
| Inititializing the motor | exampleMotor = new SparkMax(Ports.EXAMPLE_MOTOR, MotorType.kBrushless);|
| --- | --- |
We typically only use brushless motors as of 2025, but technically, there also are brushed motors.

