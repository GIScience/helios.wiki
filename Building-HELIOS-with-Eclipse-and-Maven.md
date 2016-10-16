In this this howto, you will learn how to build HELIOS using Eclipse, Maven and the Eclipse Maven plugin m2e. It assumes that you already have Eclipse, Maven and m2e installed on your computer. 

## About Maven

Maven is a so called "build tool" - a program that helps you to organize and automatize the build process  of another program (generate a runnable binary from the source code). A great feature of Maven is that it can automatically download and include third-party libraries that your application depends on, eliminating the need to do this manually. 

## Step 1: Set up a Maven project with Eclipse

Start by setting up a new Maven project in Eclipse. To do so, click "File" -> "New" -> "Other" and Select "Maven" -> "Maven Project" from the list that pops up. Click "Next" three times (keep the defaults) until you arrive at the dialog page shown in Figure 1. In this form, enter "de.uni-hd.giscience" into the text field labeled "Group Id" and "helios" into the field labeled "Artifact Id". Then, click "Finish". Eclipse will now create an empty Maven project. Navigate to the project directory (either directly in Eclipse or with your file manager) and delete all folders and files there ("src", "target" and "pom.xml"). In the next step, we will replace these with the actual HELIOS source code from GitHub. 

NOTE: It is required that you delete at least the "src" folder, since it contains a template source code file that will conflict with the HELIOS source code if you don't remove it. The "target" folder and "pom.xml" file can remain and simply be overwritten in the next step.

![Maven project settings](https://raw.githubusercontent.com/GIScience/helios/master/wiki-resources/images/build_helios_with_eclipse_and_maven/maven_project_settings.png)

Figure 1: Maven project settings

## Step 2: Add files from GitHub

Clone the HELIOS GitHub repository to a separate folder on your hard disk. After the clone is complete, you should find at least four folders ("assets", "data", "lib" and "src") and two files ("pom.xml" and "style.groovy") in the destination directory. The directory might contain additional files, but these are not required to set up the project (as of the time of this writing, 2016-10-16).

Select the "assets", "data", "lib" and "src" folders and the "pom.xml" and "style.goovy" files and copy them into the root directory of the Eclipse project you created before. If your file manager asks you whether you want to overwrite any existing files, say "yes".

## Step 3: Check if the correct JRE System Library is included

Go back to Eclipse and right-click on the project root entry ("helios") in the "Package Explorer" view. Select "Properties" from the context menu (last entry). This will open the project's configuration dialog window.

Select "Java Build Path" from the left side bar and then click on the "Libraries" tab at the top of the main area. If the list in the center of the dialog already contains an entry labeled "JRE System Library [java-8-openjdk-amd64]" or something similar that indicates Java Version "8" or "1.8", you are fine ("Java 8" and "Java 1.8" are actually the same thing - confusing, but true). 

If the list contains *another* (especially an *older*) JRE System library, select it and click the "Remove" button on the right side. Then, click "Add Library", select "JRE System Library" and click "Finish" (there is also a "Next" button, but you can skip the following page). Don't close the project properties dialog yet - in the next step, we will continue right where we are now.

## Step 4: Add dependencies that are not managed by Maven

Unfortunately, not all dependencies of HELIOS can currently be automatically added by Maven due to a problem that is not yet understood. The Lemur library, represented by the file "lemur-1.8.1.jar" that resides in the "lib" folder, must currently be added manually. Click the "Add JARs" button and navigate to the "lib" folder. Select "lemur-1.8.1.jar" and click "OK". Your dialog window should now look like Figure 2. Again, don't close the window yet ;).

![The Eclipse project settings dialog](https://raw.githubusercontent.com/GIScience/helios/master/wiki-resources/images/build_helios_with_eclipse_and_maven/java_build_path_window.png)

Figure 2: The Eclipse project settings dialog

## Step 5: Set compiler compliance level

Click on "Java Compiler" on the left side. On The right side, click the dropdown menu that is labeled with "Compiler compliance level" and select "1.8" (Figure 3). Finally, Click "OK" to apply your settings and close the dialog window.

![Set Java compiler compliance level](https://raw.githubusercontent.com/GIScience/helios/master/wiki-resources/images/build_helios_with_eclipse_and_maven/java_compiler_compliance_level.png)

Figure 3: Set Java compiler compliance level

## Step 6: Compile and run HELIOS

Your project is now ready to build and run. Right-click the project root element in the Package Explorer view again. This time, select "Run as" -> "Java Application". A popup window with a progress bar will appear for a couple of seconds. Wait until another popup window labeled "Select Java Application" shows up. Enter "lidar" into the text box at the top to filter the entries shown in the list below (Figure 4). 

![Select application type dialog](https://raw.githubusercontent.com/GIScience/helios/master/wiki-resources/images/build_helios_with_eclipse_and_maven/select_application_type.png)

Select "LidarSim - de.uni_hd.giscience.helios" and click "OK". If everything went right, HELIOS should now be built and started, and you will see the JMonkey Engine Start-Up dialog after a few seconds (Figure 5).

![The JMonkeyEngine startup dialog](https://raw.githubusercontent.com/GIScience/helios/master/wiki-resources/images/build_helios_with_eclipse_and_maven/helios_startup.png)

Figure 5: The JMonkeyEngine startup dialog

Select your desired screen resolution and click "Continue" to start the interactive 3D interface of HELIOS.

Good luck!