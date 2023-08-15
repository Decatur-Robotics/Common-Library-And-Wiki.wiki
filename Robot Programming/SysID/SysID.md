# SysID

[SysID](https://docs.wpilib.org/en/stable/docs/software/pathplanning/system-identification/introduction.html) is a tool for finding the P, I, and D for PID systems. It can be found in WPILib Tools folder.

Once open, start in the top left. Most of the fields are fairly self-explanatory. If you’re running SysID for a drivetrain, set Analysis Type to Drivetrain, otherwise leave it at General Mechanism. More details can be found [here](https://docs.wpilib.org/en/stable/docs/software/pathplanning/system-identification/configuring-project.html). Once done, click Deploy. Make sure you are connected to the robot’s wifi.

![Untitled](SysID%20d6b8f24a86ad4772bf104b928fbb61b9/Untitled.png)

Once deployed, configure the Logger window. Mode should be Client (NT4), Team/IP should be 4026, and Network Identification should be sysid. Set Mechanism to the type of mechanism you’re running SysID for (Drivetrain, Drivetrain (Angular), Arm, Elevator, or Simple). Then click apply. More details can be found [here](https://docs.wpilib.org/en/stable/docs/software/pathplanning/system-identification/identification-routine.html).

![Untitled](SysID%20d6b8f24a86ad4772bf104b928fbb61b9/Untitled%201.png)

Finally, to run the tests, click each of the four buttons at the bottom of that section (Quasistatic Forward, Quasistatic Backward, Dynamic Forward, Dynamic Backward). Once selected, enable the robot in autonomous, and disable it after 10-20m or whenever it’s about to run out of space.

Once the tests are complete, select a location to save the result file and click save. Then, select the file in the Analyzer tab. Open the Feedback Analysis dropdown. P and D will be displayed as kP and kD at bottom.