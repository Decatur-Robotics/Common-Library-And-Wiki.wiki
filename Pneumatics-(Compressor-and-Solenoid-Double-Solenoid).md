# Pneumatics (Compressor and Solenoid/Double Solenoid)

basic frc guide: [https://docs.wpilib.org/en/stable/docs/software/hardware-apis/pneumatics/pneumatics.html](https://docs.wpilib.org/en/stable/docs/software/hardware-apis/pneumatics/pneumatics.html) 

For pneumatics, you work with two parts[:](https://tenor.com/view/pneumatic-system-schematic-diagram-gif-17874126)

Compressor- compress air into the stuff

Solenoid- switchy thing that controls air flow

Ports:
* All are a part of the pneumatics hub port
* Each solenoid uses a  normal port, double solenoids use 2
* Compressor just uses the pneumatics hub port

Compressors:

- CTRE Pneumatics Control Module (CTREPCM)
- REV Robotics Pneumatics Hub (REVPH)

setup Compressor:

| Compressor(PneumaticsModuleType) | constructor with type (ex. PneumaticsModuleType.CTREPCM) |
| --- | --- |
| .enableDigital() | enables digital switch, need this for compressor to work |

full documentation:
[https://github.wpilib.org/allwpilib/docs/release/java/edu/wpi/first/wpilibj/Compressor.html#enableDigital()](https://github.wpilib.org/allwpilib/docs/release/java/edu/wpi/first/wpilibj/Compressor.html#enableDigital())

Solenoids:

| Solenoid(moduleType, int channel) | Constructor, channel is the port |
| --- | --- |
| set(boolean on) | true- solenoid is on, false- off |
| toggle() | swaps settings (on to off, off to on) |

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
