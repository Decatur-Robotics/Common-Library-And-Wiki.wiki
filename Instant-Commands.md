# Instant Commands
***
### The Problem
To make a command run when a button is pressed normally, you have to make a whole new class that extends Command and pass an instance of it as a parameter and all that yammer.<br>
<br>
While that's great for long commands with many, many lines of code, that can end up with you having to sort through dozens of command class files to find the one you want. If _**only**_ there was an easier way to pass all my short commands that only have to run like 6 lines!<br>
<br>
***
### _**INTRODUCING: INSTANT COMMANDS!**_ (AS SEEN ON TV!!!!)
![wowie](https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcRTaOd3yBJ3FSgCVB66ZnzzsZaLCizammhEktEcboCk8x7QSvv9Rm0plGoQQ1UtVpeNG90:https://i.ytimg.com/vi/74MRyztl3jQ/maxresdefault.jpg&usqp=CAU)
<br>
InstantCommands are just like commands, but instead of creating a class and passing an instance of that as the parameter, you can just pass a java Runnable instead! It's incredible!<br>
<br>
You aren't convinced yet, are you?<br>
<br>
Here's an example of a __normal__, stinky command:<br>
<sub>ShooterCommand.java</sub>
```java

...

private ShooterSubsystem shooter;

public ShooterCommand(ShooterSubsystem shooter)
{
    this.shooter = shooter;
}

@Override
public void initialize()
{
    shooter.doThingOne();
}

@Override
public void execute() 
{
    shooter.doThingTwo();
}

@Override
public void end()
{
    shooter.doThingThree();
    shooter.doThingFour();
}

...

```
<br>

### Now that's a whole lot for something that only does three things!
Not only that, we just added one to the large, increasingly smelly pile of commands that we already have! The stench reminds me a lot of Renato.<br>
<br>
The much better way is to use an **InstantCommand** under the `edu.wpi.first.wpilibj2.command` package. This uses [Java Runnables](https://www.geeksforgeeks.org/runnable-interface-in-java/) rather than a command-extending class instance.<br>
<br>
Here's an example of the **AMAZING** InstantCommand in effect!<br>
<sub>RobotContainer.java</sub>
```java
private void configureBindings()
{
    YButton
        .onTrue(new InstantCommand(() -> shooter.doThingOne()))
        .whileTrue(new InstantCommand(() -> shooter.doThingTwo()))
        .onFalse(new InstantCommand(() -> {
            shooter.doThingThree();
            shooter.doThingFour();
         }));
}
```

That's **SO** much better, isn't it?<br>
However, there **ARE** cases where the boring, old normal Command-extending class should just be used over InstantCommand, such as if the command is really long and should probably be put in another file. InstantCommand should only really be used if the commands are small/insignificant.