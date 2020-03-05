This page has been updated for Version 4
***

# Scoreboard Settings

The "Scoreboard Settings" tab on the main operator screen is used to change the appearance of the scoreboard, and also to display videos and images without leaving CRG scoreboard.

## Changing the Scoreboard Appearance

With the exception of the left column, all of the controls on this page are set up to allow you to preview changes to the scoreboard before you actually display them to the world.  When the page first loads, click both "Show Preview" buttons at the bottom of the page.  The left side of the page will now display what's currently visible on the scoreboard, and the right side will display a preview of what will be displayed next. 

If you want to live dangerously and apply changes directly to the scoreboard, you can click the "Edit Preview" button so it changes to read "Edit Live ScoreBoard."  Now any changes you make will be instantly visible to the entire venue.

In normal situations where the button reads "Edit Preview," the usual work flow is as follows:
* Under "Current View" select the type of screen you wish to display next:
  * ScoreBoard - This will display  the scoreboard
  * WhiteBoard - This will display a penalty whiteboard
  * Image - This will display a static image
  * Video - This will display a looped video
  * Custom Page - This will display a custom HTML page
* Customize the preview screen as outlined below
* When you are happy with the preview and wish to make it visible on the main scoreboard, click "Apply Preview"

Details on customizing each type of screen are below.

### ScoreBoard

* *Clocks Synced/Unsynced* - When active (default) all running clocks will tick over at the same moment.
* *Clock shown after Timeout* - Which clock should be displayed in the lineup time between the end of a timeout and the start of the next jam. Some people have very strong feelings about this.
* *Track Penalty Serving/Assume Penalties Served* (CRG 4.0) - Set to "Assume Penalties Served" when you are using the PT functionality but don't use the LT functionality. Set to "Track Penalty Serving" when using both. When using neither this setting doesn't matter.
* *CRG Tracks Lineups/Lineup Tracking Disabled* (CRG 4.1 and later) - Enable/disable lineup tracking functionality. Note: When you open the LT or PLT screen and lineup tracking is disabled, you will get a button to enable it from there.
* *Team Sides normal/swapped* - The "Team Sides" button swaps which side the teams appear on the scoreboard.  This will not affect the operator controls.  This is primarily useful if you are already in the middle of a game and need to change team sides. Before the game begins, it is better to simply assign each team to the correct side.
* *Background Style* - This dropdown changes the appearance of the scoreboard background
* *Box Style* - This dropdown changes the appearance of the boxes on the scoreboard
* *Side Padding* - This adds padding to the side of the scoreboard.  Useful if your projector isn't matching the aspect ratio of the screen well.
* *Show/Hide Logos* - This allows you to hide team logos from the main scorebaord view in favor of larger names. Logos will still appear on the overlay.

### Image

This option allows you to select a static image.  CRG comes preloaded with an image of an American flag, but you can add whatever images you like to the list.  To add images, start from the directory where you launched the scoreboard, and navigate to `html/images/fullscreen/`. In the same directory with the American flag image, drop whatever other images you would like to display.

Once you have your image in the correct directory, select the file from the "Image View" dropdown.

### Video

This option allows you to select a video, which will be automatically looped.  CRG comes preloaded with a video of an American flag.  To add videos, start from the directory where you launched the scoreboard, and navigate to `html/images/fullscreen/`.  Be sure to test whether your video displays properly well ahead of time.

Once you have your video in the correct directory, select the file from the "Video View" dropdown.

### Custom Page

You may write your own custom HTML pages for display on the scoreboard.  Instructions on how to do so are beyond the scope of this guide. Starting from the directory where you launched the scoreboard, they should be placed in `html/custom/view/`.

Once you have your page in the correct directory, select the file from the "Custom Page" dropdown.

## Intermission Labels

This button allows you to change the text used above the clock before and after the game, and between periods.

* *Pre Game* - The text displayed before the game, when the intermission clock is running
* *Intermission* - The text displayed between periods, when the intermission clock is running
* *Unofficial Score* - The text displayed after the game, but before the "Final Score" button is clicked
* *Official Score* - The text displayed after the game, once the "Final Score" button is clicked

