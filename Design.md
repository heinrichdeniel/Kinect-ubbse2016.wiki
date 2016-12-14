#Document scope

This document contains the overview of the design of the [Kinect-ubbse2016](https://github.com/heinrichdeniel/Kinect-ubbse2016) project.

#Design Patterns

* [Factory Pattern](https://www.tutorialspoint.com/design_pattern/factory_pattern.htm) - 
Command to windows: mouse, keyboard

* [Singleton Pattern](https://www.tutorialspoint.com/design_pattern/singleton_pattern.htm) - 
UserInterface, Key input XML

* [Builder Pattern](https://www.tutorialspoint.com/design_pattern/builder_pattern.htm) - 
Kinect command -> Key input manager -> Windows

* [Command Pattern](https://www.tutorialspoint.com/design_pattern/command_pattern.htm) - 
Which class will procces the Kinect action

* [Observer Pattern](https://www.tutorialspoint.com/design_pattern/observer_pattern.htm) - 
When Kinect is connected notify the analyzer and GUI 

* [MVC Pattern](https://www.tutorialspoint.com/design_pattern/mvc_pattern.htm)
Model, View, Controller

#Design UML

[Design UML](https://github.com/heinrichdeniel/Kinect-ubbse2016/blob/master/Architecture/Design2.jpg) diagram for a few classes 

<img src="https://raw.githubusercontent.com/heinrichdeniel/Kinect-ubbse2016/master/Architecture/Design2.jpg" alt="Design">

#Sequence diagram

Scenerio - Taskbar Icon <br>
Issue number: 14

When the GUI is started, a taskbar icon appears. On double click (issue number: 22) the GUI, on right click (issue number: 21) a Settings menu list appears.

[Sequence Diagram](https://github.com/heinrichdeniel/Kinect-ubbse2016/blob/master/Architecture/Sequence2.jpg) for a scenerio 

<img src="https://raw.githubusercontent.com/heinrichdeniel/Kinect-ubbse2016/master/Architecture/Sequence2.jpg" alt="Sequence">
 