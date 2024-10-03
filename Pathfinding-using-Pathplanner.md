# Necessary Things
* **Pathfinding** needs for pathplanner's autoBuilder to be in **SwerveDriveSubsystem**

* **Navgrid.json** needs to be present in **deploy/pathplanner**

* For **AdvantageKit** the file **LocalADStarAK** needs to be added and this code below need to be added to **Robot.java**

```java

public void robotInit() {
  // Add this in first
  Pathfinding.setPathfinder(new LocalADStarAK());

  // Remaining robot initialization
}
```

# Pathfinding

There are 2 main things that are needed for pathfinding: **Pathfinding to an end pose** and **Pathfinding to another path**

## Pathfinding to an end pose

The easy way for doing pathfinding to a pose is by using the **autoBuilder**, the code below shows how it pathfinding can be used by using **autoBuilder**

```java
// represents the goal holonomic rotation
		Pose2d targetPose = new Pose2d(10, 5, Rotation2d.fromDegrees(180));

		// Create the constraints to use while pathfinding
		PathConstraints constraints = new PathConstraints(
        3.0, 4.0,
        Units.degreesToRadians(540), Units.degreesToRadians(720));

		// Since AutoBuilder is configured, we can use it to build pathfinding commands
		Command pathfindingCommand = AutoBuilder.pathfindToPose(
        	targetPose,
    		constraints,
        	0.0, // Goal end velocity in meters/sec
        	0.0 // Rotation delay distance in meters. This is how far the robot should travel before attempting to rotate.
		);
```

## Pathfinding to a path

This works similarly to pathfinding to a pose as it also is easier with **autoBuilder** but you should you the code below for this instead

```java
PathPlannerPath path = new PathPlannerPath.fromPathFile("");
		// Create the constraints to use while pathfinding. The constraints defined in the path will only be used for the path.
		PathConstraints constraints = new PathConstraints(
			3.0, 4.0,
			Units.degreesToRadians(540), Units.degreesToRadians(720));

		// Since AutoBuilder is configured, we can use it to build pathfinding commands
		Command pathfindingCommand = AutoBuilder.pathfindThenFollowPath(
			path,
			constraints,
			3.0 // Rotation delay distance in meters. This is how far the robot should travel before attempting to rotate.
		);
```

## Java Warmup

The first run of the pathfinding command will be a lot slower than the rest so add the code below to **Robot.java** to run the pathfinding commands to warm up the library

```java
public void robotInit() {
  // ... all other robot initialization

  // DO THIS AFTER CONFIGURATION OF YOUR DESIRED PATHFINDER
  PathfindingCommand.warmupCommand().schedule();
}
```



## Path on the fly
 Create a path on the fly with the code below, but there are simplified constructor that makes it easier

```java
public void pathOnTheFly(){
				// Create a list of bezier points from poses. Each pose represents one waypoint.
		// The rotation component of the pose should be the direction of travel. Do not use holonomic rotation.
		List<Translation2d> bezierPoints = PathPlannerPath.bezierFromPoses(
			new Pose2d(1.0, 1.0, Rotation2d.fromDegrees(0)),
			new Pose2d(3.0, 1.0, Rotation2d.fromDegrees(0)),
			new Pose2d(5.0, 3.0, Rotation2d.fromDegrees(90))
		);

		// Create the path using the bezier points created above
		PathPlannerPath path = new PathPlannerPath(
			bezierPoints,
			new PathConstraints(3.0, 3.0, 2 * Math.PI, 4 * Math.PI), // The constraints for this path. If using a differential drivetrain, the angular constraints have no effect.
			new GoalEndState(0.0, Rotation2d.fromDegrees(-90)) // Goal end state. You can set a holonomic rotation here. If using a differential drivetrain, the rotation will have no effect.
		);

		// Prevent the path from being flipped if the coordinates are already correct
		path.preventFlipping =true;
	}
```


