Strongback is a new open source software library that makes your robot code lighter and stronger. You use it along with the [WPILib library](https://wpilib.screenstepslive.com/s/4485/m/13809) on your [FIRST Robotics Competition](http://www.usfirst.org/roboticsprograms/frc) robot's RoboRIO, but Strongback's APIs and functionality mean you need less code to do more. Plus, Strongback makes it easier for you to test your code without robot hardware and can record real-time data while you operate your robot for later post-processing.

Strongback offers the following features:

* **Testable** - Test more of your robot code on development machines without requiring any real robot hardware.
* **Simple API** - Uses powerful language features of Java 8 to reduce and simplify code while retaining flexibility.
* **Useful frameworks** - Strongback offers several separate frameworks that you can mix and match in your robot code and in your tests. Use what you want, and nothing more. Set up all of them with just a few lines of code.
* **Uses WPILib** - Uses the WPILib classes underneath for safety and consistency.

### Users Manual

Check out our new [Using Strongback](https://www.gitbook.com/book/strongback/using-strongback/) online book. It's chocked full of descriptions, details, and example code.

### Hardware abstractions

Strongback provides abstract interfaces for common actuators, sensors, user controls, and other devices. This makes your subsystems simpler and more focused. The component interfaces also allow your robot to create hardware implementations on the real robot, and your tests to create mock implementations so you can test more without the robot hardware.

The following are the low-level abstractions of physical components:

* [AngleSensor](https://github.com/strongback/strongback-java/blob/master/strongback/src/main/java/org/strongback/components/AngleSensor.java) - A sensor that returns instantaneous angles measured in degrees. The sensor can return absolute angles (including those beyond positive or negative 360 degrees), or it can also be zeroed so that all subsequent values are relative to the angle measured when the sensor is zeroed. An AngleSensor can represent potentiometers, encoders, and other similar devices.
* [CurrentSensor](https://github.com/strongback/strongback-java/blob/master/strongback/src/main/java/org/strongback/components/CurrentSensor.java) - A sensor that returns the instantaneous and absolute current measured in Amps.
* [VoltageSensor](https://github.com/strongback/strongback-java/blob/master/strongback/src/main/java/org/strongback/components/VoltageSensor.java) - A sensor that returns the instantaneous and absolute voltage measured in Volts.
* [TemperatureSensor](https://github.com/strongback/strongback-java/blob/master/strongback/src/main/java/org/strongback/components/TemperatureSensor.java) - A sensor that returns the instantaneous and absolute temperature measured in degrees Celcius.
* [DistanceSensor](https://github.com/strongback/strongback-java/blob/master/strongback/src/main/java/org/strongback/components/DistanceSensor.java) - A sensor that returns the instantaneous distance measured in inches or feet from a nearby object. It can represent ultrasonic sensors, infrared proximity sensors, or even a vision system that estimates distance. For simplicity, it can be zeroed to return relative positions.
* [Switch](https://github.com/strongback/strongback-java/blob/master/strongback/src/main/java/org/strongback/components/Switch.java) - A switch represents a device that has an active state when it is triggered and an inactive state when it isn't. It can represent buttons, limit switches, Reed switches, Hall effect sensors, etc.
* [Fuse](https://github.com/strongback/strongback-java/blob/master/strongback/src/main/java/org/strongback/components/Fuse.java) - A device that acts like a [Switch](https://github.com/strongback/strongback-java/blob/master/strongback/src/main/java/org/strongback/components/Switch.java) but that can be explicitly triggered and optionally reset.
* [SpeedSensor](https://github.com/strongback/strongback-java/blob/master/strongback/src/main/java/org/strongback/components/SpeedSensor.java) - A sensor that returns the instantaneous speed. SpeedSensor may be useful on its own, but it is intended primarily as a base interface for [Motor](https://github.com/strongback/strongback-java/blob/master/strongback/src/main/java/org/strongback/components/Motor.java).
* [SpeedController](https://github.com/strongback/strongback-java/blob/master/strongback/src/main/java/org/strongback/components/SpeedController.java) - A device whose speed is able to be controlled. SpeedController may be useful on its own, but it is intended primarily as a base interface for [Motor](https://github.com/strongback/strongback-java/blob/master/strongback/src/main/java/org/strongback/components/Motor.java).
* [Accelerometer](https://github.com/strongback/strongback-java/blob/master/strongback/src/main/java/org/strongback/components/Accelerometer.java) - A sensor that provides the acceleration along a single axis.
* [Relay](https://github.com/strongback/strongback-java/blob/master/strongback/src/main/java/org/strongback/components/Relay.java) - A device that can be turned on and off.
* [Solenoid](https://github.com/strongback/strongback-java/blob/master/strongback/src/main/java/org/strongback/components/Solenoid.java) - A device that can be is a device that can be extended and retracted. Although similar to a [Relay](https://github.com/strongback/strongback-java/blob/master/strongback/src/main/java/org/strongback/components/Relay.java), pneumatic solenoids are common enough in FRC to distinguish as a separate low-level component.

The following are the higher-level abstractions that represent slightly more complex physical components, and are usually composed of one or more lower-level components:

* [Motor](https://github.com/strongback/strongback-java/blob/master/strongback/src/main/java/org/strongback/components/Motor.java) - A device that is both a [SpeedSensor](https://github.com/strongback/strongback-java/blob/master/strongback/src/main/java/org/strongback/components/SpeedSensor.java) and [SpeedController](https://github.com/strongback/strongback-java/blob/master/strongback/src/main/java/org/strongback/components/SpeedController.java). Quite obviously, it can represent a combination of an electric motor (e.g., CIM) and electronic speed controller (e.g., Talon).
* [LimitedMotor](https://github.com/strongback/strongback-java/blob/master/strongback/src/main/java/org/strongback/components/LimitedMotor.java) - A [Motor](https://github.com/strongback/strongback-java/blob/master/strongback/src/main/java/org/strongback/components/Motor.java) that is constrained to move between a maximum position and minimum position.
* [TalonSRX](https://github.com/strongback/strongback-java/blob/master/strongback/src/main/java/org/strongback/components/TalonSRX.java) - A motor controlled by a Talon SRX with a [current sensor](https://github.com/strongback/strongback-java/blob/master/strongback/src/main/java/org/strongback/components/CurrentSensor.java) and [position (angle) sensor](https://github.com/strongback/strongback-java/blob/master/strongback/src/main/java/org/strongback/components/AngleSensor.java), and that is optionally constrained to move between a maximum position and minimum position.
* [Compass](https://github.com/strongback/strongback-java/blob/master/strongback/src/main/java/org/strongback/components/Compass.java) - An angle sensor that provides heading information in addition to angle (compass extends [AngleSensor](https://github.com/strongback/strongback-java/blob/master/strongback/src/main/java/org/strongback/components/AngleSensor.java)).
* [Gyroscope](https://github.com/strongback/strongback-java/blob/master/strongback/src/main/java/org/strongback/components/Gyroscope.java) - A gyroscope is a device that measures angular velocity (in degrees per second) about a single axis. A gyroscope can indirectly determine angular displacement by integrating velocity with respect to time,  so it also extends [Compass](https://github.com/strongback/strongback-java/blob/master/strongback/src/main/java/org/strongback/components/Compass.java) (which extends [AngleSensor](https://github.com/strongback/strongback-java/blob/master/strongback/src/main/java/org/strongback/components/AngleSensor.java)).
* [TwoAxisAccelerometer](https://github.com/strongback/strongback-java/blob/master/strongback/src/main/java/org/strongback/components/TwoAxisAccelerometer.java) - A combination of two single-axis [Accelerometer](https://github.com/strongback/strongback-java/blob/master/strongback/src/main/java/org/strongback/components/Acceleromter.java)s. It can be used to represent a physical 2- or 3-axis accelerometer, such as the [ADXL193](https://www.sparkfun.com/products/9332) (which may no longer be supported by WPILib).
* [ThreeAxisAccelerometer](https://github.com/strongback/strongback-java/blob/master/strongback/src/main/java/org/strongback/components/ThreeAxisAccelerometer.java) - A combination of three single-axis [Accelerometer](https://github.com/strongback/strongback-java/blob/master/strongback/src/main/java/org/strongback/components/Acceleromter.java)s. It can be used to represent a physical 3-axis accelerometer, such as the [ADXL345](https://www.sparkfun.com/products/9836) or [built-in accelerometer on the RoboRIO](https://decibel.ni.com/content/docs/DOC-30419).
* [PowerPanel](https://github.com/strongback/strongback-java/blob/master/strongback/src/main/java/org/strongback/components/PowerPanel.java) - An abstraction of the sensors on the [Power Distribution Panel](http://wpilib.screenstepslive.com/s/4485/m/24166/l/144968-2015-frc-control-system-hardware-overview).
* [SolenoidWithPosition](https://github.com/strongback/strongback-java/blob/master/strongback/src/main/java/org/strongback/components/SolenoidWithPosition.java) - A [Solenoid](https://github.com/strongback/strongback-java/blob/master/strongback/src/main/java/org/strongback/components/Solenoid.java) that can determine its position. Typically this would be used to represent a pneumatic solenoid with one or two magnetic reed switches.

Strongback also provides several abstractions for human interface components connected to the Driver Station:
* [Gamepad](https://github.com/strongback/strongback-java/blob/master/strongback/src/main/java/org/strongback/components/ui/Gamepad.java) - Represents an Xbox-like controller, such as the Logitech DualAction or F310 gamepads.
* [InputDevice](https://github.com/strongback/strongback-java/blob/master/strongback/src/main/java/org/strongback/components/ui/InputDevice.java) - A simple collection of axes and buttons, such as a generic input device or joystick.
* [FlightStick](https://github.com/strongback/strongback-java/blob/master/strongback/src/main/java/org/strongback/components/ui/FlightStick.java) - A type of [input device](https://github.com/strongback/strongback-java/blob/master/strongback/src/main/java/org/strongback/components/ui/InputDevice.java) consisting of a joystick with twist and throttle, such as the Logitech Attack 3D or Microsoft SideWinder flight sticks.

Strongback provides implementations of these that use [WPILib hardware classes](https://github.com/strongback/strongback-java/blob/master/strongback/src/main/java/org/strongback/hardware/Hardware.java) that can be used on the robot as well as [mock implementations](https://github.com/strongback/strongback-java/blob/master/strongback-testing/src/main/java/org/strongback/mock/Mock.java) that can be [[used in testing|Testing robot code]].

### Execution framework

Strongback provides a general-purpose *execution framework* so you can run multiple custom functions on a fixed schedule using a single thread. The framework can use a variety of [clocks](https://github.com/strongback/strongback-java/blob/master/strongback/src/main/java/org/strongback/components/Clock.java), and its precise and accurate timing is suitable for control systems.

Most robot programs that use WPILib have one thread that runs the main logic, and other threads for asynchronously processing commands, handling button presses, computing control system loops, etc. Using more threads than available cores means that the JVM has time-share each core to simultaneously run each thread. It is far better to use no more than one thread per available core.

Strongback's execution framework can be used for all of the asynchronous logic, and it efficiently runs all of this code using a single thread. Because control systems require execution of loops on very precise intervals, Strongback uses the [best approaches](https://github.com/strongback/strongback-java/blob/master/strongback/src/main/java/org/strongback/util/Metronome.java) to execute these loops on a very consistent, accurate, and precise schedule that can be as fast as 1 millisecond on the RoborRIO and most desktop/laptop hardware.

By default, Strongback will use this execution framework for all command processing, data and event recording, and switch detection and processing. You can also register your own functions.

### Data and event recorders

Although unit testing code off robot is important, it is just as important to be able to test your robot as an integrated system. Running the real robot is great, but it's even better when you can capture and record real data about what the robot is actually doing.

Strongback's *data recorder* and *event recorder* systems act as a data acquisition system that can record in real-time the input and output signals from the RoboRIO, button presses, changes in command state, and other robot-specific events. The data recorder captures data on a repeating schedule (via the executor framework) and is suitable for recording continuous data channels such as voltages, currents, speeds, temperatures, distances, etc. The event recorder is for spurious data, such as command states, switches, button presses, etc.

These recorders are fast, very efficient, and lightweight so that they don't slow down the robot. The resulting data files can be downloaded from the robot, post-processed, and visualized with 3rd party tools (such as Excel or [Tableau](http://www.tableau.com)) to better understand exactly what the robot was doing and when. In the future we hope to provide ways of sending the data off-robot in realtime so that the information can be processed and visualized in realtime.

The data recorder and event recorder can be turned off when not used.

### Commands

Strongback provides an improved, simplified, and testable command framework that reliably executes commands on a very consistent schedule. Conceptually it is very similar to the WPILib command framework, but there are several important differences:

1. The abstract [Command](https://github.com/strongback/strongback-java/blob/master/strongback/src/main/java/org/strongback/command/Command.java) and [CommandGroup](https://github.com/strongback/strongback-java/blob/master/strongback/src/main/java/org/strongback/command/CommandGroup.java) classes are similar in concept to the WPILib commands and command groups, but Strongback's classes are simpler, have fewer dependencies, and don't know how to run themselves. Instead, you instantiate your commands and groups and then submit them to Strongback, which takes care of executing them. This design makes it much easier to test off-robot your commands and subsystems together, yet is just as easy to use.
1. The WPILib command framework requires that subsystems actually extend the `Subsystem` abstract class, which is fairly complex and actually uses static references between `Subsystem` instances that can wreak havoc in unit tests by consuming memory and leaking state between tests. Strongback's command framework defines a simple `Requirable` marker interface (with no methods), and these are used to determine the requirements for each command. Like the WPILib framework, submitting a command that requires objects currently in use by other running commands may result in the interruption of the currently-running commands.
1. Strongback's fluent API for composing commands into groups is simpler and easier to understand and test.
1. Strongback can automatically record all of the commands' state transitions with its event recorder framework so that you can more easily visualize and understand what your robot does at any given point in time.
1. A simple but lightweight [command test harness](https://github.com/strongback/strongback-java/blob/master/strongback-testing/src/main/java/org/strongback/command/CommandTester.java) that makes it easy to test commands by stepping through the various states.

### Logging

Strongback has a very simple and easy to use logging framework, and it uses it to record messages at various levels of interest (e.g., error, warning, informational, debug, and trace). Configure Strongback to use a specific level, and only those messages at that level and above are output; any messages at more detailed levels are dropped. Your robot code can also use the logging system.

By default it will write to `System.out` and `System.err`, but you can configure writing to the JDK log system. You can even implement your own logger mechanism and have Strongback use it.

### Releases

We've released 1.0.0! Read our [Using Strongback](https://strongback.gitbooks.io/using-strongback/content/getting_started.html) online book to find out more. Its [Getting Started](https://strongback.gitbooks.io/using-strongback/content/getting_started.html) chapter shows you how to download, install, and start using Strongback.

### Contribute
We are always looking for FRC students and mentors to use and help out the Strongback community. See our [Community wiki page](https://github.com/strongback/strongback-java/wiki/Community) for details.