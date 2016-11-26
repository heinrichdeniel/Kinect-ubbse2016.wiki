# Document scope
This document contains the overview of the architecture of the [Kinnect-ubbse2016](https://github.com/heinrichdeniel/Kinect-ubbse2016) project. It is intended for developers and stakeholders seeking to understand the high-level funcionality of the project. It should provide sufficient information for an overview and for possible extensions.

For further details about the project requirements, consult the [README](https://github.com/heinrichdeniel/Kinect-ubbse2016/blob/master/README.mdhttps://github.com/heinrichdeniel/Kinect-ubbse2016/blob/master/README.md) page of the project.

# Process topology
The following diagram lays out the process topology of the project:

<img src="https://raw.githubusercontent.com/heinrichdeniel/Kinect-ubbse2016/master/Architecture/process.jpg" width="250" alt="process">

#Components
The following diagram presents the main components per process:

<img src="https://raw.githubusercontent.com/heinrichdeniel/Kinect-ubbse2016/master/Architecture/Diagram3.jpg" width="900" alt="compontents">

The components' descriptions:

* **Extern device**
    + _Kinect_ - motion sensing input devices by Microsoft for Xbox 360 and Xbox One
* **Operating system**
    + _Windows_ - a metafamily of graphical operating systems developed, marketed, and sold by Microsoft
* **Controller**
    + _Service_
    + _Hand mocement analysis_
    + _Mouse manipulation_
    + _Keyboard manipulation_
* **View**
    + _UserInterface_
* **Model**
    + _"Database"_
