Pigeon 2 is a gyro made by CTRE and can be connected to the CAN

It can be initalized using this piece of code
```java
private final Pigeon2 pidgey = new Pigeon2(1, "rio"); // Pigeon is on roboRIO CAN Bus with device ID 1
```

To get info from it you can just use either `GetRotation2d()` or `GetRotation3d`