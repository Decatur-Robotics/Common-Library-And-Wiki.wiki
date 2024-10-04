# What is motion magic?

<p>Motion Magic is a control mode that provides the awesomeness of Motion profiling,</p>
<p>(Motion profiling is a way to define and graphically depict how a component should achieve the specified travel, in terms of velocity and time), </p>
<p>without having to generate trajectories from one point to another. When using Motion Magic, the motor will move to a target position using a motion profile, while honoring the user specified acceleration, maximum velocity (cruise velocity), and optional jerk.</p>
<p>Motion Magic functions by generating a trapezoidal/S-Curve velocity profile that does not exceed the specified cruise velocity, acceleration, or jerk. This is done automatically by the motor controller.</p>

## The Benefits

<p>The benefits of this control mode over “simple” PID position closed-looping are:</p>

* Control of the mechanism throughout the entire motion (as opposed to racing to the end target position)

* Control of the mechanism’s inertia to ensure smooth transitions between setpoints

* Improved repeatability despite changes in battery load

* Improved repeatability despite changes in motor load

## Uses in FRC code

The Motion Magic® jerk, acceleration, and cruise velocity can be configured in code using a `MotionMagicConfigs`(a object in java).
```java    // in init(intializing) function
    var talonFXConfigs = new TalonFXConfiguration();
    
    // set slot 0 variables, k is hungarian notation
    var slot0Configs = talonFXConfigs.Slot0;
    slot0Configs.kS = 0.25; // Add 0.25 V output to overcome static friction
    slot0Configs.kV = 0.12; // A velocity target of 1 rps results in 0.12 V output
    slot0Configs.kA = 0.01; // An acceleration of 1 rps/s requires 0.01 V output
    slot0Configs.kP = 4.8; // A position error of 2.5 rotations results in 12 V output
    slot0Configs.kI = 0; // no output for integrated error
    slot0Configs.kD = 0.1; // A velocity error of 1 rps results in 0.1 V output
    
    // set Motion Magic settings
    var motionMagicConfigs = talonFXConfigs.MotionMagic;
    motionMagicConfigs.MotionMagicCruiseVelocity = 80; // Target cruise velocity of 80 rotations per seconds
    motionMagicConfigs.MotionMagicAcceleration = 160; // Target acceleration of 160 rps/s (0.5 seconds)
    motionMagicConfigs.MotionMagicJerk = 1600; // Target jerk of 1600 rps/s/s (0.1 seconds)
    
    m_talonFX.getConfigurator().apply(talonFXConfigs);
```


For more information on configs, visit the [PID](https://github.com/Decatur-Robotics/Common-Library-And-Wiki/wiki/PID-Configuration-and-Usage) documentation.

<p>Once the variables are configured, the Motion Magic® request can be sent to the TalonFX. The control request object has an optional feedforward term that can be used to add an arbitrary value to the output, which can be useful to account for the effects of gravity.</p>