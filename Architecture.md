# Document scope
This document contains the overview of the architecture of the [Kinnect-ubbse2016](https://github.com/heinrichdeniel/Kinect-ubbse2016) project. It is intended for developers and stakeholders seeking to understand the high-level funcionality of the project. It should provide sufficient information for an overview and for possible extensions.

For further details about the project requirements, consult the [README](https://github.com/heinrichdeniel/Kinect-ubbse2016/blob/master/README.mdhttps://github.com/heinrichdeniel/Kinect-ubbse2016/blob/master/README.md) page of the project.

# Process topology
The following diagram lays out the process topology of the project:

<img src="https://raw.githubusercontent.com/heinrichdeniel/Kinect-ubbse2016/master/Architecture/process3.jpg" width="250" alt="process">

#Processes 
The project consists of the following processes:

1. **Computer** - the client is any computer which has Windows operating system, dedicated video card and USB 3.0 port 
2. **Kinect** - a motion sensing input devices by Microsoft for Xbox 360 and Xbox One

#Communication between processes
The processes communicate using the following protocols:

* The Kinect sends data to the Computer

#Components
The following diagram presents the main components:

<img src="https://raw.githubusercontent.com/heinrichdeniel/Kinect-ubbse2016/master/Architecture/Diagram3.jpg" width="900" alt="compontents">

The components' descriptions:

* **Extern device**
    + _Kinect_ - motion sensing input devices by Microsoft for Xbox 360 and Xbox One
* **Operating system**
    + _Windows_ - graphical operating systems developed, marketed, and sold by Microsoft
* **Controller**
    + _Service_ - a Windows Service for recognizing the Kinect connected by USB 3.0
    + _Hand movement analysis_ - analyses the data received form the Kinect
    + _Mouse manipulation_ - signals the Windows so that it can execute a mouse action
    + _Keyboard manipulation_ - signals the Windows so that it can execute a keyboard action
* **View**
    + _UserInterface_ - a graphical interface for managing the hand movements 
* **Model**
    + _"Database"_ - it stores the recognized hand movements and other information

#Significant decisions
1. Use C# for the backend and frontend.
2. Use git as version control system.
3. Host code open-source on gitHub.
4. Use Scrum framework for managing product development.
