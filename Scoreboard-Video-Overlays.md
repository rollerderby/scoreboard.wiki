The scoreboard features a video overlay that can be used during event livestreams, for example on Twitch or YouTube.

![image](https://github.com/rollerderby/scoreboard/assets/87659206/7e593cd0-d3f2-4666-ae69-dc47d7e5e47c)
# Connecting a Broadcaster to the Scoreboard Overlay
This section outlines the procedure for connecting a broadcaster to the Derby Scoreboard software in order to display the scoreboard overlay on the stream. This is known to work in **OBS Studio** and **vMix**.
## Steps
1.	Ensure both the derby scoreboard computer and the broadcaster computer running the stream are connected to the same WiFi network
In the Derby Scoreboard main screen, there will be a network pane on the right side with a QR code and several URLs:
 
![image](https://github.com/rollerderby/scoreboard/assets/87659206/313d00a0-b562-4c97-bd47-e8ae560aab98)

2.	Copy the URL at the top into an email or text and type “views/overlay/” after the final slash in the address and send to the broadcaster

Example: "**https://192.168.1.73:8000/views/overlay/**"

3.	Have them add the URL you sent as a **browser** or **webpage** source to their streaming software

## Using in OBS Studio

You can use the video overlay in [OBS Studio](https://obsproject.com/) by adding a [browser source](https://obsproject.com/kb/browser-source).


## Using in vMix

You can use the video overlay in [OBS Studio](https://www.vmix.com/) by adding a [webpage source](https://www.vmix.com/help23/index.htm?WebBrowser.html).