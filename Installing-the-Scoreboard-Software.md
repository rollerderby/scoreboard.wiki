Download the [latest scoreboard package](https://drive.google.com/drive/folders/0B5MEhWEBhGKVSTlTZW1mcFdobnM) and unzip to the folder of your choice. It is recommended that the folder where you install the software does not require administrator privileges to edit, unless you intend to run the scoreboard from an administrator account.

OVERVIEW

The Carolina Roller Derby Scoreboard is a browser-based scoreboard solution that also provides overlays for video production and the ability to track penalties. The project is currently hosted on [GitHub](https://github.com/rollerderby/scoreboard) and a mirror is available on [Google Drive](https://drive.google.com/drive/folders/0B5MEhWEBhGKVSTlTZW1mcFdobnM). It is recommended that you check there for the current version before setting up your scoreboard.

(Note that an older version of the project is still hosted on SourceForge and it is no longer maintained there.)

This file provides the basics of getting the software up and running on a standalone computer to provide a functioning scoreboard. Documentation on more advanced procedures is available at this wiki. 

An online guide is also provided with the scoreboard. Once the scoreboard is running, click the link that says “the guide” on the right hand side of the start page.

HARDWARE REQUIREMENTS

Most Apple or Windows computers that have been manufactured in the last ten years should be able to handle the scoreboard well on a standalone setup. In general, a machine with at least a dual-core 64-bit processor and 2 gigabytes of RAM should be sufficient. Using the scoreboard to provide video overlays or in a networked setup that includes a scoreboard assistant or penalty tracker typically requires more computing power.

Chromebooks that have been modified to run Linux distributions have been used to host the scoreboard but hardware limitations (lack of a suitable display output or low-powered CPUs) may cause issues.

There are experimental versions of the scoreboard available that will run on Android devices. Contact the developers for more information.

SOFTWARE REQUIREMENTS

The scoreboard should be unzipped into a folder on the local machine. The user running the software requires write access to this folder. Do not put the scoreboard in a folder that requires administrator privileges to write to unless you intend to run the software as an administrator.

[Google Chrome](https://www.google.com/chrome/) or its open source parent [Chromium](http://www.chromium.org/) are recommended for running the software. Microsoft Edge, Microsoft Internet Explorer, and Mozilla Firefox are not recommended.

Java is required for providing a Java Runtime Environment (JRE) version 1.5.0 or newer. Installing the latest version of Oracle's Java is recommended.

Windows users can install the standard Java for Windows package that is available when clicking on Free Java Download from [Oracle’s Java site](https://java.com/).

Apple users must install the complete [Java Development Kit](http://www.oracle.com/technetwork/java/javase/downloads/index.html), which includes the JRE, to run the scoreboard properly.

Linux users may already have a JRE from the OpenJDK project installed, if not, OpenJDK can be obtained from [their repositories](http://openjdk.java.net/install/).

SETTING UP THE BOARD

Once Chrome and Java are installed, use your file manager to navigate to the scoreboard folder and run the scoreboard background script by double-clicking on it.

Windows users run scoreboard-Windows.exe to start the script.

Apple users run scoreboard-Mac.app to start the script. If you are unable to start it, you may have to download and run the [startscoreboard-mac.zip package](https://drive.google.com/file/d/0B2fZmT3bqA9oS25KNHphZjFFcWs/view?fref=gc&dti=480408282040949) to get the scoreboard started.

Linux users run scoreboard-Linux.sh to start the script. If you are unable to start it, you may have to allow script files to be executable as programs.

Once it starts successfully, the scoreboard script will open a new window and display a series of status messages. You must keep this script running in order for the scoreboard to function, so do not close the window. You may minimize the window without effect.

In your file manager, open start.html with the recommended browser. You may need to right-click on the file and choose the Open With option. The browser will open to localhost:8000 where several options are presented.

Assuming that your scoreboard computer is set up with a monitor for the operator and a separate projector, right-click on the second link for Main Scoreboard and choose Open link in new window. Drag the new window with the main scoreboard onto the projector, click inside the window, and press the F11 key to make the window full screen. In the first browser window that you opened on the operator's monitor, click on Main Operator Control Panel.

When the control panel displays, it will ask you for an operator name. Enter your name and click Login. This operator name is used to store your personalized settings such as key controls.

STARTING THE GAME

If you need to get the scoreboard started quickly, simply click the Start Jam button when the first whistle blows. This will start the jam and period clocks.

If teams have been defined in the program and there is time before the game starts, click the Start New Game button. Select both teams and enter the start time in AM/PM format. Click Start Game. The Time To Derby clock will display on the scoreboard and begin counting down.

FOR MORE INFORMATION

The [Derby Scoreboard Facebook group](https://www.facebook.com/groups/derbyscoreboard/) is very active and currently the best way to reach other users and developers.

A mailing list for users and developers was available on SourceForge (the original location for this project) but it is not currently used. Subscribing is not recommended.

A quick start [Google Document](https://docs.google.com/document/d/1m30n7C1zUHH-ZTarxVBZ3ZE0og9C-kLPnJY7w-odXM8/edit?usp=sharing) including screenshots is available courtesy of Paulie Walnuts .

The Downunder Derby channel on YouTube has also created several helpful [how-to videos](https://www.youtube.com/watch?v=k8lYWrtmTLw&list=PLTKxJCQ9RlGQhKK6eRaviXLvySXWUeUm_).
