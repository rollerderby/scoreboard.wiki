For lineup tracking tablets with about 10" screen diagonal and a 1080 resolution generally work quite well.

## Basic procedure

### Before the game
* If lineup tracking mode is disabled, there will be a popup saying so. Press "Enable" to enable lineup tracking mode.
* If you haven't selected a team, there will be a popup that allows selecting a team. Mark the team you are supposed to track and press "Save".
  * If you want to change your selection, you can get back to the popup by perssing the team name in the header row.

### Before the Jam
* Once the skaters take to the track, mark the lineup for your team by pressing the "J", "P", or "B" column for the jammer, pivot, and blockers respectively.

### During the Jam
* When a skater is sent to the box, wait until they sit down, then press the "Box" button for that skater. The button will turn light blue and get an exclamation mark in the corner when the penalty tracker enters a penalty for the skater and red with a dash in the corner once the skater is marked as sitting.
  * For skaters that only sit after the jam ends, see below.
* When a skater is released, mark that by pressing their "Box" button again.
* In the case of a star pass you don't have to mark anything. The star pass indication will be taken from the scoreboard operator.

### At Jam end
Once the scorebaord operator marks the jam end, the column next to the "Box" buttons will turn orange with the text "Go To Next Jam"
* Make sure you are done recording the ending jam's lineup and have recorded all box entries and leaves that happened before he jam was over.
  * For skaters that sit down close to the whistle, agreeing on a hand signal with the penalty box officials can help getting a quick clarification.
* Once you are done with the ended jam, press "Go To Next Jam". All skaters that are not in the box and don't have an unserved penalty credited ot them will be placed on the Bench.
* Now mark all skaters in the box that sat down between jams.
  * If a skater doesn't have an unserved penalty marked for them, you will have to enter them to their position before you can mark them in the box. In this case you may also want to make the PT aware of the missing penalty, if they aren't already.

## Less common situations

### Substitutions
* Finish the jam end procedure above.
* If the substituted skater never sat down, mark them as sitting down now.
* Next to the substituted skater's "Box" field (Where the "Go To Next Jam" button was) there are three dots. Press them.
* In the top left of the popup select the substituting skater.
* Press "Substitute".

### Self-reports and overturned penalties
* Press the three dots next to the ppenalized skaters "Box" field.
* In the popup select "No Penalty" or "Penalty Overturned" as appropriate.

### Injury call offs etc.
When a skater has to sit out after an injury calloff or substitution
* In the paperwork find their entry for the jam that just ended. (It should be in the second row from the top.) Press that entry.
* In the popup that opens press "Sit out next 3".
* Close the popup.

### No pivot fielded
* Simply mark all 4 blockers as such. *Note:* There is currently a bug where the 4th blocker is sometimes marked as a pivot. If this happens, simply press the "B" field again to fix.

### Empty spots
* When the team fields fewer blockers than they are allowed to, click on the "?" in the current jam.
* In the popup select "No Skater fielded".
* Close the popup.

## Screen Layout
![Screenshot_20200305_165258](https://user-images.githubusercontent.com/34135287/75998910-cf8dbc80-5f01-11ea-9dac-dc7a67b6e045.png)

The screen is divided into two parts:
* The input part at the top is used to track what is currently happening.
* The paperwork part at the bottom is used to view and, if necessary, edit what has happened previously. **Remember:** Anything in the paperwork that can be fixed now can also be fixed during the next timeout, at halftime, or after the game. 

### Input part
* Header row
  * *Team Name* - When clicked opens the popup in which you can select the team and change settings.
  * *SP* - Indicates when a star pass for your team has been recorded. While this can also be pressed to mark a star pass, you should normally leave that to the scoreboard operator.
  * *Penalty sum* - Total number of penalties for your team.
* Skater rows
  * *Bench* - Indicates that the skater is not part of the current jam. Press to remove a skater from the current lineup. *Note:* When a skter has to sit out after an injury or has been expelled or fouled out, this filed will not be highlighted even if they are not fielded. You can still field them, if they happen to be on the track.
  * *J/P/B* - Indicates that the skater is fielded as a jammer/pivot/blocker. Press to field them in the respective position.
  * *Box* - Indicates if the skater has a penalty pending (light blue) or is currently in the box (red). Press to mark the skater in/out of the box.
  * *Go To Next Jam* (only after a jam) - Allows to advance to entering the next jam. Any box entries/exits marked before pressing this button are recorded as having happened during the jam. Entries/exits recorded after pressing the button are recorded as having happened between jams.
  * *...* (only for skaters currently fielded) - Opens a popup

    ![Screenshot_20200305_182923](https://user-images.githubusercontent.com/34135287/76008021-3fef0a80-5f0f-11ea-8112-d023713e84d9.png) when a skater has not been to the box this jam.

    ![Screenshot_20200305_182706](https://user-images.githubusercontent.com/34135287/76007805-ef77ad00-5f0e-11ea-91b8-5c070d436979.png) when a skater is currently in the box.

    ![Screenshot_20200305_182531](https://user-images.githubusercontent.com/34135287/76007674-b50e1000-5f0e-11ea-826e-489e47d5597c.png) when a skater was in the box earlier in this jam.

    * *Annotation text field* - Allows you to enter arbitrary annotations.
    * *Skater selector* and *Substitute* - Allows to mark a substitution in the box.
    * *No Penalty* and *Penalty Overturned* - Will end the current penalty and append the text on the button to the annotation.
    * *Unend Penalty* - Will undo marking the skater as released from the box.

  * *Penalty count* - Indicates the number of penalties for the skater. Will highlight in yellow/orange/red when the skater has 5/6/7 penalties. Will also highlight in red after an expulsion.

### Paperwork section.

The paperwork is designed like the lineup tracker paperwork from the WFTDA statsbook. The only exceptions are that the three box trip cells corresposnding to a fielding are merged into a single box and that the order of the rows is reversed.

* *Jam number* - The number of the Jam, SP, or SP*. Note that SP rows belong to the jam below.
* *No Pivot* - Indicates if a team didn't field a pivot. Press to toggle (in non-SP rows).
* *Positions* - Indicates which skater was fielded in the given position/jam.
* *Box Trips* - Indicates any box trips by the associated skater during the jam. Pressing this or the position field opens a popup:

![Screenshot_20200305_184453](https://user-images.githubusercontent.com/34135287/76009386-6ada5e00-5f11-11ea-8fbd-e69878a6f120.png)
  * *Skater dropdown* - Allows selecting which skater was fieled.
  * *No Skater fielded* - When there is no skater number, indicates that this position was empty (as opposed to you missing who it was). Press to toggle.
  * *Sit out next 3* - Indicates that the skater being injured caused a call poff or timeout or that the skater had to be substituted from the box for medical or equipment issues. Press to toggle.
  * *Annotation text box* - Can hold arbitrary annotations. Annotations enetered in the annotation popup during the game will end up here, If there is an annotation, the position field in the paperwork will show a small red box.
  * *No Penalty* and *Penalty Overturned* -Press to append the text on the button to the annotation.
  * Box Trips - Shows a list of box trips that took place during this fielding.
    * *Start* - Indicates when the skater sat down. Press the *+* and *-* buttons to adjust.
    * *End* - Indicates when the skater was released. Press the *+* and *-* buttons to adjust.
    * *Remove* - Press to delete the box trip. **Note**: If the box trip was associated to a penalty, the penalty will be marked as unserved again. See the [[Penalty Tracking]] page about how to mark it served again.
    * *Add Box Trip* - Add a new box trip. The trip will initially be recored as having started and ended during this jam before the SP (if there was one). Adjust Start and End afterwards as needed.
