All state data for the scoreboard is stored in .xml files.  That includes team information (but not logos), custom keyboard bindings, and the current state of the scoreboard itself. If you wish to transfer this information from one computer to another, use the options on this page.

**Note:** - images and video files are NOT transferred by this method.  All team logos, sponsor images, custom scoreboard images and videos, and other customized content must be copied to the second computer by hand.

## Saving Data

At the top of the screen are links to the *.xml files containing the scoreboard data.  The available files are:

* **All data** - All of the three items listed below.
* **ScoreBoard** - The current state of the scoreboard, including scores, timeouts, clocks, policies, etc. Stores the *current* state of changes to the scoreboard appearance made from the [[Scoreboard View]] page.
* **Teams** - All of the data entered in the [[Entering Teams]] step, including rosters, custom colors, and custom names.  This data does include the *name* of the logo file, but the file itself must be transferred by hand.
* **Pages** - The hotkey information for every user who has gone through [[Configuring Hotkeys]] on this computer. Also any scoreboard configuration changes made on the [[Scoreboard View]] page, whether or not applied to the active scoreboard.

If you wish to inspect the data within the *.xml file, click on the link.  To save the data for transfer to another computer, save that *.xml file for use elsewhere.  On most browsers, this is most easily accomplished by right clicking on the link and selecting "Save Link".

## Loading Data

To load an *.xml file onto a new computer, click the "Choose File" button and select your file. Once the file is selected, you have two choices:

* **Add/Merge** - Combines the data in your saved file with the data already loaded in the scoreboard. For teams, this adds the team data to the list on the "Teams" page without erasing stored teams.  For the "Pages" option, it adds the data to the existing set.  Using this for "ScoreBoard" data will have the same effect as the second option, replacing the data in the active scoreboard.
* **Replace Running Scoreboard** - Overwrites the current *.xml data with the data in the file.  Using this for team data will erase all teams stored on the computer, for "pages" data will erase all stored hot key configurations, and for scoreboard data will set the scoreboard to match the scoreboard on the source computer at the moment the *.xml file was saved.

## Reset Scoreboard

**Reset Everything** - Resets CRG scoreboard to its default install state.  All team, hotkey, score, and time information will be erased and set back to starting values.  Does not erase stored image files.
** Reset Scoreboard Only** - Resets the scoreboard to a default state with all clocks at their starting values and no teams selected.  Does not erase or unconfigure hotkeys, and does not erase stored team data.
