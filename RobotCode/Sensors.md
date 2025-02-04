# Sensors

Below are 3 common sensors we use

# Potentiometer

Potentiometers are resistors with variable ohmage that can allow to have a position converted to an analog voltage signal which can be read by a roboRIO, which allows the roboRIO to control if a device is connected to the potentiometer.

In WPIlib there is an `AnalogPotentiometer` class, this class handles re-scaling values into readable units for the user. This class should be used for most sensors.

To get these values, simply call the `get` command for the sensor.

An example of intilizing this command is: 

```Java
// Initializes an AnalogPotentiometer on analog port 0
// The full range of motion (in meaningful external units) is 0-180 (this could be degrees, for instance)
// The "starting point" of the motion, i.e. where the mechanism is located when the potentiometer reads 0v, is 30.
AnalogPotentiometer pot = new AnalogPotentiometer(0, 180, 30);
```

To use custom values for `AnalogPetentionmeter` you can use the constructor `AnalogInput` like shown below

```Java
// Initializes an AnalogInput on port 0, and enables 2-bit averaging
AnalogInput input = new AnalogInput(0);
input.setAverageBits(2);
```

# Analog Gyro

**AnalogGyro** is a public class that allows us to track the direction the robot is facing in reference to the starting position of the robot. The analog gyro measures in degrees and has a lot of useful methods.

AnalogGyro can be initialized in your code using the code below, inside of it you can configure which analog port, which can either be 0 or 1.
```java
// Creates an AnalogGyro object on port 0
AnalogGyro gyro = new AnalogGyro(0);
```

A few pieces of code to use this include 

* void `calibrate()` which calibrates the gyro by running samples and choosing the median
* AnalogInput `GetAnalogInput` gets the analog input

More info for code applications can be found on [this WPILIB page](https://github.wpilib.org/allwpilib/docs/release/java/edu/wpi/first/wpilibj/AnalogGyro.html)

# Limit Switches

> What is a Limit Switch?

Limit switches are some of the simplest sensors used on the robot. They connect to the RIO as a digital input device, capable of transmitting a 'high' or 'low' signal (1 and 0, respectively). These signals correspond to the device being either in the open or closed state (when contacted or when exposed to open air). Thus, we can use these to determine if a mechanism has reached a 'maximum' or 'minimum' position based on if it contacts the switch. For example, we could use it to make sure an arm does not exceed a certain limit of extension.

> Usage in [WPILib](https://docs.wpilib.org/en/stable/docs/software/hardware-apis/sensors/limit-switch.html)

In WPILib, these switches are super easy to implement, with the ```DigitalInput``` class and constructor: <br>
```java
DigitalInput limitSwitch = new DigitalInput(port number);

...

// returns true if switch is tripped, false if not
if (limitSwitch.get()) {  
    arm.doThingOne(); // limit reached, arm will do something
}