# TalonFX Phoenix6 Documentation
This is where you find basic documentation for the Phoenix 6 API. The official website for API documentation can be found at [this link](https://v6.docs.ctr-electronics.com/en/latest/docs/api-reference/api-usage/index.html), and the full phoenix 6 documentation can be found at [this link](https://api.ctr-electronics.com/phoenix6/release/java/).
## Overview
Phoenix 6 CTRE API is CTRE's newest (as of November 10th, 2026) motor interface for their TalonFX motors. On this page you will find examples of how to configure a TalonFX motor, examples of control requests, and the difference between the two control output types we use for TalonFX.
## Configuring a TalonFX Motor
TalonFX motors are configured using a TalonFXConfiguration object, which then can be used to configure the motor. It is important to note that the TalonFXConfiguration class must be imported for the object to work correctly, and if TalonFXConfiguration isn't imported, you can import the class at the top of the file with the line of code
```latex
   import com.ctre.phoenix6.configs.TalonFXConfiguration;
```
Below is a example of how you could set up a TalonFXConfiguration object: 
<br>
```java
public ClimberSubsystem() {
       
       private TalonFXConfiguration talonFXConfigs = new TalonFXConfiguration()
       .withCurrentLimits(new CurrentLimitsConfigs().withSupplyCurrentLimit(ClimberConstants.CLIMBER_CURRENT_LIMIT));
       
       // This demonstrates a configuration that necessitates current limits for its motors, 
       // note that the additional code after "TalonFXConfiguration()" isn't needed if not setting up current limits,
       // and is included as an example of how to add additional starting parameters to the configuration. 
```
With the configuration object set up, you can configure various things related to multiple motors with one object, below are some examples of the config object being used:
```java
        talonFXConfigs.CurrentLimits.SupplyCurrentLimitEnable = true;
        talonFXConfigs.CurrentLimits.SupplyCurrentLimit = ExampleConstants.SUPPLY_CURRENT_LIMIT;

        talonFXConfigs.MotionMagic.MotionMagicCruiseVelocity = ExampleConstants.MOTION_MAGIC_CRUISE_VELOCITY;
        talonFXConfigs.MotionMagic.MotionMagicAcceleration = ExampleConstants.MOTION_MAGIC_ACCELERATION;
        talonFXConfigs.MotionMagic.MotionMagicJerk = ExampleConstants.MOTION_MAGIC_JERK;

```
Alternatively, you can also use this method of applying 
<br>
Using the config object is also how you set PID configs for the motors, and speed, velocity, and acceleration values, like so:
```java
Slot0Configs slot0Configs = talonFXConfigs.Slot0;

        slot0Configs.kS = ExampleConstants.EXAMPLE_MOTOR_KS; 
        slot0Configs.kV = ExampleConstants.EXAMPLE_MOTOR_KV;
        slot0Configs.kA = ExampleConstants.EXAMPLE_MOTOR_KA; 
        slot0Configs.kP = ExampleConstants.EXAMPLE_MOTOR_KP; 
        slot0Configs.kI = ExampleConstants.EXAMPLE_MOTOR_KI; 
        slot0Configs.kD = ExampleConstants.EXAMPLE_MOTOR_KD;
```
After setting your configurations, apply them to the motors with the command ```.apply()```, here is a code example:
```java
        climberMotorLeft.getConfigurator().apply(talonFXConfigs);
        climberMotorRight.getConfigurator().apply(talonFXConfigs);
```
## Control Requests

Control Requests represent the output of a device.
The control mode (Motion Magic etc.) of the control request changes how the output is used and the control output type changes what the output is. (?)
They can be set using the `setControl()` method on the device object.
here is `setControl()` used to set a motor to `MotionMagicDutyCycle`

```
        motorControlRequest = new MotionMagicDutyCycle(position);
        MotorLeft.setControl(motorControlRequest);
```

Some common control requests used are `MotionMagicDutyCycle` and 'MotionMagicVoltage'

## Control Output Types

Basic [Control Type](https://v6.docs.ctr-electronics.com/en/latest/docs/api-reference/device-specific/talonfx/talonfx-control-intro.html) overview

*TalonFX currently supports three base control output types: DutyCycle, Voltage, and TorqueCurrentFOC (which we don't use).

### DutyCycle
A DutyCycle control request outputs a proportion of the supply voltage, which typically ranges from 1 to -1. This is generally used when you're trying to move at the maximum speed possible, such as a typical drivetrain.

### Voltage
A Voltage control request directly controls the output voltage of the motor. It is capped by the supply voltage to the device, but it is typically unaffected, resulting in more stable and reproducible behavior than a DutyCycle control request.