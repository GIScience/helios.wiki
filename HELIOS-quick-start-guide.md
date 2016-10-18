## What is this about?
This section intends to give a first short introduction to quickly running HELIOS on your computer.


## Setting up your computer
For running HELIOS, you need

* Compiled HELIOS (see '[HowTo: Build HELIOS with Eclipse and Maven](https://github.com/GIScience/helios/wiki/Howto:-Build-HELIOS-with-Eclipse-and-Maven)') or precompiled test binaries (_link tbd_)
* The latest version (1.8 or higher) of the Oracle® Java™ runtime environment ([JRE](http://www.oracle.com/technetwork/java/javase/downloads/index.html)) standard edition
* An OpenGL-enabled graphics processing unit

For installing the JRE, please follow the manual provided on the JRE download site.

## Basic input data

HELIOS comes with a folder structure which helps in storing and finding these compartments, so it is recommended to work in the provided folder structure (Figure 1).

![Basic folder structure](https://github.com/GIScience/helios/blob/master/wiki-resources/images/QuickStart/fig1_basicFolderStructure.png)

Figure 1: Basic folder structure

HELIOS requires some information about the scanned scene and the scanning devices. Scan simulations comprise

1. scanned 3D objects assembled into a
1. 3D scene,
1. scanning devices,
1. scanning platforms, and
1. scan positions.


1 - Scanned 3D objects

The scanned 3D objects must be Wavefront object files (3D meshes with file extension .obj).
Some basic .obj files are coming with HELIOS and are saved in folder /HELIOS/data/sceneparts and its subfolders.


2 - 3D scenes

The .obj files which should be scanned must be assembled into one scene. This is done via an .xml file which contains information about where to find the .obj files and how to place them.

Example scene .xml files can be found in /HELIOS/data/scenes


3 - Scanning devices

Pre-defined and own scanners can be used for the scan simulations. Scanning device definitions also are done in .xml files.
Example scanner definitions for terrestrial or airborne scanning devices can be found in /HELIOS/data/scanners_tls.xml and /HELIOS/data/scanners_als.xml


4 - Platforms

Also platforms (e.g. static tripod) can be defined and are pre-defined in an .xml file.
See /HELIOS/data/platforms.xml for pre-defined platforms.

5 - Scan positions

Setting up scan positions or defining waypoints of a mobile platform is done in a survey file, again in .xml format.
Exemplary survey .xml files are provided in /HELIOS/data/surveys


## Starting HELIOS

Starting HELIOS is done in a command line by telling it where to find the scene file and the survey file.

How to start a demo:

Open a command line in the HELIOS folder (e.g. in Windows file explorer via shift + right click into the folder containing the file ‘helios.jar’ -> ‘Open command window here’)

To start a simulation, type

    java -jar helios.jar <survey-file>

and start the simulation by hitting the Enter button.

<survey-file> is the absolute or relative path to a .xml survey file, for example:

    java -jar helios.jar data/surveys/tls_arbaro.xml

The command line window will look like this (Figure 2):

![Starting a demo scan simulation in a command line window](https://github.com/GIScience/helios/blob/master/wiki-resources/images/QuickStart/fig2_commandLineExample.png)

Figure 2: Starting a demo scan simulation in a command line window

After pressing Enter, HELIOS will load the objects (and some information about it will be printed in the command line window). If ready to go, the size and resolution of the HELIOS window has to be chosen (Figure 3).

![The JMonkeyEngine startup dialog](https://raw.githubusercontent.com/GIScience/helios/master/wiki-resources/images/build_helios_with_eclipse_and_maven/helios_startup.png)

Figure 3: Choosing windows size and resolution at HELIOS start

After clicking ‘Continue’, the HELIOS graphical user interface (GUI) should appear (Figure 4):

![HELIOS GUI with the control element bar left and the virtual scene and scanning animation filling the rest of the window](https://github.com/GIScience/helios/blob/master/wiki-resources/images/QuickStart/fig4_GUIExample.png)

Figure 4: HELIOS GUI with the control element bar left and the virtual scene and scanning animation filling the rest of the window

## Navigation

You can turn the scene by clicking and holding the left or right mouse key and dragging the mouse in any direction. The scanning device will always be in the center of the window. Turning the mouse wheel will zoom in or out.

For more ways of navigating through a scene see the comprehensive [manual](https://github.com/GIScience/helios/wiki/HELIOS-manual).

