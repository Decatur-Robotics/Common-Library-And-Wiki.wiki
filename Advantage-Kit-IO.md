# IO
The IO files are structured as an interface with small methods for different commands that the other files use. 

```java
    default void setVoltage(double voltage){
    }
```
```java
    record subsystemIOData (
      Double position,
      Double voltage,
      Double velocity,
      Double torqueAmps,
      Double supplyCurrent
   ){}
```