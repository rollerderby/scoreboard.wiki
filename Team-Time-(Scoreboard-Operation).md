The "Team/Time" tab of the main operator control panel is used for scoreboard control during the game.  The other tabs can be used for data entry or other changes to the appearance or function of the scoreboard, but when derby is going on, this screen is where the scoreboard operator spends their time.

If you haven't already done so, please read the [Quick Start Guide to Operating the Scoreboard](https://github.com/rollerderby/scoreboard/wiki/Quick-Start-Guide-to-Operating-the-Scoreboard/) which covers the basics necessary to make derby happen. This page will outline basic workflow for a scoreboard operator, and then go into detail on all of the individual controls on this screen.

## Basic Workflow

### Before the Game (Starting a New Game)
* Set up your hotkeys if you are using them. ([[Configuring Hotkeys]]) Best practice is to *always* define hotkeys for "Start Jam", "Stop Jam," and "Timeout," even if you intend to use the mouse for all other functions.

     *From 3.9.3-alpha* the "Stop Jam" button has been renamed "Stop Jam/TO".
* Assuming the teams are already entered in the scoreboard (see [[Entering Teams]] for more information on this), select "Start New Game"
* Select Team 1 and Team 2 from the dropdown lists.  Team 1 is typically the home team or higher seed.
* Select the ruleset, if you have defined one other than WFTDA Standard using the [[Ruleset Editor]].
* Enter the start time of the game, including AM and PM.  Note that this will only work properly if the clock on the computer is also set correctly.
* Select "Start Game."
* The "Time to Derby" clock will begin running immediately.
* Make sure the scorekeepers are sitting on the correct sides of the scoreboard.
* Before the first jam starts, go through the "During Lineup" steps for the first jam.

     *from version 3.9.3-alpha:* (optional) If you want to display the lineup clock for the initial lineup, press the "Stop Jam/TO" button at the rolling whistle.

### During Lineup
* First, always verify the total score with each scorekeeper.  Keeping the score accurate is your first priority at this point - verify it after every jam.
* Second, if you are entering jammers, select them from the "Jammer" dropdown box for each team.
* If you have time, you may also enter the pivots in the "Pivot" dropdown box.  You can also do this after the jam has started. (Or you can skip this step - it's not required, it just makes star passes easier.)
* During the lineup period, keep a finger near the "Timeout" button so you can stop the clock quickly if needed. (If *you* call a timeout, don't forget to stop the clock!) Be aware that the button *will not work* if the jammer or pivot drop down menus are open!
* When the jam timer whistles the start of the next jam, start the jam by pressing the "Start Jam" button.

### During A Jam
* Be ready to stop the clock at any moment.  Keep one hand near your "Stop Jam" hotkey at all times.  (You did define a "Stop Jam" hotkey, right?)
* When lead is signaled, press the "Lead" button for the appropriate team. If lead is later lost, press the "No" or "Lost" buttons for that team.
* When points are awarded, press the "Score +1" button for the appropriate team.  (*Not* "Jam Score +1".)
* If a star pass occurs, you may
  * Press the "Star Pass" button, if you have previously entered the pivot.
  * Manually select the new jammer from the "jammer" drop down list. (Note again that while this list is open, no other keys will work.)
  * Decide that this is not the most important thing on your plate right now and leave it until you have time.  This is sometimes the best choice, and there's no shame in it whatsoever.
* When a ref signals the end of the jam, press the "Stop Jam" button on the fourth whistle.

   *From 3.9.3-alpha* the "Stop Jam" button has been renamed "Stop Jam/TO".
* Do *not* press the "Stop Jam" button if the jam is called off by the Jam Timer after two minutes - it's unnecessary.

   *From 3.9.3-alpha* the "Stop Jam" button has been renamed "Stop Jam/TO".

### During a Timeout
* Always press the "Timeout" button at the upper right to start a timeout.
* Once the clock has started, *then* determine the type of timeout. Usually the fastest way to get this information is from the jam timer.
* If the timeout is an official timeout, no further action is required to indicate this.

   *from version 3.9.3-alpha:* Press the "Timeout" button again to set the timeout mode to official timeout.
* If the timeout is a team timeout or an official review, select the "Timeout" or "Off Review" button in the section for the appropriate team.
* When the jam timer blows the rolling whistle to end the timeout, don't press any buttons, just get ready for the next jam.  If you have not already run through the "Lineup" checklist, do so now.

   *from version 3.9.3-alpha:* *optional* If you want to display the lineup clock after the timeout, press the "Stop Jam/TO" button at the rolling whistle.
* When the jam timer starts the jam, press the "Start Jam" button to resume the clocks.

### End of a Period / Game
* When the final jam of the first period ends, the scoreboard should automatically begin the halftime clock.
* Official Reviews at halftime are weird - find out ahead of time how your HNSO wishes to handle them.  If you haven't heard anything, just let the halftime clock run, and someone will tell you if they want it stopped.
* At the end of the game, the "End of Period Controls" button at the top should be flashing. Press it to open the end of period menu.
* When the score is made official, press the "Unofficial Score" button to change the score to official.  You're done!
* There are two "End of Game" special cases:
  * If the officials determine a timeout was called before the time ran out, press the "Timeout Before Period End" button and enter the remaining time on the clock, then behave like a normal timeout.
  * If overtime is warranted, press the "Overtime" button and enter the amount of lineup time, then press "Start Overtime Lineup Clock" to start the lineup.  (Note that different head officials have different preferences for the amount of time before starting the lineup for overtime.  Fortunately, this doesn't happen very often.)

## Controls

In most cases, the workflow description above should suffice for nearly all games.  Using other keys should generally be reserved for special cases, or if something has gone wrong. Use your best judgement.

This is a description of all the keys on the main operator panel, moving from top to bottom, and left to right.

### Top Line Controls

* **Edit Key Control** - Used for [[Configuring Hotkeys]]
* **Show UNDO Controls** - Displays the "Undo" buttons for the timeout keys. *Always press this!*
* **Show Speed Score Controls** - Displays additional keys for quickly adding 1/2/3/4/5 points for each team. Note: if you bind these to hotkeys and then hide them again, the hotkeys will not work.
* **Start New Game** - Starts a new game.
* **End of Period Controls** - Displays controls to be used at the end of the period.  Will flash to remind you at the end of the period.

### End of Period Controls

* **Unofficial Score** - When pressed, changes the "Unofficial Score" message to "Official Score."
* **Timeout Before Period End** - Returns the scoreboard from "Unofficial Score" to a timeout with time left on the period clock.
* **Overtime** - Brings up a dialog box to set the lineup time leading to an overtime jam.

### Clock Controls

* **Start Jam** - Starts a jam.  Try to synchronize pressing this with the Jam Timer's jam start whistle.
* **Un-Start Jam** - Press this if you accidentally start the jam early - it puts the scoreboard where it would have been if you hadn't pressed the button.  (In other words, if you press the "Start Jam" button with 10 seconds on the lineup clock, and then press "Un-Start" jam 3 seconds later, the lineup clock will display 13 seconds, not jump back to 10.)
* **Stop Jam** - Ends the jam.  Try to synchronize this with the *fourth* whistle by the lead jam ref. You do not need to press this if the jam timer ends the jam after two minutes - the jam will automatically end and the lineup clock will start.

   *From 3.9.3-alpha* the "Stop Jam" button has been renamed "Stop Jam/TO".
* **Un-Stop Jam** - Press this if you accidentally stop the jam early.  This button returns the scoreboard to the state it would have been in if you hadn't pressed the button.  It is your best friend in noisy venues, or with penalty heavy games.

   *From 3.9.3-alpha* the "Un-Stop Jam" button has been renamed "Un-Stop Jam/TO".
* **Timeout** - Calls a timeout.  Try to synchronize it with the timeout whistle.  If the refs call a timeout without blowing a whistle, use your best judgement, and check in with the jam timer to fix the period clock. Then yell at the refs later.
* **Un-Timeout** - Press this if you press the timeout button by mistake.

### Team Controls

Each team has a set of controls and displays for that team.  They are identical except for being mirror images.

* **Logo Dropdown** - Allows you to change the logo for team on the scoreboard.  Will NOT change the stored logo for the team. Logos must be located in /html/images/teamlogo/
* **Team Name** - If you click on the team name, you are presented with two fields: "Team Name," and "Alternate Name."
  * *Team Name* - Editing this field will change the name of the team displayed on the scoreboard, video overlay, and anywhere else that you did not specifically define an alternate name.
  * *Alternate Name* - If you defined an Alternate Name for the operator while [[Entering Teams]], it will be displayed here.  This name will be displayed even if you change the "Team Name" field.  So if you defined "Dave" as the alternate name for the operator, but type "Sam" in the "Team Name" field, the scoreboard will say "Sam," and your controls will still say "Dave."
* **Score +1 / Score -1** - Raises or lowers that team's score by one point.  These are the primary buttons used to change the score during the game.
* **Jam Score +1 / Jam Score -1** - Changes only the "per-jam" total visible on the scoreboard.  There is virtually *never* a reason to press these buttons.
* **&lt;total score>** - If you need to manually set the score to a different number, you may click on the score, highlight the old one, and type in the new one. Be careful!  WFTDA rules are very particular about how and when the scoreboard may be altered!
* **&lt;jam score>** - Shows the points scored by the jammer in the current jam. (or prior jam during lineups) Can be manually edited, but why?
* **+2 / +3 / +4 / +5** - Raises or lowers that team's score by the given amount. Particularly useful if defined as hotkeys.
* **Timeout** - Declares a team timeout.  While you *can* press this to stop the period clock, it's generally easier to use the larger timeout button at the top to do so, then press this button to indicate that the stoppage is a team timeout for this team.

    *From 3.9.3-alpha:* This button will behighlighted if we are currently in a team timeout for this team.
* **&lt;number of timeouts>** - This is the number of timeouts a team retains.  If you need to edit it manually, click the number, select the amount, and type in the new number.
* **Off Review** - Declares an official review. Everything above about a team timeout applies.

    *From 3.9.3-alpha:* This button will behighlighted if we are currently in an official review for this team.
* **&lt;number of official reviews>** - Can be edited manually as well, however do not do this to indicate a retained official review.  Instead, press...
* **Retained** - Indicates an official review has been retained.
* **&lt;Jammer Drop Down>** - Used to select the jammer.  Caution: while this menu is open, none of the other buttons will work.
* **Box (Jammer)** - Indicates the jammer has gone to the box.  Press again to rescind box status.  If the jammer is still in the box at the end of the jam, their number will be retained for the next jam.
* **Lost/No/Lead**
  * *Lead* - Indicates that the jammer has gotten lead
  * *No* - Indicates that the jammer is NOT lead
  * *Lost* - Indicates that the jammer has *lost* lead.  At present, there is no functional difference between *Lost* and *No*, although this functionality may be incorporated in the future.
* **&lt;Pivot Drop Down>** - Used to select the pivot.  Useful for star passes and no other reason at present.
* **Box (Pivot)** - Indicates the pivot has gone to the box.  Press again to rescind box status.  If the pivot is still in the box at the end of the jam, their number will be retained for the next jam.  If the jam ends with the pivot in the box after a star pass, this will transfer their number to the "jammer" box.
* **Star Pass** - Transfers jammer status from the selected jammer to the selected pivot, if both were entered previously. Note that the numbers in the two drop down menus *will not change*.  You must verify that the jammer has changed on the actual scoreboard. If you are using a video overlay, verify *ahead of time* that this button functions properly with your overlay.
* **No (Star Pass)** - Basically an "Undo" button for star passes.  Press this if it turns out there wasn't a star pass after all.

### Clock Controls

There are five individual clocks - Period, Jam, Lineup, Timeout, and Intermission.  In most circumstances, you will not manually adjust the controls for *any* of these clocks.  The one exception is the period clock during timeouts, which you will adjust as directed by the jam timer. As the controls are the same for each clock, they will be described here once only, from top to bottom.

   *From 3.9.3-alpha* the "Start", "Stop", "Set", and "Reset Time" buttons are only available in the popup.

* **&lt;Clock Name>** - Self explanatory
* **-1 / &lt;counter> / +1** - The -/+ 1 keys cecrement and increment the number for the selected item, while clicking the number allows you to edit it directly. The period and jam numbers have their usual meanings.  Note that the jam number displayed between jams is the number for the *previous* jam.  The numbers for timeout and lineup are essentially meaningless. The Intermission number indicates the following states when the intermission clock is running:
  * 0 - Pregame (Time to derby)
  * 1 - Halftime
* **Start / Stop** - manually starts and stops the clock.  As this is *not* the intended way to start and stop the clocks, it is strongly discouraged that the scoreboard operator use these buttons except for testing. They are not guaranteed to work as desired in a game situation at present, or in the future.
* **-1 / &lt;clock>; /+1** - The -/+ keys decrement and increment the time on the clock.  Note that in most cases, clocks should not be adjusted while they are running unless specifically envisioned in the procedures for your game or tournament. Clicking the clock will bring up a sub window:
  * Time
    * *Start / Reset Time / Stop* - Start and stop are identical to the buttons on the main page.  Reset Time returns the clock to zero.
    * *-sec / +sec* - Like the +/- 1 buttons on the main page.
    * *Set* - Sets the clock to the value entered in the box.
  * Minimum Time - Use these controls to set the minimum value to which this clock can be set.
  * Maximum Time - Use these controls to set the maximum value to which this clock can be set. (Note that the "New Game" feature will override this time for the Intermission clock.)
  * Switch Direction - Will shift the clock from a "Count Up" clock to a "Count Down" clock or vice versa as displayed.
* **Set** - Sets the clock to the value entered in the box.  Values should be entered as MM:SS.
* **Reset Time** - Resets the clock to zero.
