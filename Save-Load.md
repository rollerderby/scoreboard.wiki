The Save/Load tab allows you to perform import and export functions as well as reset the state of the scoreboard.

Importing and exporting can be useful if you need to share team data between scoreboard machines for two different leagues easily, as opposed to re-entering the information from scratch.

Also, the data that is exported using the functions on this tab is not version-specific, meaning it can be imported into newer or older releases of the scoreboard. If you are upgrading to the latest release, exporting/importing allows you to use your existing team data without having to re-enter it.

## Saving (Exporting) Data

All state data for the scoreboard is stored in XML files. This includes team/player information (but not team logos), custom keyboard bindings, and the current state of the scoreboard itself. If you wish to transfer this information from one computer to another, use the options on this page to export and import the XML files.

**Note:** Images and video files are NOT transferred using the links on the Save/Load tab. All team logos, sponsor images, custom scoreboard images, videos, and other customized content must be copied to the appropriate folders on the second computer manually. See [[Graphics]] for more information.

At the top of the page are links to the XML files containing the scoreboard data. The available files are:

* **All data** - All of the three items listed below.
* **ScoreBoard** - The current state of the scoreboard, including scores, timeouts, clocks, policies, etc. Stores the *current* state of changes to the scoreboard appearance made from the [[Scoreboard View]] page.
* **Teams** - All of the data entered in the [[Entering Teams]] step, including rosters, custom colors, and custom names. This data does include the *name* of the logo file, but the logo file itself must be copied manually.
* **Pages** - The hotkey information for every user who has gone through [[Configuring Hotkeys]] on this computer. Also any scoreboard configuration changes made on the [[Scoreboard View]] page, whether or not applied to the active scoreboard.

To export the data for transfer to another computer, save the XML files. On most browsers, this is usually accomplished by right-clicking on the link and selecting "Save Link As...".

## Loading (Importing) Data

To load an XML file onto a new computer, click the "Choose File" button and select your file. Once the file is selected, you have two choices:

* **Add/Merge** - Combines the data in your saved file with the data already loaded in the scoreboard. For teams, this adds the team data to the list on the "Teams" page without erasing stored teams. For the "Pages" option, it adds the data to the existing set. Using this for "ScoreBoard" data will have the same effect as the second option, replacing the data in the active scoreboard.
* **Replace Running Scoreboard** - Overwrites the current XML data with the data in the file. Using this for "Teams" data will erase all teams stored on the computer, for "Pages" data will erase all stored hot key configurations, and for "Scoreboard" data will set the scoreboard to match the scoreboard on the source computer at the moment the XML file was saved.

## Reset Scoreboard

**Reset Everything** - Resets CRG scoreboard to its default install state. All team, hotkey, score, and time information will be erased and set back to starting values. This does not erase stored image files.
**Reset Scoreboard Only** - Resets the scoreboard to a default state with all clocks at their starting values and no teams selected. Does not erase or unconfigure hotkeys, and does not erase stored team data. This also does not erase stored image files.