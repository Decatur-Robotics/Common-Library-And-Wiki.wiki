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