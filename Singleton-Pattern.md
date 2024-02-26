Singletons are used to create classes that can only have a single instance (hence the name, *single*ton), such as `RobotContainer` or `Autonomous`.

We do this by having a private static variable where the type is the class we're making a singleton. For example, in Java, we do:
```java
public class Singleton {
   private static Singleton instance;
}
```
<br>
Then, in our constructor, we set the instance if it is null. We throw an exception if it is not null.

```java
public class Singleton {
   private static Singleton instance;

   public Singleton() {
       if (instance != null) {
           // Throw an exception or do some logging
           return;
       }

       instance = this;
   }
}
```
<br>
So why use a singleton?
<br><br>

**To stop our future selves from making dumb choices.** Many classes, such as `RobotContainer` should not have multiple instances. We only have one robot, so we only want a single container for that robot. Multiple containers would mean multiple subsystems and thus multiple motors on the same port and then issues. So, we make `RobotContainer` a singleton!
<br><br>
![image](https://github.com/Decatur-Robotics/Common-Library-And-Wiki/assets/54045197/4f4bfc97-f114-4417-b234-afd16f134232)<br>
*-Brought to you by Dr. Singleton*
