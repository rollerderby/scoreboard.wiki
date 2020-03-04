This page has been updated for CRG 4.
***
When the scoreboard background script is launched on a machine, that machine serves up a website. If it is served up on a network, this website can be accessed by other computers, tablets, or mobile phones on that network to do the following:

* Remotely control the scoreboard using the full control panel or a version scaled down for mobile devices
* Track penalties and lineups
* Display a read-only penalty whiteboard
* Serve up a video overlay that can be used for online broadcasts

Ideally, if you are using the scoreboard to do any the above, using your own router to serve up a private network (as opposed to using the venue's network) tends to improve performance due to reduced network congestion. Using Ethernet connections instead of wireless ones can also help reduce delays. Make sure that the network is password-protected so that fans/skaters/etc. aren't able to connect to the network and tamper with the scoreboard.

Not that connecting multiple devices increases the hardware requirements. If you are running the CRG server on an older/weaker machine, it is recommended that you test  your setup before game day.

**It is important that you connect the computer/scoreboard to the network FIRST, then launch the scoreboard software. Failing to do this in the right order, means CRG cannot link itself to the network and it will not be visible.**

Once the scoreboard background script has been launched and start.html is open in the browser (see the Setting up the Scoreboard section in [[Installing the Scoreboard Software]]), the IP address for the scoreboard website will be displayed on the start page in a box on the right labeled INFO in the format `http://x.x.x.x:8000/`.

On the device you wish to connect to the scoreboard server, connect to the network that the server is on. Open a browser and navigate to the IP address on the server's start page (`http://x.x.x.x:8000/`). A copy of the start page will be displayed. From there, select the function that you want to perform.