## General Settings

* *Sync Clocks* - When active all running clocks (except penalty clocks) will tick over at the same moment.
  * **Note**: This setting is incompatible with WFTDA rules because it will affect duration of jams, team timeouts, and lineups in ways not allowed by the rules.
    * Most impactful: If the lineup clock is adjusted down after a jam ended with the period clock showing 31, it will cause the lineup and period clock to add to 30, meaning another jam should not be run as per WFTDA Officiating Procedure 2.7, even though there were more than 30s on the period clock when the previous jam ended.
      * Note: As per WFTDA Rules Theory, if this scenario occurs the displayed (official) clocks adding to 30 should take precedence over the fact that the jam actually ended with more than 30s on the period clock.
      * Note further: The lineup clok will not turn red in this scenario and if an official timeout is taken, the lineup clock will not restart after the timeout. There are no plans to change this given the fact that Clock Sync can't be used in a way that's fully compatible with the rules either way.
  * As a consequence this defaults to inactive in CRG 2025.10 and later.
* *CRG Tracks Lineups* - Indicates when CRG is used to track the lineups for the current game.
  * When active the "Box" buttons for Jammers and Pivots will be hidden from the "Controls" tab as box trips are now entered by the LT.
  * When not active (default) penalties will automatically be marked as served.
  * When you open the LT or PLT screen and lineup tracking is disabled, you will get a button to enable it from there.
* *CRG Times Penalties* - Indicates when CRG is used to time penalties.
  * When active also forces *CRG Tracks Lineups* to be active.
  * When active disables the *Box* button for LT and PLT.
  * When you open the PBT screen and penalty timing is disabled, you will get a button to enable it from there.
* *Hide Lineups Before Jam Start* - Hides selected jammers on the main display and all selected skaters on the stream overlay between jams. Use when an LT or SBO are conscious about other people seeing how fast they are with inputting them.
* *Intermission Labels* - This button allows you to change the text used on the clock before and after the game, and between periods.
  * *Pre Game* - The text displayed before the game, when the intermission clock is running. Default: "Time To Derby".
  * *Intermission* - The text displayed between periods, when the intermission clock is running. Default: "Intermission"
  * *Unofficial Score* - The text displayed after the game, but before the "Final Score" button is clicked. Default: "Unofficial Score"
  * *Official Score* - The text displayed after the game, once the "Final Score" button is clicked. Default: "Final Score"
  * *Official Score with clock* - The text displayed after the game, once the "Final Score" button is clicked when the clock during final score is activated. Default: "Final Score"
* *Team Name for Display* - The preferred name of a team to be used in most of CRG. See the [[Team Editor]] page for a detailed explanation of which names CRG uses where for teams and how they are determined. Default: "League Name"
* *Team Name for Files* - The name of a team to be used in statsbook files. *Note*: This must be "Full Name" (default) when exporting statsbooks for WFTDA sanctioned games.
* *Name Format for new games* - The name format string used when creating a game. Default: "%G %d %1 vs. %2 (%s: %S)"
  * Supports the following variables:
    | Variable | Meaning                                                        |
    | -------- | -------------------------------------------------------------- |
    | %g:      | Game Number                                                    |
    | %G:      | "Game \<Game Number>: " if game number is set, empty otherwise |
    | %d:      | Date of Game                                                   |
    | %t:      | Start Time                                                     |
    | %1:      | Team 1 Name                                                    |
    | %2:      | Team 2 Name                                                    |
    | %s:      | Game State                                                     |
    | %S:      | "\<Team 1 Score> - \<Team 2 Score>"                            |
* *Blank Statsbook File* - Path to a blank WFTDA statsbook file (2019 or 2024 version, both A4 and US Letter will work). The path is relative to your CRG folder. (E.g. "config/wftda-statsbook-full-A4.xlsx" for the A4 version placed in the config subfolder.) Default: Unset, as you will have to download the file yourself.
  * There is a checkmark or X next to the field indicating if the file can be used for exports.
  * *Note*: If you upload a blank statsbook through the "Games / Teams / Rulesets" page, this will be set automatically.
* *Auto Start without 5s* and *Auto Start with 5s* - Should CRG automatically start a Jam or Timeout after the lineup has run for the duration set in the ruleset and the "Five Seconds" indicator is active/not active? This is primarily useful for eJT. Default: Off for both
* *Auto 5s* - should the "5 seconds" indicator automatically turn on when 5 seconds of lineup time are left? Primarily useful for eJT in combination with Auto Start, where it allows the jam to start automatically in CRG while the JT focuses on giving verbal cues, whistle signal, and hand signal.
* *Auto End Jams* - When active the jam will automatically be ended after the jam clock has reached 0. It is recommended to leave this disabled (default) unless you have to run the scoreboard (mostly) unattended because it can cuase the clocks to be significantly wrong when the jam is not actually called off at the corect time. This is espacially bad when using ePBT.
* *Auto End Team Timeouts* - When active ends team timeouts after the duration set in the ruleset. Unlike jams, team timeouts end after the designated time even if the whistle is not blown at the exact time. Thus this is enabled by default.

## Main Display Settings

This section controls all configurable aspects of teh main scoreboard display.

If you want to prepare a different view before displaying it, you can switch the *Edit* dropdown to read "Live ScoreBoard".  Now any changes you make will go to the preview to be applied with the *Appply Preview* button.

When you edit the preview the usual work flow is as follows:

* Under *Current View* select the type of screen you wish to display next:
  * ScoreBoard - This will display  the scoreboard
  * WhiteBoard - This will display a penalty whiteboard
  * Image - This will display a static image
  * Video - This will display a looped video
  * Custom Page - This will display a custom HTML page
* Customize the preview screen as outlined below
* When you are happy with the preview and wish to make it visible on the main scoreboard, click *Apply Preview*

Details on customizing each type of screen are below.

### ScoreBoard

* *Hide Logos* - When active hides team logos from the main scoreboard view in favor of larger names. Logos will still appear on the overlay. Default: Off
* *Swap Team Sides* - When active swaps which side the teams appear on the scoreboard.  This will not affect the operator controls. Default: Off
* *Hide Penalty Clocks* - When active hides penalty clocks on the main display. (They will only be shown when CRG is used to time penalties.) Default: Off
* *Clock After Timeout* - Which clock(s) to display between the end of a timeout and the start of the next jam. Default: Both (i.e. Timeout and Lineup)
* *Box Style* - This dropdown changes the appearance of the boxes on the scoreboard. Default: *Flat & Bright*
* *Side Padding* - This adds padding to the side of the scoreboard.  Useful if your projector isn't matching the aspect ratio of the screen well. Default: None
* *Hide Sponsor Banners* - When active, no sponsor banners will be shown on the main display. Default: Off

### Image

This option allows you to select a static image.  CRG comes preloaded with a test image, but you can add whatever images you like to the list. To add images, either use the [[Files]] screen or start from the directory where you launched the scoreboard, and navigate to `html/images/fullscreen/`. In the same directory with the test image, drop whatever other images you would like to display.

Once you have your image in the correct directory, select the file from the "Image View" dropdown.

### Video

This option allows you to select a video, which will be automatically looped.  CRG comes preloaded with a test video. To add videos, either use the [[Files]] screen or start from the directory where you launched the scoreboard, and navigate to `html/images/fullscreen/`. Be sure to test whether your video displays properly well ahead of time.

Once you have your video in the correct directory, select the file from the "Video View" dropdown.

### Custom Page

You may write your own custom HTML pages for display on the scoreboard. For a starter on on how to do so see [[Custom Screen Creation Tutorial]]. Starting from the directory where you launched the scoreboard, they should be placed in `html/custom/view/`.

Once you have your page in the correct directory, select the file from the "Custom Page" dropdown.
