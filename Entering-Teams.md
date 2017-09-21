# Entering Teams

In order to display jammer names or team logos on the scoreboard, or use the penalty tracking functionality, each team must be entered ahead of time.  This also allows for the storage of team data, such as colors and alternate names, for easy retrieval later.

There are several steps to adding a new team:
* Creating the team record (This is the only required step)
* Entering the team roster
* Selecting a team logo
* Entering alternate names
* Selecting team colors

## Creating a Team Record

First, click the drop down menu at the upper right and verify that the team you are planning to enter is not already in the scoreboard.  If they already appear in the list, select them from the menu and edit their information directly.  (There may be valid reasons why you would want two versions of the same team in the scoreboard.  If that's what you want, go right ahead, just make sure to give the two versions different names.)

If the team is not already in the scoreboard, type a name for the team in the box at upper right and click "New Team."  _Do NOT_ immediately start editing data at this point... you won't be editing the team you just named!  Instead, go to the drop down menu at the upper left.  The name you just entered will now be in the list.  Select that name. _Now_ you can start editing!

## Entering a Team Roster

* Make SURE the drop down at the upper left displays the name of the team you wish to edit!
* To enter new skaters: In the blank boxes under "Skaters" enter the name and number of each skater.  If you like, you can also use the "Flag" dropdown to assign categories other than "Skater" such as "Captain" or "Alt."  These flags do not at present do anything, so it's probably not worth the effort. Once you've entered the data, either click "Add Skater" or just hit "Enter." (You can use "Tab" to jump from the "Name" to the "Number" field, and so never have to take your hands off the keyboard.)
* If you made a small mistake, and wish to correct the name or number for a skater on the roster, just select the information and correct it.  If you made a BIG mistake and want to remove a skater entirely, click "Remove" next to their line. *Note:* If a game is already in progress, editing this list will _not_ change the information for the team loaded into the scoreboard - it will _only_ change the stored record which will be loaded next time. To correct information mid-game, edit the "Current Team 1" or "Current Team 2." (See below.)

## Selecting a Team Logo

* Make SURE the drop down at the upper left displays the name of the team you wish to select a logo for!
* Starting from the directory where you launched the scoreboard, team logos should be placed in html/images/teamlogo subdirectory.  A warning: black images with a transparent background will look _weird_ on the scoreboard.
* Once you have placed the files in the correct directory, just select the image from the dropdown list just to the right of the team name.
* Carefully consider whether you wish to use team logos at all - if they are not easily recognizable from a distance, it may be better to leave them out entirely in favor of having the team name displayed larger.

## Entering Alternate Names

* Make SURE the drop down at the upper left displays the name of the team you wish to select alternate names for! (See a pattern here? This is a super common mistake.)
* Click the "Alternate Names" button and a popup window will appear.
* For each alternate name you wish to define, select the type from the drop down list, type the name, and then click "Add."  You may define separate names to be used:
  * For the mobile operator controls
  * For the main operator controls
  * For the video overlay
  * For the main scoreboard
  * For the Twitter plugin
* If you don't know why you need a separate name for one of these use cases, you probably don't.
* It is usually better for the main scoreboard name to be shorter, rather than longer.  It is much harder to read "North Texas Derby Revolution Fightin' Unicorns" from a distance than "Unicorns" or "North Texas."

## Entering Team Colors

* Make SURE the drop down at the upper left displays the name of the team you wish to select colors for.  (Seriously, we mean it.)
* Click the "Colors" button
* There are several items for which you can define team colors:
  * For the mobile operator controls
  * For the main operator controls
  * For the video overlay
  * For the main scoreboard
  * For the timeout dots on the main scoreboard
* For each item you wish to edit, select it from the "type" dropdown menu and then click "Add." The item will appear in the list below.  If you later decide you wish to return to the default colors for that item, click the "X" next to the item in the list.
* Once an item is on the list, you can edit the Foreground, Background, and Glow/Halo colors for that item. Make sure you allow plenty of time to verify that the colors you have selected are sufficiently visible. Be prepared for some experimentation to achieve acceptable results.
* In particular, setting operator colors can be _extremely_ helpful in remembering which team is which color.

## To Remove an Entire Team From the Scoreboard

* Make _doubly_ sure the team you want to get rid of is selected in the dropdown menu at upper left.
* Click the "Remove Team" button, and confirm that you wish to do this.

## To Edit Team Information Mid-Game

* Editing stored team information in the middle of a game will NOT change information already loaded into the scoreboard! The operator's list of jammers will not update, nor will the information on the penalty tracking or other screens.
* If you do discover an error mid-game that needs to be corrected, select "Current Team 1" or "Current Team 2" from the dropdown at upper left.  These two teams are _special!_  They represent the information currently stored in the scoreboard.  As such, they will be erased and overwritten every time a new game is started!
* If you need to fix something mid game, edit the appropriate "Current Team".  However, this information will _not_ be retained the next time a new game is started, so don't forget to update it on the original team record once you have time.