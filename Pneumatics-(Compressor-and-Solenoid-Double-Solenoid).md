# Pneumatics (Compressor and Solenoid/Double Solenoid)

basic frc guide: [https://docs.wpilib.org/en/stable/docs/software/hardware-apis/pneumatics/pneumatics.html](https://docs.wpilib.org/en/stable/docs/software/hardware-apis/pneumatics/pneumatics.html) 

For pneumatics, you work with two parts:

Compressor- Fills the system with air

Solenoid- a valve that open/closes to emit air into pistons for movement.

## Ports:
* both the compressor and solenoids are wired to the Pneumatics Hub module. 
* The compressor has a dedicated slot that does require a port
* The solenoids with each require a port number on the hub

## Compressors:

- CTRE Pneumatics Control Module (CTREPCM)
- REV Robotics Pneumatics Hub (REVPH)

An example REV compressor setup:

```
private final Compressor compressor;

compressor = new Compressor(PneumaticsModuleType.REVPH);
```
Compressors have an auto-enabled digital closed-loop control setting that must be kept on. This will automatically fill it and shut it off when needed.

see the [compressor](https://github.wpilib.org/allwpilib/docs/release/java/edu/wpi/first/wpilibj/Compressor.html) documentation for more information


## Solenoids:

There are two options for solenoids: ```Solenoid```, which includes one usable open/close valve for single-direction flow, and ```DoubleSolenoid```, which has a directional valve for two-directional flow. The latter is more commonly used. 

Solenoids can pulse, more in the full documentation

Double Solenoids

- use 2 ports(one for forward, one for reverse
- can switch air flow directions
- much better in my opinion

These use DoubleSolenoid. 
Value for storing current solenoid state: 
kOff- no movement
kForward- 1st port 
kReverse- 2nd port

| doublesolenoid.get() | returns current DoubleSolenoid.Value of solenoid |
| --- | --- |
| doublesolenoid.set(Value) | sets solenoid to value |
| doublesolenoid.toggle() | switch from forward/reverse and vice versa. If off, does nothing |
***
