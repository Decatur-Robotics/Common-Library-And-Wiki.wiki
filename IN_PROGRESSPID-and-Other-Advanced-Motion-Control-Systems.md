# The Basics
A **PID**, or a **Proportional-Integral-Derivative** controller is an example of closed-loop feedback control, where the device reacts to the error in the system in order to approach a destination at maximum precision. In order to fully understand how we use PID and other motion control features of motor controllers, we need to understand these concepts:
<br>
<br>***Closed-loop control***: A control system using **feedback**, wherein error from the system is used to adjust values in the approach to a target. The device reacts to error to counteract it and get to the destination.
<br>
<br>***Open-loop control***: A control system using **feedforward**, wherein we specify values to be added, multiplied or input in some other calculation to the system to approximate control over error. We basically are guessing these values (clarified through testing!) that hopefully get us to a target position we want. 
<br>
<br>When we want absolute control over a motor's actions on the robot, we want to use a combination of both open-loop and closed-loop control to both account for error, and to manually approximate needed offsets to reach our target. These systems apply to any value we are trying to reach on a motor, whether it be velocity, position, etc.
# PID
> **It’s the special magic sauce of Mustard. It’s like Grey Poupon. Goes nice with ketchup.**

PID is the closed-loop control we use for motors on the robot. It contains 3 values that are set as constants for a motor controller:
<br>**Proportional**- Drives the value towards the target
<br>**Integral**- Unused in FRC
<br>**Derivative**- Compensates for error
<br>
<br>For actual use cases, PID is run as part of a motion control request that modifies the motor's movement with PID calculations to reduce error and be as accurate as possible. Tuning these values is of utmost importance, and we use the [Ziegler-Nichols](https://en.wikipedia.org/wiki/Ziegler%E2%80%93Nichols_method) method to do so.
# Different Motor Controllers
<br>Before jumping into using PID or other advanced motion control, we need to clarify what motor type we are using. **REVLib** and **Pheonix** use very different systems to assign values and drive motors with them, so make sure to follow the steps listed for your specified motor.
<br>
## REVLib
<br>
## Pheonix (TalonFX)
