Welcome to the Robot_2017 wiki!

This contains a variety of information, helpful for getting set up for FRC programming and throughout the season.

* Individual pages are found in the sidebar on the right. You can add pages as necessary, major edits should be reviewed with Programming Squad first. 

* If you need help with the syntax used in editing this wiki, [here](https://github.com/adam-p/markdown-here/wiki/Markdown-Cheatsheet) is a good source.

An additional source of useful information is the [Programming Documentation Index](https://drive.google.com/open?id=10KnAmISf4dd6-YpYMGBR4Vk2atObbeJyk_uRU-x6q2M) (on the team's Google Drive)

### Table of Contents
[Getting Started](#gs)

[Using GitHub](#ug)

[Programming Practices](#pp)

[Programming Cheatsheet](#pc)

[Smart Dashboard](#sd)

[Arduino Plugin for Eclipse](#zz)

[Virtual Whiteboard](#vw)

[[Code Documentation|Code Documentation]]
***

<a name="gs">
# Getting Started

* [Installing Eclipse and WPILib](https://goo.gl/Tes2Wb) - the best, most efficient, most sensible, and most thorough method (according to Dillan)

* [Download FRC Update Suite](http://wpilib.screenstepslive.com/s/4485/m/13809/l/144150-installing-the-frc-2016-update-suite-all-languages)

* [Download GRIP Vision Processing Tool (Optional)](https://github.com/WPIRoboticsProjects/GRIP/releases)

### WPILib
WPILib is an FRC-supplied library that provides us with a variety of classes and structures with which we can interface with the robot. Without this library, our robot-specific code will not compile.

If you completed Eclipse and WPI install above then you're all set, otherwise WPILib can be installed through Eclipse. Simply select *`Help > Install New Software > Add`*, then enter http://first.wpi.edu/FRC/roborio/release/eclipse/ within the location box. Enter a meaningful name like "FRC Plugins" in the name box.

From within Eclipse it is possible to access help explaining the functions and syntax for WPILib.  If this isn't sufficient you can also access the 
[Full WPILib Javadoc](http://first.wpi.edu/FRC/roborio/release/docs/java/index.html)

***
<a name="ug">
# Using GitHub

The GitHub website is fairly self-explanatory, but there are some things you should know:
## Issues
The issues tab (To the right of the Code tab) contains issues. "Issues" is a catch-all term for bugs, enhancements, suggestions, to-dos, and discussion.

We have not determined our use for the GitHub Issues tracking, but feel free to take a look.  It could be a way to record work assignments and progress.

If you have an idea for something cool or notice a bug, feel free to create an issue. Just be descriptive in writing about it. Issues can also in theory be made if there is a problem with this wiki. (A page is confusing, or seems to be missing stuff, and you don't know how to fix it). Although it may be better in this case to simply talk to someone about getting it fixed.

Finally, if you see an issue and you want to help but don't know how, please ask someone else and they should be glad to help you learn!

## Using GitHub in Eclipse
NOTE: This wiki does not endorse the GitHub client, although you can feel free to use it if it pleases you. All you need is Eclipse.
### Setting it up
First, go to *`Window > Perspective > Open Perspective > Other > Git`* and click to open the Git perspective. A tab opens with options displayed on screen.

Next, go to *`Window > Show View > Package Explorer`* and click to open it. It will place it somewhere on your screen. I recommend dragging it next to the *`Git Repositories`* tab to combine them.

Finally, click back to the *'Git Repositories'* tab. To link a repository click on the middle folder icon of the options in the *`Git Repositories`* tab, which should be something like "Clone Git Repository". In the top box, enter the URL of the repository (e.g. https://github.com/FRC2832/Robot_2017.git), which should also be available to copy from the browser address bar when the *`Code`* tab of GitHub repository is selected. Click "Next".

Select the branches you want to copy locally, probably just "master" to start, unless you are working on the other branches.  Click "Next".

Use default options in final page of pop-up and click "Finish".

You can also log into your GitHub account and store the account in Eclipse at the bottom of this page if you choose, you don't have to now, but you will when you commit for the first time. **(Note by Mr. Zobel: I don't understand this sentence.)**

Finally, to copy this into Package Manager, right click on the Project, (Robot_2017), and click on "Import Project", then make sure Robot_2017 is checked and "Import Existing Project", then it should be in the Package Explorer tab.

Click next through all the other prompts and finish.
### Editing and Committing and Pushing
The repository branch [master] should now appear in *`Git Repositories`*. What you will edit is the "Working Tree", which you can theoretically store anywhere on your computer. However, it is much easier to use the Package Explorer tab to edit, because it allows you to create new classes and such, although you certainly can not use Package Explorer if you wish.

When you have finished your edits (and tested successfully!), you need to do three things eventually: commit, pull/fetch and push. Commit saves changes to your local version of the repository. A "Fetch" or "Pull", available from the Right-Click menu in Git Repositories over the highest-level file, updates the local copy with any new changes in the online version before you try to save yours, in case there are conflicts. It should make you fetch before committing, but it is still good practice to do it yourself.  Pushing then syncs the local changes into GitHub. 


***
<a name="pp">
# Programming Practices
###Comments
*Please* use comments whenever possible. Comments allow others/your future self to understand your work. Comments in java work as follows:

```java
//this is a single-line comment; it affects only one line
<CODE HERE>
/*This is a paragraph comment;
it doesn't end until
you use these ending characters: */
<CODE HERE>
```

Comments can also be used to "comment-out" lines of code (e.g., `\\System.out.println())`) if you want to keep some code around but don't want it running.

###Documentation
The most important form of commenting is documentation. PLEASE DOCUMENT whenever possible, as it makes coding within other classes of the project much easier. Documentation is placed above each function and has the following format:

```java
/**
 * Describe your function here. Tell us what it does.
 *
 * @param param_name explain what each function parameter is used for
 * @param foo        each parameter gets its own line
 * @return           explain what the function returns
*/
public int doSomething(int param_name, float foo)
{
...
}
```

###Data types
Know and understand the different data types, especially for numbers. `int` can only give integer values. `double` and `float` both describe any real value; while `double` is more accurate, many WPILib function require the use of `float`s, so plan accordingly.

In Java, all decimal numbers (e.g. `3.6`) are treated as doubles; to treat them as floats, add an "f"
 to the end (e.g. `3.6f`)

To convert between applicable data types, use casting:
```java
int num = 5;
float num_in_float = (float)(num);
```
<a name="pc">
#Programming Cheatsheet

### Command Based Programming
Team 2832 currently used the Command-Based Programming model. [The detailed FRC reference is here.]
(http://wpilib.screenstepslive.com/s/4485/m/13809/l/599732-what-is-command-based-programming)

###Base Classes
Note - the links may not work if the code has not been created yet.

[Robot.java](https://github.com/FRC2832/Robot_2016/blob/master/src/org/usfirst/frc2832/Robot_2017/Robot.java): The "main" class for the robot. Contains initiation and periodic functions. If you want something to always happen at the start of teleop/autonomous/robot boot, it goes here.

[RobotMap.java](https://github.com/FRC2832/Robot_2016/blob/master/src/org/usfirst/frc2832/Robot_2017/RobotMap.java): The "map" of all of the robot's hardware components. When we are adding a new wheel, sensor, etc. to the robot we need to instantiate it in this class. Making these components public allows us to access them via `RobotMap.componentName`.

[OI.java](https://github.com/FRC2832/Robot_2016/blob/master/src/org/usfirst/frc2832/Robot_2017/OI.java): Contains code related to the SmartDashboard and Gamepad. Mostly use this to add new data to the SmartDashboard.

###Commands
Commands are WPILib's way of doing "actions". Commands can be run in a set sequence or at the same time in either autonomous or teleop functions, meaning that if we use Commands correctly autonomous will simply be a list of instructions. Commands follow the following pattern:
```java
package org.usfirst.frc2832.Robot_2016.commands;
import edu.wpi.first.wpilibj.command.Command;
import org.usfirst.frc2832.Robot_2016.Robot;
/**
*Explain the Command here.
*/
public class CommandName extends Command {
public CommandName() {
// Use requires() here to declare subsystem dependencies
// eg. requires(chassis);
}
// Called just before this Command runs the first time
protected void initialize() {
}
// Called repeatedly when this Command is scheduled to run
protected void execute() {
}
// Make this return true when this Command no longer needs to run execute()
protected boolean isFinished() {
return false;
}
// Called once after isFinished returns true
protected void end() {
}
// Called when another command which requires one or more of the same
// subsystems is scheduled to run
protected void interrupted() {
}
}
```
<a name="sd">
#The Dashbaord
The Dashboard is the interface anyone operating the robot will use alongside the Driver Station. The Driver Station provides very broad operation (On/Off) and debugging (is it connected? is a gamepad plugged in?). But most importantly, it is fixed. We can't change the driver station. However, the dashboard is where we can add everything we want: images, labels, indicators, camera feeds, radio buttons, etc.

There are two types of java dashboards, the Smart Dashboard, and the SFX Dashboard. These are both accessed in code the same way, that is, our code shouldn't change depending on either one we do. To output to the Smartdashboard use a method like `SmartDashboard.putNumber("MyNumber", 5);`. There is also putString, putData, etc. The general parameters are `(name, value)`. For commands, use `SmartDashboard.putData("Shoot", new Shoot());`. 

Both dashboards then take this incoming data and display it in some way. The Smart Dashboard is more basic, where the SFX Dashboard has fancy tools like CSS and is in general fancier. The Smart Dashboard is easier to work with and is simpler and default.

The incoming data is just spread bare all over the screen though. Then, we must edit the Layout. The layout has nothing to do with the code, merely it defines places for things and we can add things like labels and images in this file. The layout file is totally separate from the code and is not necessary, though optimal.

To make the SFX dashboard open up automatically with the Driver Station instead of the Smart Dashboard, follow the instructions [Here](http://wpilib.screenstepslive.com/s/4485/m/26401/l/255410-setting-sfx-to-launch-with-the-ds), and undo them to change back. It is essentially just changing the path defined in the FRC DS Data Storage.ini file in C:\Users\<Your Name>\Public\Public Documents\FRC to sfx.jar or SmartDashboard.jar.

<a name="zz">
###Arduino/Plugin for Eclipse (used in 2016 to control LED lights on robot.  2017 use is not decided yet).
   It will probably be easier to just go to https://www.arduino.cc/en/Main/Software and install the software. Once installed, go to sketch, include library, and manage libraries. Search for Adafruit Neopixel and install it. Next, return to sketch, include library, and add a zip library. Navigate to your git directory and open ROBOT_2016_LIGHTS, select CAN_BUS_SHIELD-master.zip. To push the code, go to tools, port, and select the port the arduino is plugged in on if it is not already selected. Click the upload button to push to arduino.

For installing the arduino plugin: Go to help/install new software. Then, paste this link, http://www.baeyens.it/eclipse/nightly Procede to install everything and accept when requested. To add a board go into project preferences/arduino. It will likely be COM3 or COM4 depending on usb port. You can proceed to create a new project under new project/arduino sketch or import one form GitHub. When you want to push to the board you can click upload sketch and agree to build before uploading.

<a name="vw">
#Virtual Whiteboard
   Things that were either written on whiteboard, or just things that we want to make a note to self, as to not leave things written on the whiteboard for weeks upon weeks.

###Raspberry Pi
10.28.32.53
user: pi
pass: raspberry
commands: /home/pi/vision/start.sh
          /home/pi/vision/stop.sh

###Camera Login (I think this is Axis camera)
User: root
Pass: FRC
try username FRC if it doesn't work
or warriors 2832

[Documentation Index (on Programming Google Drive)](https://drive.google.com/open?id=10KnAmISf4dd6-YpYMGBR4Vk2atObbeJyk_uRU-x6q2M)