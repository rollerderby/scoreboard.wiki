# Entering Teams

In order to display jammer names or team logos on the scoreboard, or use the stats tracking functionality, each team must be entered ahead of time.  This also allows for the storage of team data, such as colors and alternate names, for easy retrieval later.

## Stored Teams vs. Current Teams

CRG distinguishes between stored teams and current teams. There are exactly 2 current teams - named "Current Team 1" and "Current Team 2". Any other team listed on the teams page is a stored team. When you "Start New Game" you select two stored teams (or the same one twice) and they are copied into the current teams. Any changes to the stored team after this point do not affect the game in progress. On the other hand changes to the current teams affect the game in progress but do not affect the stored teams.

## Adding a new team

There are several steps to adding a new team:
* Creating the team record (This is the only required step)
* Entering the team roster
* Selecting a team logo
* Entering alternate names
* Selecting team colors

### Creating a Team Record

First, click the drop down menu at the upper left and verify that the team you are planning to enter is not already in the scoreboard.  If they already appear in the list, select them from the menu and edit their information directly.  (There may be valid reasons why you would want two versions of the same team in the scoreboard.  If that's what you want, go right ahead, just make sure to give the two versions different names.)

If the team is not already in the scoreboard, type a name for the team in the box at upper right and click "New Team."  

### Entering a Team Roster

* Make SURE the drop down at the upper left displays the name of the team you wish to edit!

1. If you have the roster in electronic format as a table with columns "Number" and "Name", e.g. in the IGRF part of a WFTDA statsbook, you can simply copy that table and paste it into the "Number" input field.

2. To enter skaters manually: In the blank boxes under "Skaters" enter the name and number of each skater. Once you've entered the data, either click "Add Skater" or just hit "Enter." (You can use "Tab" to jump from the "Number" to the "Name" field, and so never have to take your hands off the keyboard.)

* If there is a small mistake and you wish to correct the name or number for a skater on the roster, just select the information and correct it. If you want to remove a skater entirely, click "Remove" next to their line. (*Note*: You can also mark skaters as "Not Skating". See "Charter vs. Roster" below for details.)

### Selecting a Team Logo

* Make SURE the drop down at the upper left displays the name of the team you wish to select a logo for!
* Starting from the directory where you launched the scoreboard, team logos should be placed in html/images/teamlogo subdirectory.  A warning: black images with a transparent background will look _weird_ on the scoreboard.
* Once you have placed the files in the correct directory, just select the image from the dropdown list just to the right of the team name.
* Carefully consider whether you wish to use team logos at all - if they are not easily recognizable from a distance, it may be better to leave them out entirely in favor of having the team name displayed larger.

### Entering Alternate Names

* Make SURE the drop down at the upper left displays the name of the team you wish to select alternate names for! (See a pattern here? This is a super common mistake.)
* Click the "Alternate Names" button and a popup window will appear.
* For each alternate name you wish to define, select the type from the drop down list, type the name, and then click "Add."  You may define separate names to be used:
  * For the main operator controls
  * For the video overlay
  * For the main scoreboard
  * For the Twitter plugin
* If you don't know why you need a separate name for one of these use cases, you probably don't.
* It is usually better for the main scoreboard name to be shorter, rather than longer.  It is much harder to read "North Texas Derby Revolution Fightin' Unicorns" from a distance than "Unicorns" or "North Texas."

### Entering Team Colors

* Make SURE the drop down at the upper left displays the name of the team you wish to select colors for.  (Seriously, we mean it.)
* Click the "Colors" button
* There are several items for which you can define team colors:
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

## Charter vs. Roster

Teams from the home league or any team at a tournament may skate several games with slightly different rosters. In this case you can enter the complete charter once and trim it down for individual games without having to delete the information for the skaters siting out. This can also be useful when teams are allowed to sub in alternates shortly before game start. You can do this on the stored team before "Start New Game" (e.g. as a GTO or Games data manager at a tournament) or on Current Team 1/2 after "Start New Game".

* Make sure the drop down at the upper left displays the name of the team you wish to select the inactive skaters for.
* For each skater that is not skating select "Not Skating" in the "Flags" dropdown.
* Make sure that the Skaters that are skating are listed as "Skater" (or "Captain" or "Alt Captain" but not "Bench Alt Captain")
* Use the number of skaters skating above the column for a plausibility check.