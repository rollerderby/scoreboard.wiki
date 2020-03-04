This page has been updated for CRG 4.
***

The "Team/Time" tab of the main operator control panel is used for scoreboard control during the game.  The other tabs can be used for data entry or other changes to the appearance or function of the scoreboard, but when derby is going on, this screen is where the scoreboard operator spends their time.

If you haven't already done so, please read the [Quick Start Guide to Operating the Scoreboard](https://github.com/rollerderby/scoreboard/wiki/Quick-Start-Guide-to-Operating-the-Scoreboard/) which covers the basics necessary to make derby happen. This page will outline basic workflow for a scoreboard operator, and then go into detail on all of the individual controls on this screen.

## Screen Layout

The Team/Time tab is split into several sections. Top to bottom these are:

* The navigation section which is used to navigate to other tabs or screens.
![Screenshot_20200304_114610](https://user-images.githubusercontent.com/34135287/75872030-c28fa100-5e0d-11ea-94ba-d58b7ce4e0a4.png)

* The options section where you can configure operator settings and trigger functions for start/end of a game.
![Screenshot_20200304_114815](https://user-images.githubusercontent.com/34135287/75872209-0d111d80-5e0e-11ea-8d63-a84b8700a530.png)

* The clock controls that are used to enter what's currently happening in terms of clocks.
![Screenshot_20200304_114937](https://user-images.githubusercontent.com/34135287/75872331-3d58bc00-5e0e-11ea-99d0-24a8b2bc789a.png)

* The team controls that are used to enter what's currently happening in terms of points and timeouts.
![Screenshot_20200304_115139](https://user-images.githubusercontent.com/34135287/75872484-86a90b80-5e0e-11ea-8cf2-f5dba4ac9086.png)

* The clock details that display the state of the various clocks and can be used to correct clock values and data on jams, periods, and timeouts.
![Screenshot_20200304_115403](https://user-images.githubusercontent.com/34135287/75872675-e1426780-5e0e-11ea-8d57-a250a213061b.png)

* The Score sheets that display the recorded points data and allow you to edit it.
![Screenshot_20200304_115708](https://user-images.githubusercontent.com/34135287/75872901-4b5b0c80-5e0f-11ea-92d9-b769024de39f.png)


## Basic Workflow

### Before the Game (Starting a New Game)
* Set up your hotkeys if you are using them. ([[Configuring Hotkeys]]) Best practice is to *always* define hotkeys for "Start Jam", "Stop Jam/End Timeout/Lineup" (all the same button; the text changes based on the current function), and "Timeout," even if you intend to use the mouse for all other functions.
* Assuming the teams are already entered in the scoreboard (see [[Entering Teams]] for more information on this), select "Start New Game"
* Select Team 1 and Team 2 from the dropdown lists.  Team 1 is typically the home team or higher seed.
* Select the ruleset, if you have defined one other than WFTDA Standard using the [[Ruleset Editor]].
* Enter the start time of the game.  Note that this will only work properly if the clock on the computer is also set correctly.
* Select "Start Game."
* The "Time to Derby" clock will begin running immediately.
* Make sure the scorekeepers are sitting on the correct sides of the scoreboard.
* Before the first jam starts, go through the "During Lineup" steps for the first jam.

(optional) If you want to display the lineup clock for the initial lineup, press the "Lineup" button at the rolling whistle.

### During Lineup
* First, always verify the total score with each scorekeeper.  Keeping the score accurate is your first priority at this point - verify it after every jam.
* Second, if you are entering jammers, select them with the "Jammer" buttons for each team.
* If you have time, you may also enter the pivots with the "Pivot" buttons.  You can also do this after the jam has started. (Or you can skip this step - it's not required, it just makes star passes easier.)
* During the lineup period, keep a finger near the "Timeout" button so you can stop the clock quickly if needed. (If *you* call a timeout, don't forget to stop the clock!)
* When the jam timer whistles the start of the next jam, start the jam by pressing the "Start Jam" button.

### During a Jam
* Be ready to stop the clock at any moment.  Keep one hand near your "Stop Jam" hotkey at all times.  (You did define a "Stop Jam" hotkey, right?)
* When lead is signaled, press the "Lead" button for the appropriate team. If lead is later lost, press the "Lost" buttons for that team. (Lost is automatically marked when a star pass or a penalty for the lead jammer are entered. In this case pressing the button will undo the marking.)
  * If the lead jammer gets stuck in the pack after being awarded lead status, press the "Trip -1" button.
* When a jammer finishes their initial trip without being given lead at the same time (no matter if lead has been assigned before or not) press the "Trip +1" button.
* When points are awarded, press the "Score +1" button for the appropriate team the corresponding number of times or set the score directly using the "1" to "4" buttons in the row below. If you enter points while the jam is running, the scoreboard will automatically advance to the next scoring trip after a few seconds. In case of a 0 point scoring trip you can press "Trip +1" to manually advance the trip.
* If a star pass occurs, press the "Star Pass" button. If you haven't entered a pivot before, you can do so now. (Note that you still select the skater with the Pivot buttons even though they are now a jammer.)
* When a ref or the jam timer signals the end of the jam, press the "Stop Jam" button on the fourth whistle.
* If you need to add or remove a trailing 0 point scoring trip, you can press "Trip +1" resp. "Trip -1".

### During a Timeout
* Always press the "Timeout" button at the upper row to start a timeout.
* Once the clock has started, *then* determine the type of timeout. Usually the fastest way to get this information is from the jam timer.
* If the timeout is an official timeout, press the "Official TO" button in the middle of the screen.
* If the timeout is a team timeout or an official review, select the "Team TO" or "Off Review" button in the section for the appropriate team. The button should highlight to indicate the selcted type of timeout. (If you change the type of timeout the number of available timeouts will be automatically corrected.)
* When there are multiple timeouts back to back press the "New Timeout" button (same one you used to initially start the timeout) to end the first timeout and start a new one. The jam timer or a referee should be marking the approriate time with a timeout whistle signal.
* When the jam timer blows the rolling whistle to end the timeout, press the "End Timeout" button. If you have not already run through the "Lineup" checklist, do so now.
* When the jam timer starts the jam, press the "Start Jam" button to resume the clocks.

### End of a Period / Game
* When the final jam of the first period ends or the period clock runs out between jams, the scoreboard should automatically begin the halftime clock.
* Official Reviews at halftime are weird - find out ahead of time how your HNSO wishes to handle them.  If you haven't heard anything, just let the halftime clock run, and someone will tell you if they want it stopped.
* At the end of the game, the "End of Period Controls" button at the top should be flashing. Press it to open the end of period menu.
* When the score is made official, press the "Unofficial Score" button to change the score to official.  You're done!
* There are two "End of Game" special cases:
  * If the officials determine a timeout was called before the time ran out, press the "Timeout Before Period End" button and enter the remaining time on the clock, then behave like a normal timeout.
  * If overtime is warranted, press the "Overtime" button and enter the amount of lineup time, then press "Start Overtime Lineup Clock" to start the lineup.  (Note that different head officials have different preferences for the amount of time before starting the lineup for overtime.  Fortunately, this doesn't happen very often.)

## Controls

In most cases, the workflow description above should suffice for nearly all games.  Using other keys should generally be reserved for special cases, or if something has gone wrong. Use your best judgement.

This is a description of all the keys on the main operator panel, moving from top to bottom, and left to right.

### Options buttons

* **Edit Key Control** - Used for [[Configuring Hotkeys]]
* **Enable Replace on Undo** - When active, pressing the "Undo" button will allow you to replace your button press with a different one at the same time. Very useful when an assumed jam start whistle turns out to actually be a timeout whistle. You can also replace with "No Action" to get normal undo behaviour.
* **Show Start/Stop Buttons** - Displays start and stop buttons on each individual clock. You should not normally need those.
* **Show Tab Bar** - Allows hiding the tab bar above. Can be useful on small screens.
* **Start New Game** - Starts a new game.
* **End of Period Controls** - Displays controls to be used at the end of the period.  Will flash to remind you at the end of the period.

### End of Period Controls

* **Unofficial Score** - When pressed, changes the "Unofficial Score" message to "Official Score."
* **Timeout Before Period End** - Returns the scoreboard from "Unofficial Score" to a timeout with time left on the period clock.
* **Overtime** - Brings up a dialog box to set the lineup time leading to an overtime jam.

### Clock Controls

These buttons change their text based on the current function. When they are inactive the text will be "---"

* **Start Jam** - Starts a jam.
* **Stop Jam**/**End Timeout**/**Lineup** - Ends the current jam or timeout (if any) and starts the lineup clock. (If the scorebaord is configured to continue showing the timeout clock after the end of the timeout, pressing this button will only mark the timeout duration in the internal data but not change the displayed clock.)
* **Timeout**/**New Timeout** - Starts a (new) timeout.
* **Un-...** - Pressing this will undo the last press of a clock control button. (See "Enable Replace on Undo" above for modifying the bahaviour of this button.)

### Team Controls

Each team has a set of controls and displays for that team.  They are identical except for being mirror images.

* **Logo Dropdown** - Allows you to change the logo for team on the scoreboard.  Will NOT change the stored logo for the team. Logos must be located in /html/images/teamlogo/
* **Team Name** - If you click on the team name, you are presented with two fields: "Team Name," and "Alternate Name."
  * *Team Name* - Editing this field will change the name of the team displayed on the scoreboard, video overlay, and anywhere else that you did not specifically define an alternate name.
  * *Alternate Name* - If you defined an Alternate Name for the operator while [[Entering Teams]], it will be displayed here.  This name will be displayed even if you change the "Team Name" field.  So if you defined "Dave" as the alternate name for the operator, but type "Sam" in the "Team Name" field, the scoreboard will say "Sam," and your controls will still say "Dave." Note that the PT and LT screens will also display the alternate name.
* **Score +1 / Score -1** - Raises or lowers the score in the current scoring trip by one point. If you need to change the score for a previous trip, this is most easily done on the SK sheet.
* **Trip +1 / Trip -1** - Adds a new scoring trip or removes the current scoring trip and returns to the previous one. (Note that removing a trip will remove any points already entered for that trip.)
* **1 / 2 / 3 / 4** - Sets the score for the current scoring trip to the given value. Particularly useful if defined as hotkeys.
* **Team TO** - Declares a team timeout.  While you *can* press this to stop the period clock, it's generally easier to use the larger timeout button at the top to do so, then press this button to indicate that the stoppage is a team timeout for this team. This button will be highlighted if we are currently in a team timeout for this team.
* **&lt;number of timeouts>** - This is the number of timeouts a team retains. By clicking it you will get apopup that allows you to edit the set of timeouts. (Explained below in the clock controls section.)
* **Off Review** - Declares an official review. Everything above about a team timeout applies.
* **&lt;number of official reviews>** - Opens the same popup as the timeout number.
* **Retained** - Indicates an official review has been retained. (Note: If a team wins two ORs in the same period you can mark both as retained and the software will still determine that the team has no review left.)
* **Star Pass** - Transfers jammer status from the selected jammer to the selected pivot, if both were entered previously. Note that the selected numbers in the button rows *will not change*. If you are using a video overlay, verify *ahead of time* that this button functions properly with your overlay.
* **No Pivot** - Indicates that the skater selected at the pivot buttons is actually a 4th blocker. If lineups are tracke via CRG, this will be controlled by the LTs inputs. If they aren't, you can just not select a pivot.
* **Lost/Lead/Call/Inj/NI** match the check obxes on the SK sheet for the current jam.
  * *Lead* - Indicates that the jammer has gotten lead
  * *Lost* - Indicates that the jammer has *lost* lead or the eligibility to get lead.
  * *Call* - Indicates that the jammer has called off the jam. Is automatically marked if a jam ends after less than 2 minutes and the jammer was lead. If you press this during a jam, the jam will be stopped.
  * *Inj* - Indicates that the jam was called for injury. This is synced between both teams and will unset "Call" (and vie versa). In the rare event that a lead jammer calloff and an injury calloff happened at the same time, you can mark both boxes in the SK-sheet. If you press this during a jam, the jam will be stopped.
  * *NI* - Indicates that the jammer is still on their initial trip (or never completed it if the jam is over). When active pressing it has the same effect as "Trip +1". During the first scoring trip it has the same effect as "Trip -1". During later trips, pressing it has no effect.
* **&lt;Jammer Number Buttons>** - Used to select the jammer.
* **Box (Jammer)** (Not available when lineup tracking is used in CRG 4.1 and later) - Indicates the jammer has gone to the box.  Press again to rescind box status.  If the jammer is still in the box at the end of the jam, their number will be retained for the next jam.
* **&lt;Pivot Number Buttons>** - Used to select the pivot.
* **Box (Pivot)** (Not available when lineup tracking is used in CRG 4.1 and later) - Indicates the original pivot has gone to the box. (Use this button for the pivot-turned-jammer after a star pass.) Press again to rescind box status.  If the pivot is still in the box at the end of the jam, their number will be retained for the next jam.  If the jam ends with the pivot in the box after a star pass, this will transfer their number to the "jammer" box.

### Clock Details

There are five individual clocks - Period, Jam, Lineup, Timeout, and Intermission.  In most circumstances, you will not manually adjust the controls for *any* of these clocks.  The one exception is the period clock during timeouts, which you will adjust as directed by the jam timer. As the controls are the same for each clock, they will be described here once only, from top to bottom.

* **&lt;Clock Name>** - Self explanatory
* **&lt;counter>** - This gives the number associated with each clock. The period and jam numbers have their usual meanings.  Note that the jam number displayed between jams is the number for the *previous* jam.   The lineup number is essentially meaningless. The timeout number is the total number of timeouts in the game. The Intermission number follows the period number. Clicking the number of periods, jams, or timeouts will open a popup that allows editing, adding, or removing the respective type of element.
* **Start / Stop** - manually starts and stops the clock.  As this is *not* the intended way to start and stop the clocks, it is strongly discouraged that the scoreboard operator use these buttons except for testing. They are not guaranteed to work as desired in a game situation at present, or in the future. (These buttons are only visible if enabled with the corresponding control at the top.)
* **-1 / &lt;clock>; /+1** - The -/+ keys decrement and increment the time on the clock.  Note that in most cases, clocks should not be adjusted while they are running unless specifically envisioned in the procedures for your game or tournament. Clicking the clock will bring up a sub window:
  * Time
    * *Start / Reset Time / Stop* - Start and stop are identical to the buttons on the main page.  Reset Time returns the clock to zero.
    * *-sec / +sec* - Like the +/- 1 buttons on the main page.
    * *Set* - Sets the clock to the value entered in the box.
  * Maximum Time - Use these controls to set the maximum value to which this clock can be set. (Note that the "Start New Game" feature will override this time for the Intermission clock.)


* **Periods & Jams Popup** Displays a list of all periods/jams on records with some information on them.
![Screenshot_20200304_135754](https://user-images.githubusercontent.com/34135287/75881832-27ec8d80-5e20-11ea-982b-3fc50287e0a8.png)
  * *Nr* - The number of the period/jam
  * *Jams* (Period only) - The number of jams in the period
  * *Points* (Jam only) - How many points each team scored in the jam
  * *Duration* - How long the period/jam lasted. In the case of a period, this includes time for clock stoppages.
  * *Delete* - Delete this period/jam. **Attention!** Deleting a period or jam will delete all points recorded for that period or jam. Use with care.
  * *Insert Before* - insert an extra period/jam before this one.

* **Timeouts Popup** Displays a list of all timeouts recorded.
![Screenshot_20200304_135659](https://user-images.githubusercontent.com/34135287/75881772-08556500-5e20-11ea-8ad3-b4c6d5cb9f02.png)
  * *Period* - The period during which the timeout happened.
  * *After Jam* - The jam that directly preceded the timeout.
  * *Duration* - The value on the timeout clock when "End Timeout" was pressed.
  * *Period Clock* - The value on the period clock at the end of the timeout (i.e. taking clock adjustments during the timeout into account).
  * *Type* - The type of timeout.
  * *Retained* (OR only) - Indicates if the OR was retained.
  * *Delete* - Delete this timeout.
  * *Add Timeout* - Add a timeout to the selected period. You can edit jam and type afterwards.

### SK sheets

The SK sheets use the same layout as the corresponding sheets from the [WFTDA statsbook](https://resources.wftda.org/stats) except that the rows are reversed so the most recent jam is at the top and older jams scroll out of view.

You can toggle/edit most elements by clicking on them. The columns are from left to right:

* *Jam Number* - The number of the jam, SP, or SP*. Note that due to reversal SP rows belong to the jam number below them.
* *Jammer* - The number of the jammer. Clicking on it opens a popup in which you can select the jammer.
* *Lead/Lost/Call/Inj* - Checkboxes that can be toggled by lcicking on them. Note that Inj is synced between teams.
* *NI* - Click on this to get a popup that allows editing the initial trip.
* *Scoring Trips* - Clicking on them opens a popup that allows editing the corresponding trip

    ![Screenshot_20200304_141812](https://user-images.githubusercontent.com/34135287/75883241-004af480-5e23-11ea-9dc1-a88da50751a6.png)
  * *Points* - Edit the points for the trip. (If empty when closing the popup, the trip will be deleted - make sure to set to "0" for a 0 point trip.)
  * *After SP* - Was this trip completed after an SP? When you want to add an SP to a jam or move it to an earlier trip, select this for the first trip that should go in the SP row. All later trips will be moved there as well. In order to move an SP to a later trip, unselect this in the lates trip that should be on the original jam row. All earler trips will be moved there as well.
  * *Remove Trip* - Remove this trip. All following trips (if any) will move left by one box.
  * *Insert Trip* - Insert a new trip and move this and all follwoing trips one box to the right. In CRG 4.1 and after this will switch to editing the newly inserted trip.
  * *Notes* (CRG 4.1 and later) - Allows you to store arbitrary annotations.
  * *Prev/Next* (CRG 4.1 and later) - Edit the previous/next trip.
* *Jam Score/Total Score* - The sum of points for all trips in/up to this row. These can not be directly edited.